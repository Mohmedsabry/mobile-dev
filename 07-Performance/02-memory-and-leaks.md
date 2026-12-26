# Memory Management and Leaks

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** file 01, Phase 1 (JVM basics), Phase 2 (lifecycle)

> **Go deeper:** this file is the practical introduction. [Phase 18: Memory Management](../18-Memory-Management/00-overview.md) covers every topic here in depth (GC, lmkd, leaks, bitmaps, native memory, measuring).

## Why it matters

Memory problems show up as:
- `OutOfMemoryError` crashes,
- GC pauses that cause jank,
- the app being **killed in the background** more often (users lose their place),
- slowdowns on the low-end devices common in your market.

Leaks are especially sneaky: everything works in a 2-minute test, then crashes after 30 minutes of
real use.

---

## 1. How memory works on Android (ART)

### The managed heap
- Each app process has a **heap limit** (`ActivityManager.memoryClass`, typically 192–512 MB;
  `largeHeap` raises it, but don't use that as a fix).
- **ART's garbage collector** frees objects that are **unreachable from GC roots**.
  - GC roots: static fields, active thread stacks (local variables), JNI references, system
    references.
- ART uses a **concurrent copying (CC) collector** with **generational** collection (Android 10+
  re-enabled young-generation collection):
  - most objects die young (temporary lists, strings), so young collections are frequent and
    cheap,
  - long-lived objects get promoted and collected less often.
- GC is mostly concurrent, but **allocation churn** (many short-lived objects per frame) still
  causes extra GC work and can contribute to jank. Compose's lambdas and boxed values in hot loops
  are typical sources.

### Other memory you don't see in the Java heap
- **Native heap:** bitmaps' pixel data (since Android 8, bitmap pixels live in native memory),
  native libraries, and some framework buffers.
- **Graphics:** GPU textures and surfaces (hardware bitmaps live here).
- **Code:** dex/oat mapped files.
- The **PSS/RSS** total is what the system considers when deciding which apps to kill.

### Low-memory killer (LMK)
When the device runs low, `lmkd` kills processes by priority: cached background apps first, then
services, then visible, and finally foreground. **A smaller memory footprint means your app
survives longer in the background**, so users return to where they were instead of a cold start.
(Phase 2: process death and `SavedStateHandle` are the defense.)

---

## 2. What a leak is

A leak is an object that's **no longer needed but still reachable**, so the GC can't free it. On
Android, the classic case is a destroyed **Activity** (with its whole View/Compose tree, often
megabytes) still referenced from something long-lived.

### Common leak patterns

| Leak | Example | Fix |
|---|---|---|
| **Static reference to a Context/View** | `companion object { lateinit var activity: Activity }` | never store Activity/View statically. Use `applicationContext` |
| **Singleton holding an Activity context** | `@Singleton class Prefs(context: Context)` given an Activity | inject `@ApplicationContext` |
| **Listeners/callbacks not unregistered** | `locationManager.requestLocationUpdates(this)` in an Activity, never removed | unregister in the matching lifecycle callback, or use lifecycle-aware components / `DisposableEffect` |
| **Coroutines outliving their scope** | `GlobalScope.launch { … activity.update() }` | lifecycle scopes (`viewModelScope`, `lifecycleScope`), structured concurrency |
| **ViewModel holding Views/Context/Composables** | `class VM : ViewModel() { var view: TextView? }` | ViewModels hold state only. `AndroidViewModel` with Application if needed |
| **Inner classes and lambdas capturing the outer Activity** | anonymous `Runnable` posted with a long delay on a `Handler` | remove callbacks in `onDestroy`, use lifecycle-aware coroutines |
| **Fragment view references after `onDestroyView`** | `private var binding: FragmentBinding` kept | null it in `onDestroyView` (classic View Fragments) |
| **Caches without bounds** | `object Cache { val map = HashMap<String, Bitmap>() }` | `LruCache`, sizes, clear on logout/trim |
| **Compose: remembered objects capturing Activity** | `remember { SomeSdk(activity) }` in a composable that outlives the config change? (rare) | `DisposableEffect` with cleanup. Don't store Activity in long-lived holders |
| **WebView** | WebViews hold references to their Context | create with application context where possible, `destroy()` it, isolate in a separate process for heavy use |
| **Third-party SDKs** | SDKs that keep the Activity passed to `init` | pass application context, report to the vendor |

### Not every retention is a leak
- Objects retained **for a short time** (until a coroutine finishes, or a request completes) are
  normal.
- Caches retain on purpose, as long as they're bounded.

---

## 3. LeakCanary

LeakCanary (Square) detects leaks automatically in debug builds:

```kotlin
dependencies { debugImplementation("com.squareup.leakcanary:leakcanary-android:<latest>") }
// That's it — no code needed. It auto-installs via a ContentProvider in debug builds.
```

### How it works
1. It hooks into lifecycle callbacks. When an Activity, Fragment, Fragment View, ViewModel or
   Service is destroyed, it adds the object to a list of **watched objects** with a
   `WeakReference`.
2. After about 5 seconds and a GC, if the weak reference isn't cleared, the object is
   **retained**.
3. When enough retained objects pile up (5 when visible, 1 when in the background), it **dumps the
   heap** (`.hprof`).
4. It analyzes the dump with **Shark** (its heap analyzer): it finds the **shortest strong
   reference path from GC roots** to the retained object, the **leak trace**.
5. It groups leaks by **signature** and notifies you.

### Reading a leak trace

```
┬───
│ GC Root: Global variable in native code
│
├─ com.medicaprof.sdk.AnalyticsSdk instance
│    Leaking: NO (AnalyticsSdk↓ is not leaking and a class is never leaking)
│    ↓ AnalyticsSdk.listener
│                   ~~~~~~~~
├─ com.medicaprof.pro.MainActivity$onCreate$1 instance
│    Leaking: UNKNOWN
│    Anonymous class implementing AnalyticsListener
│    ↓ MainActivity$onCreate$1.this$0
│                              ~~~~~~
╰→ com.medicaprof.pro.MainActivity instance
     Leaking: YES (ObjectWatcher was watching this because MainActivity received Activity#onDestroy() callback)
```

How to read it:
- Read from **top (GC root) to bottom (leaked object)**.
- `Leaking: NO` nodes are fine. `YES` nodes are leaking. The bug is in the references (`~~~~`
  underlined) **between the last NO and the first YES**.
- Here, the SDK's `listener` field keeps an anonymous listener that captures `MainActivity`
  (`this$0`). The fix is to unregister the listener in `onDestroy`, or to not capture the Activity.

### Beyond the defaults
- Watch custom objects: `AppWatcher.objectWatcher.expectWeaklyReachable(obj, "reason")`.
- **LeakCanary in UI tests:** `leakcanary-android-instrumentation` +
  `DetectLeaksAfterTestSuccess` rule fails tests that leak.
- **Shark CLI** analyzes heap dumps from any build (including production dumps you collect).

---

## 4. Heap dumps and analysis

In the Studio Memory Profiler:
1. Use the app through the flow (open and close a screen five times).
2. Force GC (trash can icon).
3. **Capture a heap dump.**
4. Filter by your package. Look for:
   - **destroyed Activities still present** (Studio flags "Activity/Fragment leaks"),
   - classes with unexpected **instance counts** (12 `DoctorDetailsViewModel` instances after
     closing the screen?),
   - the largest **retained sizes** (what would be freed if this object died),
   - big `byte[]` / `Bitmap` objects.
5. Select an instance → **References** → "Jump to the nearest GC root" (that's the leak path).

**Shallow size** is the object itself. **Retained size** is the object plus everything only it
keeps alive. Optimize retained size.

---

## 5. Bitmaps and image memory

Images are usually the biggest memory consumer.

**Bitmap memory = width × height × bytes per pixel.**

| Image | Config | Memory |
|---|---|---|
| 4000×3000 photo | ARGB_8888 (4 B/px) | **48 MB** |
| Same decoded at 400×300 | ARGB_8888 | 0.48 MB |
| 4000×3000 | RGB_565 (2 B/px, no alpha) | 24 MB |
| Hardware bitmap | in GPU memory | doesn't count against the Java heap (but still uses memory) |

The file size (a 500 KB JPEG) is irrelevant. **Decoded pixel size** is what matters.

Rules:
- **Decode at display size.** Coil does this automatically with Compose `AsyncImage` (it measures
  constraints), or with an explicit `.size()` in requests (Phase 5, file 04).
- Ask the backend for **appropriately sized images** (thumbnails, `?w=200`, CDN resizing), which
  also saves bandwidth.
- Avoid loading huge images for small avatars in lists. A list of 50 full-size doctor photos can
  OOM a low-end phone.
- Use **vector drawables** for icons (resolution-independent, tiny), but not for complex
  illustrations (expensive to rasterize repeatedly).
- **Hardware bitmaps** (Coil default on API 26+ when possible) reduce heap pressure. They're
  immutable, and you can't read pixels without copying.
- Large medical images (scans) need **subsampling/tiled decoding** (`BitmapRegionDecoder`, or
  libraries like SubsamplingScaleImageView / Telephoto for Compose) for zoomable viewers.

---

## 6. Responding to memory pressure

```kotlin
class App : Application(), ComponentCallbacks2 {
    override fun onTrimMemory(level: Int) {
        super.onTrimMemory(level)
        when {
            level >= ComponentCallbacks2.TRIM_MEMORY_BACKGROUND -> {        // app in background, system low
                imageLoader.memoryCache?.clear()
                inMemoryCaches.clearAll()
            }
            level >= ComponentCallbacks2.TRIM_MEMORY_UI_HIDDEN -> {        // UI no longer visible
                imageLoader.memoryCache?.trimToSize(imageLoader.memoryCache!!.maxSize / 2)
            }
        }
    }
}
```

Several `TRIM_MEMORY_RUNNING_*` levels were deprecated in API 34. Focus on `UI_HIDDEN` and
`BACKGROUND`.

### Low-memory devices
- `ActivityManager.isLowRamDevice()` (Android Go devices with 1–2 GB RAM). Reduce cache sizes,
  disable heavy animations, and lower image quality.
- Test on a **low-end device or emulator** (2 GB RAM, slow CPU). Your Pixel hides problems.
- **Android Go / entry-level** devices are common in Egypt and other emerging markets. That's your
  user base.

---

## 7. Allocation churn and Compose

- Allocations in **hot paths** (draw lambdas, scroll callbacks, per-frame animations) create GC
  pressure.
  - Avoid allocating `Path`, `Paint`, `Brush` or lists inside `drawBehind`/`Canvas` on every
    frame. `remember` them, or use `drawWithCache`.
- Boxed primitives: `mutableStateOf<Int>` boxes, so prefer `mutableIntStateOf`,
  `mutableFloatStateOf`, `mutableLongStateOf`.
- Collections operations in composition (`list.filter {}.map {}` on each recomposition) should be
  cached with `remember(list)` or moved to the ViewModel.
- Use the **allocation tracker** while scrolling to find per-frame allocations.

---

## Pitfalls

1. Activity context stored in singletons or statics.
2. Unregistered listeners and callbacks.
3. `GlobalScope` and unscoped coroutines referencing UI.
4. ViewModels holding Views, Context or NavController.
5. Decoding images at full resolution.
6. Unbounded caches.
7. `largeHeap="true"` as a "fix".
8. Testing only on flagship devices.
9. Allocations inside draw and scroll lambdas.

---

## Interview questions

1. How does garbage collection work on Android? What are GC roots?
2. What's a memory leak in a garbage-collected language?
3. Name five common Android leak patterns and their fixes.
4. How does LeakCanary detect leaks? How do you read a leak trace?
5. Shallow vs retained size?
6. How much memory does a 4000×3000 bitmap take? How do you reduce it?
7. What's `onTrimMemory`, and what should you do in it?
8. Why does a smaller memory footprint help your app survive in the background?
9. What's allocation churn, and how does it affect Compose?

---

## Exercises

1. **LeakCanary session.** Add LeakCanary to both apps (debug). Use each app for 30 minutes
   (rotate, open and close screens, background and foreground). Fix every leak found.
2. **Heap dump.** Capture a heap dump after opening and closing doctor details ten times. Check
   for retained instances, and find the five largest retained objects.
3. **Image sizing.** Measure memory on the doctors list before and after making sure images are
   decoded at avatar size (and requesting thumbnails from the backend, if possible).
4. **Low-end test.** Create a 2 GB RAM emulator with a slow CPU profile. Run both apps, and note
   jank, OOMs and background kills.
5. **Trim memory.** Implement `onTrimMemory` to clear Coil and in-memory caches, and verify it with
   `adb shell am send-trim-memory <pkg> RUNNING_CRITICAL` / `UI_HIDDEN`.

---

## Resources (with what you'll learn there)

### Official documentation
- **Overview of memory management**: https://developer.android.com/topic/performance/memory-overview
  - ART's GC, memory sharing between processes, allocation and reclaim, and app memory
    restrictions.
- **Manage your app's memory**: https://developer.android.com/topic/performance/memory
  - Monitoring available memory, `onTrimMemory`, efficient code practices, and avoiding leaks.
- **Inspect your app's memory usage with Memory Profiler**: https://developer.android.com/studio/profile/memory-profiler
  - Heap dumps, allocation tracking, leak detection in Studio, and reading references.
- **Processes and app lifecycle / LMK**: https://developer.android.com/guide/components/activities/process-lifecycle
  - Process priority and how the system decides what to kill.
- **Low memory killer daemon (lmkd)**: https://source.android.com/docs/core/perf/lmkd
  - How LMK works at the platform level (PSI-based kill decisions).
- **Managing bitmap memory**: https://developer.android.com/topic/performance/graphics/manage-memory
  - How bitmap memory has changed across Android versions, and reuse strategies.
- **LeakCanary**: https://square.github.io/leakcanary/
  - Getting started, how it works (fundamentals), reading leak traces, recipes, and Shark.
- **Android Go / low-RAM optimization**: https://developer.android.com/guide/topics/androidgo
  - Building for entry-level devices: memory targets and best practices.

### Articles and talks (search by exact title)
- **"LeakCanary: Detect all memory leaks!"** and **"Shark: the heap analyzer"**, Pierre-Yves
  Ricau (Medium / blog.p-y.wtf)
  - The design of LeakCanary 2, how Shark parses heap dumps efficiently, and leak trace
    semantics.
- **"Everything you need to know about Memory Leaks in Android"**, Ali Asadi (*ProAndroidDev*,
  Medium)
  - A catalog of leak patterns with code and fixes.
- **"Understanding Android GC"** / **"ART's Concurrent Copying collector"**, Android Developers
  talks (I/O 2017–2019, Chet Haase & Romain Guy, "Understanding Android memory usage")
  - How ART's GC evolved and why allocation churn still matters.
- **"Android Memory Leaks: a guide to finding and fixing them"**, *Android Developers* (Medium)
  - Using Studio's leak detection and heap analysis step by step.
- **"Telephoto: zoomable images for Compose"**, Saket Narayan (saket.me)
  - Subsampled, zoomable image viewing for large images in Compose.

---

## Checklist

- [ ] I understand ART GC, heap vs native memory, and LMK
- [ ] I ran LeakCanary sessions and fixed leaks
- [ ] I analyzed a heap dump for retained objects
- [ ] I optimized image memory on a list
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
