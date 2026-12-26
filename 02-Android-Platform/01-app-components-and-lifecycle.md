# Android App Components and Lifecycles

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** Phase 1

## Why it matters

Android isn't a normal program with a `main()` that runs until it exits. The **operating system**
creates, pauses, stops and destroys your components whenever it wants: on rotation, on low memory,
when the user switches apps, when another app covers yours. Crashes like these all come from not
knowing exactly **what the OS does and when**:

- `IllegalStateException: Can not perform this action after onSaveInstanceState`
- `Activity has leaked window` / `WindowManager$BadTokenException`
- a coroutine updating UI that no longer exists
- a network request repeated on every rotation

---

## 1. The four app components

| Component | Purpose | Entry point | Has UI |
|---|---|---|---|
| **Activity** | a single screen; an entry point from the launcher, notifications, deep links | `Intent` | yes |
| **Service** | long-running work without UI (music, navigation, uploads in a foreground service) | `startService` / `bindService` / `startForegroundService` | no |
| **BroadcastReceiver** | reacts to system or app events (boot completed, locale changed, alarm fired) | `Intent` broadcast | no |
| **ContentProvider** | shares structured data with other apps; also used by libraries for auto-init | `ContentResolver` + URI | no |

All four are declared in `AndroidManifest.xml` (receivers can also be registered at runtime). The
system instantiates them **itself**, through reflection and a no-arg constructor. That's why:
- you can't pass constructor arguments to an Activity (use Intent extras, and Hilt for
  dependencies),
- Hilt needs `@AndroidEntryPoint` to inject into them after creation,
- R8 keeps their class names (AAPT generates the keep rules from the manifest).

### The Application object

`Application` is created **before** any component of your process, and `Application.onCreate()`
runs on the main thread **before the first Activity shows**. Every millisecond spent there delays
startup (Phase 7). Keep it small: DI (Hilt does this), crash reporting, logging. Defer everything
else.

ContentProviders are created even **before** `Application.onCreate()`. That's why libraries used
empty ContentProviders for auto-init (WorkManager, Firebase). The **App Startup** library
(`androidx.startup`) merges them into one provider and lets you make initializers lazy.

---

## 2. Activity lifecycle in detail

```
onCreate(savedInstanceState)
   │
onStart()            ← visible
   │
onResume()           ← foreground, receives input
   │
[ RUNNING ]
   │
onPause()            ← partially obscured / losing focus
   │
onStop()             ← not visible       ↘ onRestart() → onStart() (user returns)
   │
onSaveInstanceState(outState)   (API 28+: after onStop; before 28: before onStop)
   │
onDestroy()          ← finishing OR configuration change
```

### What each callback is for

| Callback | Do here | Don't do here |
|---|---|---|
| `onCreate` | `setContent { }`, read the saved state, get the ViewModel | heavy I/O (delays the first frame) |
| `onStart` | start what the user must *see* (UI flow collection: `repeatOnLifecycle(STARTED)` does it) | |
| `onResume` | exclusive resources: camera, high-rate sensors | long work |
| `onPause` | release exclusive resources; must be **fast** (the next Activity waits) | network or database saves |
| `onStop` | stop UI updates; save drafts to disk quickly | |
| `onDestroy` | cleanup not tied to configuration | relying on it (not called when the process is killed) |

**When the system kills your process in the background, `onDestroy` is NOT called.** Save in
`onStop`, or better, continuously.

### Real sequences you must know

1. **Launch:** `onCreate → onStart → onResume`
2. **Rotation:** `onPause → onStop → onSaveInstanceState → onDestroy`, then on the new instance
   `onCreate(bundle) → onStart → onRestoreInstanceState(bundle) → onResume`. The `ViewModel`
   survives, `rememberSaveable` is restored, and plain `remember` is lost.
3. **Home:** `onPause → onStop → onSaveInstanceState`. Returning:
   `onRestart → onStart → onResume`.
4. **Back on the root launcher Activity (Android 12+):** the Activity is **moved to the
   background, not finished**. Before 12 it was destroyed. Don't assume Back means destroy.
5. **A opens B:** `A.onPause → B.onCreate → B.onStart → B.onResume → A.onStop`. `A.onStop`
   comes **after** `B.onResume`, which is why `onPause` must be fast.
6. **Dialog-themed or transparent Activity on top:** A gets `onPause` only (still visible).
7. **Multi-window (Android 10+ multi-resume):** all visible activities are resumed. Only one is
   "top resumed" (`onTopResumedActivityChanged`). If you release the camera only in `onPause`, the
   other window's app can't take it.
8. **Process death in the background:** no callbacks. Later: a new process, then
   `Application.onCreate`, then `Activity.onCreate(savedInstanceState != null)` (file 02).

### `isFinishing` and `isChangingConfigurations`

They tell you whether the Activity is going away for good or just being recreated.
`ViewModel.onCleared()` uses this logic: it's called only when the owner is really finishing.

---

## 3. Fragment and view lifecycles

Even Compose apps meet fragments through `DialogFragment`, `BottomSheetDialogFragment`, libraries
and older screens. A Fragment has **two** lifecycles:
- the **Fragment** (`onCreate` … `onDestroy`): the object,
- its **view** (`onCreateView` … `onDestroyView`): destroyed and recreated while the Fragment
  lives (back stack, ViewPager).

**Classic leak:** observing with `this` instead of `viewLifecycleOwner`. Observers pile up each time
the view is recreated, and they keep references to destroyed views.

```kotlin
// ❌ leaks and duplicates
viewModel.state.observe(this) { binding.render(it) }

// ✅
viewLifecycleOwner.lifecycleScope.launch {
    viewLifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.state.collect { binding.render(it) }
    }
}
```

### "Can not perform this action after onSaveInstanceState"

After `onSaveInstanceState`, fragment state is already saved. A later `commit()` would be lost after
process death, so it throws. Typical cause: a fragment transaction or `DialogFragment.show()` called
from an async callback while the app is in the background. Fixes, best first:
1. trigger UI actions only while STARTED (collect events with `repeatOnLifecycle`),
2. keep the pending action in state and perform it when visible again,
3. `commitAllowingStateLoss()` only if losing it after process death is acceptable.

---

## 4. The Lifecycle library

```
States:  INITIALIZED → CREATED → STARTED → RESUMED
Events:  ON_CREATE, ON_START, ON_RESUME (up)   ON_PAUSE, ON_STOP, ON_DESTROY (down)
```

- `LifecycleOwner`: Activity, Fragment, `viewLifecycleOwner`, `NavBackStackEntry`, and
  `ProcessLifecycleOwner` (the whole app).
- `DefaultLifecycleObserver`: lifecycle-aware components register these instead of being called
  manually.

```kotlin
class LocationTracker(private val client: FusedLocationProviderClient) : DefaultLifecycleObserver {
    override fun onStart(owner: LifecycleOwner) { startUpdates() }
    override fun onStop(owner: LifecycleOwner) { stopUpdates() }
}
lifecycle.addObserver(LocationTracker(client))
```

### `repeatOnLifecycle`

```kotlin
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.state.collect { render(it) }   // new coroutine each START, cancelled each STOP
    }
}
```

Cancelling the collector also stops the upstream (with `WhileSubscribed`). The deprecated
`launchWhenStarted` only **suspended** the collector, so the upstream kept running in the
background. `collectAsStateWithLifecycle()` does the same as `repeatOnLifecycle` for Compose.

### `ProcessLifecycleOwner`

App-level lifecycle: `ON_START` when the first activity starts, and `ON_STOP` about **700 ms**
after the last one stops (the delay avoids false events on rotation). Use it for "app went to the
background": locking medical records, pausing sync, session analytics.

---

## 5. Configuration changes

A change in `Configuration` triggers them:
- orientation and screen size (rotation, foldables, split screen, freeform windows),
- **locale**, **night mode**, **font scale**, density,
- keyboard, UI mode.

By default the Activity is **destroyed and recreated** so resources reload.

```xml
<activity android:name=".MainActivity"
    android:configChanges="orientation|screenSize|screenLayout|smallestScreenSize|keyboardHidden" />
```

With this, `onConfigurationChanged()` is called instead of recreating. For single-Activity Compose
apps it's reasonable for size and orientation changes: Compose re-lays out from
`LocalConfiguration`. But:
- it **doesn't** handle process death,
- don't add `locale`/`uiMode` unless you handle them,
- Google encourages handling size changes yourself for large screens.

---

## 6. Tasks, back stack and launch modes

A **task** is a stack of activities shown as one entry in Recents. It matters for **deep links and
notifications**.

| `launchMode` | Behavior |
|---|---|
| `standard` | always a new instance |
| `singleTop` | if already **on top**, reuse it and call `onNewIntent()` |
| `singleTask` | one instance per task; clears activities above it |
| `singleInstance` / `singleInstancePerTask` | alone in its task |

Flags: `FLAG_ACTIVITY_NEW_TASK` (required from a non-Activity context),
`FLAG_ACTIVITY_CLEAR_TOP`, `FLAG_ACTIVITY_SINGLE_TOP`.

**Deep link pitfall:** with `singleTop`, a second notification tap arrives in `onNewIntent()`, not
`onCreate()`. With Navigation, call `navController.handleDeepLink(intent)` from `onNewIntent`.

**Task hijacking ("StrandHogg"):** a malicious app with the same `taskAffinity` can insert itself
into your task. Keep the default affinity, and set `taskAffinity=""` on sensitive activities when
appropriate.

---

## 7. Services and receivers: the modern rules

Since Android 8:
- no background `Service` starts while the app is in the background (use WorkManager or a
  foreground service),
- most **implicit broadcasts** aren't delivered to manifest receivers (exceptions include
  `BOOT_COMPLETED` and `LOCALE_CHANGED`),
- runtime receivers need `ContextCompat.registerReceiver(…, RECEIVER_NOT_EXPORTED)`. Android 14
  requires an explicit exported/not-exported flag.

`onReceive` runs on the main thread with about **10 s** available. Use `goAsync()` or enqueue
WorkManager for longer work. File 03 goes deeper.

---

## Pitfalls

1. Doing work in `onDestroy` and expecting it on process death.
2. Slow `onPause`.
3. Fragment observers on `this` instead of `viewLifecycleOwner`.
4. Fragment transactions or dialogs from async callbacks after `onSaveInstanceState`.
5. Reading deep links only in `onCreate` with `singleTop`.
6. Assuming Back destroys the root Activity on Android 12+.
7. `launchWhenStarted` (deprecated; keeps upstream work alive).
8. Heavy `Application.onCreate` or ContentProvider init.

---

## Interview questions

1. Lifecycle callbacks during rotation, Home, and A→B navigation?
2. Why must `onPause` be fast?
3. When is `onDestroy` not called?
4. Fragment lifecycle vs view lifecycle: what bug does it cause?
5. Cause and proper fix of "Can not perform this action after onSaveInstanceState"?
6. `repeatOnLifecycle` vs `launchWhenStarted`?
7. What triggers config changes? What does `android:configChanges` not solve?
8. `singleTop` + `onNewIntent` with notification deep links?
9. Uses of `ProcessLifecycleOwner`?
10. Why can't Activities have constructor parameters?

---

## Exercises

1. **Lifecycle logger:** a `DefaultLifecycleObserver` logging every event with timestamps. Run
   sequences 1–8 (including split screen and a dialog-themed Activity) and record the order.
2. **Back behavior:** on Android 12+, press Back on the root screen and reopen. Is it a cold or warm
   start? Prove it with logs.
3. **Deep link + singleTop:** tap two different appointment notifications in a row. Fix
   `onNewIntent`.
4. **Audit your apps:** flow collection points, any `launchWhenX`, `Application.onCreate` work.
5. **Background lock:** with `ProcessLifecycleOwner`, lock the medical profile after more than 1
   minute in the background.

---

## Resources (with what you'll learn there)

### Official documentation
- **The activity lifecycle**: https://developer.android.com/guide/components/activities/activity-lifecycle
  - Official definitions of every callback and its state.
  - The rule that `onPause` is short and that heavy shutdown work belongs in `onStop`.
  - The table of which state is "killable" by the system.
  - How `onSaveInstanceState` relates to `onStop` on API 28+.
- **Handling lifecycles with lifecycle-aware components**: https://developer.android.com/topic/libraries/architecture/lifecycle
  - The `Lifecycle` states/events diagram.
  - `DefaultLifecycleObserver`, `LifecycleOwner` and `ProcessLifecycleOwner`.
  - Best practices: keep Activities lean and move logic into lifecycle-aware components.
- **Tasks and the back stack**: https://developer.android.com/guide/components/activities/tasks-and-back-stack
  - Launch modes and intent flags, with diagrams of how stacks change.
  - The Android 12 change: Back moves root launcher activities to the background.
- **Handle configuration changes**: https://developer.android.com/guide/topics/resources/runtime-changes
  - Which changes cause recreation.
  - The trade-offs of `android:configChanges`.
  - Recommendation: use ViewModel + saved state rather than opting out.
- **App Startup**: https://developer.android.com/topic/libraries/app-startup
  - How to replace many library ContentProviders with one.
  - `Initializer<T>` dependencies.
  - Lazy initialization by disabling auto-init in the manifest.
- **Background execution limits (Android 8)**: https://developer.android.com/about/versions/oreo/background
  - The exact rules for background services.
  - The list of implicit broadcast exceptions still allowed in the manifest.

### Articles and talks (search by exact title)
- **"The Android Lifecycle cheat sheet" (parts I–IV)**, Jose Alcérreca, *Android Developers*
  (Medium)
  - Diagrams for single Activity, multiple Activities, Fragments and ViewModels.
  - Exact callback order in rotation, navigation and Back scenarios. Print part I and keep it on
    your desk.
- **"A safer way to collect flows from Android UIs"**, Manuel Vivo, *Android Developers* (Medium)
  - Why `launchWhenStarted` wastes resources.
  - How `repeatOnLifecycle` cancels and restarts collection.
  - Measurements of upstream work saved.
- **"repeatOnLifecycle API design story"**, Manuel Vivo, *Android Developers* (Medium)
  - Why the API is a suspend function that cancels instead of suspending.
  - Rejected alternatives and the race conditions they had.
- **"Fragments: Past, Present, and Future"**, Ian Lake, Android Dev Summit 2019 (YouTube)
  - Why Fragments have two lifecycles.
  - The roadmap that produced `viewLifecycleOwner`, `FragmentFactory` and the result APIs.
- **"Android StrandHogg vulnerability"**, Promon research write-up
  - How task affinity was abused to show phishing screens on top of real apps.
  - Why affinity settings matter for security.

### Source code worth reading
- `androidx.lifecycle.RepeatOnLifecycle.kt`: about 100 lines showing the exact launch/cancel
  logic.
- `androidx.activity.ComponentActivity`: how `ViewModelStore` survives configuration changes
  (`onRetainNonConfigurationInstance`).

### Books
- *Android Programming: The Big Nerd Ranch Guide*, 5th ed.: hands-on lifecycle chapters with
  exercises.

---

## Checklist

- [ ] I recorded the real callback order for 8 scenarios
- [ ] I can explain Fragment vs view lifecycle bugs
- [ ] I fixed deep link handling with onNewIntent
- [ ] I audited flow collection in my apps
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
