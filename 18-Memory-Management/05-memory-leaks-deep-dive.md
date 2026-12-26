# Memory Leaks: Deep Dive and Heap Dump Analysis

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 7 file 02 (LeakCanary basics), files 02–04

## Why it matters

A leak keeps memory that the app no longer needs. Leaked activities hold their whole view tree,
bitmaps and ViewModels' references: often 5–50 MB per leak. Leaks add up during a session (a
doctor opens 40 patient files in a day), make the app a bigger target for lmkd, cause
`OutOfMemoryError`, and slow everything with more GC work.

Phase 7 introduced LeakCanary. Here you go deeper: **modern leak patterns** (coroutines, Flow,
Compose, Hilt, Navigation), **how LeakCanary works inside**, reading **heap dumps** like an expert
(dominators, retained size, paths to GC roots), and **preventing leaks in CI**.

---

## 1. What counts as a leak on Android

An object is leaked when it is **reachable** but **should be dead**, according to its lifecycle:
- an `Activity` after `onDestroy()`,
- a `Fragment` after `onDestroy()`, or its **view** after `onDestroyView()`,
- a `ViewModel` after `onCleared()`,
- a `View` detached from its window and not reused,
- a Compose `Recomposer` or composition after it's disposed,
- a `Service` after `onDestroy()`.

LeakCanary watches exactly these objects. Your own objects can be watched too (section 3).

**Not leaks:** objects that are kept on purpose (caches with limits, singletons by design), and
objects that are freed a bit later (for example a pending message that runs in 2 seconds). The
question is always: **"should this be dead now, according to its lifecycle?"**

---

## 2. Leak patterns: classic and modern

### Classic
| Pattern | Example | Fix |
|---|---|---|
| Static / singleton holds a `Context` | `object Analytics { lateinit var ctx: Context }` set with an Activity | use `applicationContext` |
| Listener not unregistered | `locationManager.requestLocationUpdates(…, activity)` without removal | unregister in the matching lifecycle callback, or use lifecycle-aware APIs |
| Inner class / anonymous class in a long-lived object | an anonymous `Runnable` posted with a delay, holding the Activity | remove callbacks in `onDestroy`, or use lifecycle-aware coroutines |
| `Handler` delayed messages | `handler.postDelayed({ … }, 60_000)` | `removeCallbacksAndMessages(null)` |
| Fragment view binding kept after `onDestroyView` | `private var binding` never cleared | set it to null in `onDestroyView` |
| Threads that outlive the screen | a `Thread` with a reference to the Activity | structured concurrency (coroutines) |
| `WebView` | it holds its Context and is hard to free | create it with the application context where possible, call `destroy()`, and remove it from the parent |
| System services caching the context (old platform bugs) | `InputMethodManager` leaks on old versions | LeakCanary knows these ("library leaks") |

### Coroutines and Flow
- **`GlobalScope.launch { }` that captures the Activity or ViewModel.** It never gets cancelled.
  Use `viewModelScope`, `lifecycleScope`, or an injected application scope that doesn't capture UI
  objects.
- **Collecting a Flow with `lifecycleScope.launch` (without `repeatOnLifecycle`)** keeps collecting
  in the background. In fragments, using `lifecycleScope` instead of
  `viewLifecycleOwner.lifecycleScope` keeps the **view** alive after `onDestroyView`.
- **`callbackFlow` without `awaitClose { unregister() }`**: the callback stays registered forever.
- **`shareIn` / `stateIn` in an application scope with `SharingStarted.Eagerly`**, where the
  upstream captures a screen object.
- **Long-lived objects storing lambdas** that capture `this` (a ViewModel passes `{ updateUi() }`
  to a repository singleton, which stores it).

### Compose
- **Capturing the Activity in a long-lived object:** for example
  `remember { ExternalManager(LocalContext.current as Activity) }` stored in a singleton.
- **`DisposableEffect` without the cleanup** in `onDispose` (listeners, sensors, broadcast
  receivers).
- **`LocalContext.current` stored in a ViewModel**. ViewModels outlive activities after rotation.
- **Lambdas in `remember` that capture old state**: not a leak in the classic sense, but they keep
  old objects alive and cause bugs. Use `rememberUpdatedState`.
- **`ComposeView` in a Fragment**: set the right `ViewCompositionStrategy`
  (`DisposeOnViewTreeLifecycleDestroyed`), or the composition outlives the fragment's view.

### Architecture-level
- **ViewModel holding a View, Activity, Fragment or `Context`** (only `Application` is OK, through
  `AndroidViewModel` or an injected application context).
- **Hilt:** injecting an Activity-scoped object into a `@Singleton`, which effectively stores the
  activity. (Hilt prevents some of these at compile time, but not when you pass objects at runtime.)
- **Navigation back stacks** that grow forever (navigating to the same screen repeatedly without
  `launchSingleTop`), which keeps many screens' state alive. This is not a leak by definition, but
  the effect is the same.
- **Unbounded caches:** a `HashMap` cache with no size limit is the "leak" that LeakCanary never
  reports. Use `LruCache` or an expiring cache.

---

## 3. How LeakCanary works inside

1. **Watching:** when an object should die (for example on `Activity.onDestroy`),
   `ObjectWatcher` stores a **`KeyedWeakReference`** to it, associated with a `ReferenceQueue`.
2. **Waiting:** after **5 seconds**, it runs a GC and checks the queue. If the weak reference was
   cleared, the object was collected: fine. If not, the object is **retained**.
3. **Threshold:** when the number of retained objects reaches a threshold (**5 by default while the
   app is visible**, 1 when it's in the background), LeakCanary **dumps the heap**
   (`Debug.dumpHprofData`). This freezes the app for a few seconds, which is why it's debug-only.
4. **Analysis (Shark):** LeakCanary's heap analyzer, **Shark**, parses the `.hprof` file, finds the
   retained objects, and computes the **shortest strong reference path from a GC root** to each.
5. **Grouping:** leaks with the same path signature are grouped. Known platform and library leaks
   are marked as **library leaks** (you usually can't fix them).

**Watching your own objects:**

```kotlin
class AppointmentDetailsPresenter {
    fun destroy() {
        AppWatcher.objectWatcher.expectWeaklyReachable(this, "Presenter destroyed")
    }
}
```

**Leak detection in tests and CI:**

```kotlin
// UI test: fail the test if a leak is detected after it passes
@get:Rule val rules = RuleChain.outerRule(DetectLeaksAfterTestSuccess()).around(composeTestRule)
```

- LeakCanary's `leakcanary-android-instrumentation` artifact runs the detection in instrumented
  tests. Run your main UI flows in CI with it, and fail the build on new application leaks.
- **Shark CLI** (`shark-cli`) can analyze heap dumps from any device, or from production dumps (if
  you collect them, with care for PHI, see section 6).

---

## 4. Reading a leak trace

```
┬───
│ GC Root: Thread object
│
├─ com.medicaprof.core.sync.SyncManager instance          ← a singleton (Leaking: NO)
│    ↓ SyncManager.listeners
│                  ~~~~~~~~~
├─ java.util.ArrayList instance
│    ↓ ArrayList[0]
├─ com.medicaprof.feature.calendar.CalendarScreen$onCreate$1 instance   ← an anonymous listener
│    ↓ CalendarScreen$onCreate$1.this$0
│                                ~~~~~~
╰→ com.medicaprof.feature.calendar.CalendarActivity instance
     Leaking: YES (Activity#mDestroyed is true)
     Retaining 8.2 MB in 31,402 objects
```

- Read **from the top (GC root) down**. LeakCanary marks each node as `Leaking: NO` (it should be
  alive), `YES` (it should be dead), or `UNKNOWN`.
- **The bug is between the last `NO` and the first `YES`.** The `~~~` underlines show the suspicious
  references. Here, `SyncManager.listeners` keeps a listener that references `CalendarActivity`:
  the listener was never removed.
- **Fix the reference, not the symptom.** Don't null out fields everywhere. Remove the listener in
  the correct lifecycle callback, or change the API to be lifecycle-aware (return a `Flow`, or
  take a `LifecycleOwner`).

---

## 5. Heap dump analysis like an expert

Take a heap dump with the Android Studio **Memory Profiler** ("Capture heap dump"), with
`adb shell am dumpheap <pid> /data/local/tmp/x.hprof`, or from LeakCanary. Convert it for other
tools with `hprof-conv` (in the SDK platform-tools) to analyze it in **Eclipse MAT**.

**Concepts:**
- **Shallow size:** the object's own size.
- **Retained size:** the memory that would be freed if this object were collected.
- **Dominator tree:** object A **dominates** B if every path from the roots to B goes through A.
  The dominator tree shows **who really holds memory**. Sorting by retained size finds the big
  holders immediately.
- **Paths to GC roots** (excluding weak/soft references): why an object is still alive.

**A typical investigation:**
1. Reproduce: open and close the patient details screen **10 times**, then trigger GC (the trash
   can icon in the profiler) and dump.
2. In the Studio heap dump, filter by your package. Studio flags **"Activity / Fragment leaks"**
   automatically.
3. Look at the **instance count**: 10 `PatientDetailsViewModel` instances when only 0–1 should
   exist means a leak.
4. Select an instance → **References** → "Show nearest GC root only" → follow the path.
5. For "memory is high but nothing leaks": sort classes by **retained size**. The usual answers are
   `byte[]` (bitmaps before Android 8, buffers), big `HashMap`s (caches), `String`s (JSON kept in
   memory), and lists of models.
6. **Compare two dumps** (before and after an action) to see what grew. MAT has a "compare basket".

**MAT power features:** OQL queries (`SELECT * FROM com.medicaprof..*ViewModel`), "Leak Suspects"
report, duplicate strings report, and collections fill-ratio (big empty HashMaps).

---

## 6. Leaks in production

- LeakCanary is debug-only, but you can still find leaks after release:
  - **memory growth metrics:** Java heap and PSS sampled at screen changes, sent as analytics or
    performance traces (Phase 16 file 05). A heap that grows with session length suggests leaks.
  - `ApplicationExitInfo` low-memory exits rising with session length (file 04).
  - OOM crash clusters on a specific flow.
  - **Opt-in heap dumps from internal testers** (dogfood builds with LeakCanary enabled, or
    LeakCanary's `leakcanary-android-release` in a special build).
- **Heap dumps contain everything in memory, including PHI and tokens.** Never upload production
  heap dumps from real users without consent and strict handling. Prefer internal builds with test
  data.

---

## 7. Preventing leaks by design

- **Lifecycle-aware APIs everywhere:** `collectAsStateWithLifecycle`, `repeatOnLifecycle`,
  `DefaultLifecycleObserver`, `DisposableEffect`, `callbackFlow` + `awaitClose`.
- **Structured concurrency:** no `GlobalScope`. Every coroutine has an owner scope that gets
  cancelled.
- **Repositories expose `Flow`s** instead of storing listeners from callers.
- **ViewModels never hold UI types.** Lint rules and code review check this. Detekt rules can flag
  `Context` fields in ViewModels.
- **Bounded caches only** (`LruCache`, Caffeine on the server, Room for big data).
- **CI:** LeakCanary instrumentation tests on the main flows (login → calendar → appointment
  details → chat → logout).

---

## Pitfalls

- Treating LeakCanary warnings as noise, or disabling it because "it's slow".
- Fixing leaks by nulling out fields everywhere instead of fixing the owner's lifecycle.
- `lifecycleScope` instead of `viewLifecycleOwner.lifecycleScope` in fragments.
- `callbackFlow` without `awaitClose`.
- Storing `Context`, views or Activity-scoped objects in ViewModels or singletons.
- Unbounded caches (invisible to LeakCanary).
- Analyzing a heap dump without triggering GC first, so garbage looks like leaks.
- Uploading production heap dumps with patient data.

---

## Interview questions

1. What's a memory leak on a garbage-collected platform?
2. Explain how LeakCanary detects a leak, step by step.
3. How do you read a leak trace, and where's the bug?
4. What is retained size, and what is a dominator tree?
5. Give three leak patterns with coroutines or Flow, and their fixes.
6. Give two Compose-specific leak patterns.
7. How do you prevent leaks from coming back (CI)?
8. Why are production heap dumps risky in a medical app?

---

## Exercises

1. **Plant and find.** In a sample app, plant 5 leaks: a singleton listener, a `Handler` delayed
   post, a `callbackFlow` without `awaitClose`, a ViewModel with a `Context`, and a `ComposeView`
   with the wrong strategy. Find each one with LeakCanary, and fix it properly.
2. **Heap dump drill.** Open and close the appointment details screen 10 times in Pro. Take a heap
   dump after GC, count the instances of the screen's classes, and explain any extras.
3. **MAT.** Convert a dump with `hprof-conv`, open it in Eclipse MAT, run "Leak Suspects" and the
   duplicate strings report. Write down the top 3 retained-size holders.
4. **CI leak test.** Add `DetectLeaksAfterTestSuccess` to 3 instrumented UI tests of the main flow,
   and run them in CI.
5. **Production signal.** Report Java heap and PSS at each screen change (sampled, no PHI). Plot
   memory vs session length.

---

## Resources (with what you'll learn there)

### Official documentation and tools
- **LeakCanary documentation**: https://square.github.io/leakcanary/
  - How it works (watching, dumping, analysis), reading traces, library leaks, configuration, and
    using it in tests.
- **LeakCanary: Fundamentals / How LeakCanary works**: https://square.github.io/leakcanary/fundamentals-how-leakcanary-works/
  - The detailed internal flow, with weak references, the 5-second wait and the retained threshold.
- **Shark (heap analyzer) and shark-cli**: https://square.github.io/leakcanary/shark/
  - Analyzing hprof files outside the app and writing custom inspectors.
- **Capture a heap dump (Android Studio Memory Profiler)**: https://developer.android.com/studio/profile/capture-heap-dump
  - Taking dumps, the automatic Activity/Fragment leak detection, and the references view.
- **Eclipse Memory Analyzer (MAT)**: https://eclipse.dev/mat/
  - Dominator tree, Leak Suspects, OQL and comparing dumps (with `hprof-conv` for Android dumps).
- **Lifecycle-aware components and `repeatOnLifecycle`**: https://developer.android.com/topic/libraries/architecture/coroutines#restart
  - Collecting flows safely without leaks.
- **Compose side effects (`DisposableEffect`, `rememberUpdatedState`)**: https://developer.android.com/develop/ui/compose/side-effects
  - Cleaning up resources in composables.
- **ComposeView `ViewCompositionStrategy`**: https://developer.android.com/develop/ui/compose/migrate/interoperability-apis/compose-in-views#composition-strategy
  - Choosing the right disposal strategy in fragments.

### Articles and talks (search by exact title)
- **"LeakCanary 2: leaner, better, faster, Kotlin"** and other posts by **Pierre-Yves Ricau** (py.hashnode.dev / Medium)
  - Deep insights from LeakCanary's author: Shark, leak trace design, and common leak causes.
- **"Everything you need to know about memory leaks in Android"** (Ali Asadi, ProAndroidDev)
  - A broad catalogue of leak patterns with fixes.
- **"A safer way to collect flows from Android UIs"** (Manuel Vivo, Android Developers Medium)
  - Why `launchWhenStarted` and plain `lifecycleScope.launch` leak work, and how `repeatOnLifecycle`
    fixes it.
- **"Memory leaks in Jetpack Compose"** (community articles; search by title)
  - Compose-specific leak sources like ViewModel context capture and missing disposals.
- **"Memory Analyzer: dominator tree explained"** (Eclipse MAT docs, "Dominator Tree" and "Shallow vs. Retained Heap" pages)
  - Clear definitions with diagrams.

---

## Checklist

- [ ] I can recognize classic, coroutine/Flow, Compose and architecture-level leaks
- [ ] I can explain LeakCanary's internals and read leak traces
- [ ] I can analyze heap dumps with dominators and retained size
- [ ] I have leak detection in CI for the main flows
- [ ] I monitor memory growth in production without collecting PHI

## My notes

_Write your 5-line summary here after finishing the file._
