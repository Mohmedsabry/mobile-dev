# Threading Model, Looper and the Main Thread

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** Phase 1 coroutines, files 01–05

## Why it matters

Jank (dropped frames) and ANRs ("App isn't responding") are the most visible quality problems, and
Google Play ranks apps by them (Android vitals). Both come from **blocking the main thread**. To fix
them you must know what the main thread actually does, how much time you have per frame, and how
coroutines map onto it.

---

## 1. The main thread (UI thread)

When your process starts, Android creates **one main thread** that runs:
- every lifecycle callback (`onCreate`, `onResume`…),
- input events (touches, keys),
- **measure, layout and draw** of the UI (Compose and Views),
- `BroadcastReceiver.onReceive`, `Service.onCreate`/`onStartCommand`,
- every coroutine on `Dispatchers.Main`.

The UI toolkit is **single-threaded and not thread-safe**. Touching Views from another thread
throws `CalledFromWrongThreadException`. Compose state is snapshot-based and thread-safe to
write, but composition itself happens on the main thread.

---

## 2. Looper, MessageQueue and Handler

The main thread is an infinite loop:

```java
// Simplified from android.os.Looper.loop()
for (;;) {
    Message msg = queue.next();      // blocks (epoll) until a message is due
    msg.target.dispatchMessage(msg); // runs a Runnable or handleMessage()
}
```

- **MessageQueue:** a time-ordered queue of messages and runnables.
- **Looper:** the loop that pulls and dispatches them. `Looper.getMainLooper()` is the main one.
- **Handler:** posts work into a Looper's queue: `post`, `postDelayed`, `sendMessage`.

```kotlin
val main = Handler(Looper.getMainLooper())
main.post { textView.text = "done" }           // run on main later
main.postDelayed({ hideBanner() }, 3_000)      // run after 3 s
```

Everything on the main thread is **one message at a time**. If a message takes 500 ms, nothing
else runs for 500 ms: no touches, no frames.

### Sync barriers and async messages

When a frame is scheduled, the framework inserts a **sync barrier** into the queue. Normal messages
wait, and only **asynchronous** messages (the frame callback) pass. That gives rendering priority
over your posted runnables. It's useful to know when you read traces and see your `post {}` delayed
behind frame work.

### `HandlerThread` and other loopers

A `HandlerThread` is a background thread with its own Looper, used by camera and sensor APIs
(`Handler` parameters). You rarely need it with coroutines, but APIs like `Camera2` and
`LocationManager` still take a Handler or Looper.

---

## 3. Frames, vsync and the 16 ms budget

The display refreshes at 60 Hz (16.67 ms per frame), 90 Hz (11.1 ms) or 120 Hz (8.3 ms).

```
vsync ──┬─────────────── 16.6 ms ────────────────┬─ vsync
        │ input → animation → measure → layout → │
        │ draw (record display list)             │
        │ ────▶ RenderThread: sync, GPU commands │
```

- **Choreographer** receives the vsync signal and runs frame callbacks in order: input, animation,
  traversal (measure/layout/draw).
- Since Android 5, drawing commands go to the **RenderThread**, which talks to the GPU. The main
  thread records *what* to draw, and RenderThread does the heavy GPU work.
- If the main thread's part exceeds the budget, the frame misses its vsync, which is **jank**. The
  previous frame is shown twice.

On a 120 Hz device you have about **8 ms** of main thread work per frame. Code that was "fine" at 60
Hz janks.

Compose phases map onto the same frame:
- composition (when state changed),
- layout (measure + place),
- drawing.

Phase 3 explains how to skip phases.

---

## 4. ANRs

An **ANR** dialog (or a silent ANR recorded in vitals) happens when the main thread is blocked for
too long:

| Situation | Timeout |
|---|---|
| Input event not handled (touch/key) | **5 seconds** |
| `BroadcastReceiver.onReceive` (foreground) | 10 seconds (background: 60 s) |
| `Service` lifecycle methods (foreground) | ~20 seconds (background: ~200 s) |
| `startForeground()` not called after `startForegroundService()` | ~10 seconds |
| `JobService` callbacks (Android 14+) | a few seconds |

Google Play's **bad behavior threshold** for user-perceived ANR rate is **0.47%** of daily users
overall (8% per device model). Above it, your app's visibility in Play can drop.

### Common causes
1. Disk I/O on main: SharedPreferences `commit()`, reading files, Room on main (Room throws unless
   allowed), **SharedPreferences first load** (the whole XML is parsed synchronously).
2. Network on main (`NetworkOnMainThreadException` since API 11, but sometimes hidden behind
   libraries).
3. Lock contention: main waits for a lock held by a background thread doing slow work.
4. Deadlocks.
5. Heavy computation: JSON parsing, image decoding, sorting big lists, regex on large text.
6. Binder calls to slow system services (`PackageManager` queries, `ContentResolver` on main).
7. `runBlocking` on main (blocks until the coroutine finishes).

### Reading an ANR trace

ANR traces show **every thread's stack** at the moment of the ANR:
- Play Console → Android vitals → ANRs, with clustered stack traces,
- `adb bugreport`,
- `/data/anr/traces.txt` on debuggable devices.

Look at the `"main"` thread:
- `state=BLOCKED` / `waiting to lock <0x…> held by thread 23`: find thread 23 and see what it's
  doing (lock contention).
- `state=RUNNABLE` in your code: heavy computation on main.
- `NativePollOnce` at the top: main was idle at the moment of capture. The real culprit may be
  elsewhere, or the problem was transient (a common "ghost" ANR).

---

## 5. StrictMode: catch problems in development

```kotlin
class App : Application() {
    override fun onCreate() {
        super.onCreate()
        if (BuildConfig.DEBUG) {
            StrictMode.setThreadPolicy(
                StrictMode.ThreadPolicy.Builder()
                    .detectDiskReads().detectDiskWrites().detectNetwork()
                    .detectCustomSlowCalls()
                    .penaltyLog()
                    .penaltyFlashScreen()     // red border flash when violated
                    .build()
            )
            StrictMode.setVmPolicy(
                StrictMode.VmPolicy.Builder()
                    .detectLeakedClosableObjects()
                    .detectActivityLeaks()
                    .detectLeakedRegistrationObjects()
                    .detectUnsafeIntentLaunch()   // Android 12+
                    .penaltyLog()
                    .build()
            )
        }
    }
}
```

You'll find violations in libraries too. Some are acceptable at startup (reading a small prefs
file), but each one is worth understanding.

---

## 6. Coroutines on top of the Looper

- `Dispatchers.Main` is implemented with a `Handler` on the main Looper. **Dispatching = posting a
  message.**
- `Dispatchers.Main.immediate` runs **immediately** if you're already on the main thread, with no
  post. `viewModelScope` uses it, so `viewModelScope.launch { state.value = x }` from the main
  thread updates synchronously.
- `withContext(Dispatchers.Default) { … }` sends the block to the Default pool. When it finishes,
  the continuation is **posted back** to main.
- A long chain of `launch(Dispatchers.Main)` calls can starve frames, because each one is a message
  in the same queue. Batch UI updates in a single state update.

### Thread pools
- `Dispatchers.Default`: one thread per CPU core (at least 2). For CPU work.
- `Dispatchers.IO`: up to 64 threads (more on big machines), sharing threads with Default. For
  blocking I/O.
- **RxJava/Executors** (`Executors.newFixedThreadPool`): legacy, but you'll meet them in libraries.
  `asCoroutineDispatcher()` converts them.

### Thread priority

Background threads with normal priority compete with the main and render threads.
`Process.setThreadPriority(THREAD_PRIORITY_BACKGROUND)` lowers a thread's priority. Coroutine
dispatchers don't do this automatically. For heavy background work during scrolling, consider a
dedicated low-priority dispatcher.

---

## 7. Memory visibility and thread safety on Android

- Shared mutable state between threads needs synchronization: `@Volatile`, `Atomic*`,
  `synchronized`, `Mutex` (coroutines), or confinement (one thread or coroutine owns the state).
- `StateFlow.update {}` is atomic. `MutableStateFlow.value = value.copy()` isn't (Phase 1, file 09).
- Compose snapshot state can be written from any thread. Reads in composition happen on main.
  Phase 3 covers snapshot isolation.
- **Thread confinement** is the simplest strategy: keep all mutable UI state on main, and use
  immutable data elsewhere.

Phase 10 covers the Java Memory Model properly (happens-before, visibility, reordering).

---

## Pitfalls

1. `SharedPreferences.commit()` on main (use `apply()`, or better, DataStore).
2. Parsing big JSON or decoding images on main.
3. `runBlocking` on main.
4. Lock contention: main waiting on a lock held by I/O work.
5. Assuming "async library" = never blocks main (check with StrictMode and traces).
6. Many tiny `launch(Dispatchers.Main)` calls instead of one batched update.
7. Background work at normal priority competing with rendering during scroll.

---

## Interview questions

1. What runs on the main thread? Why is the UI toolkit single-threaded?
2. Explain Looper, MessageQueue and Handler. How does `Handler.post` work?
3. What's Choreographer? What's the frame budget at 120 Hz?
4. What does RenderThread do?
5. What causes ANRs? List the timeouts.
6. How do you read an ANR trace? What does `NativePollOnce` on main mean?
7. What does StrictMode detect? How do you use it?
8. How does `Dispatchers.Main` relate to the Looper? `Main` vs `Main.immediate`?
9. What's Play's ANR bad behavior threshold?

---

## Exercises

1. **StrictMode.** Enable the policies above in debug builds of MedicaProf Pro. Use the app for 15
   minutes and list every violation, with your decision (fix or accept and why).
2. **Create and read an ANR.** In a scratch app, a button does `Thread.sleep(10_000)` on main. Tap
   it, then tap the screen to trigger the ANR. Get the trace with `adb bugreport` and find the main
   thread's stack.
3. **Lock contention ANR.** Make a background thread hold a `synchronized` lock while sleeping, and
   make main wait for it. Read the trace (`waiting to lock … held by`).
4. **Frame timing.** Enable **Developer options → Profile HWUI rendering → On screen as bars**.
   Scroll the patient app's doctor list. Screenshot the bars and identify frames above the green
   line.
5. **Vitals.** Open the Play Console Android vitals for your apps (if you have access). Record the
   ANR and crash rates and the top 3 clusters.

---

## Resources (with what you'll learn there)

### Official documentation
- **ANRs**: https://developer.android.com/topic/performance/vitals/anr
  - Every ANR type and timeout.
  - Common patterns: I/O, lock contention, deadlocks, slow broadcast receivers.
  - How to diagnose them with traces and StrictMode.
  - Examples of real stack traces.
- **Android vitals**: https://developer.android.com/topic/performance/vitals
  - The core vitals (user-perceived crash rate, user-perceived ANR rate).
  - The bad behavior thresholds and how they affect Play visibility.
- **Slow rendering / jank**: https://developer.android.com/topic/performance/vitals/render
  - Frame budget, causes of slow frames, how to detect jank with tools and JankStats.
- **StrictMode reference**: https://developer.android.com/reference/android/os/StrictMode
  - All detectors and penalties, including newer ones like unsafe intent launch.
- **Processes and threads overview**: https://developer.android.com/guide/components/processes-and-threads
  - The single-threaded UI model and worker threads.
  - Thread-safe methods for Binder/IPC.
- **Looper source**: https://cs.android.com/android/platform/superproject/+/main:frameworks/base/core/java/android/os/Looper.java
  - Read `loop()` and `loopOnce()`. It's short, and it demystifies the main thread.
- **Choreographer reference**: https://developer.android.com/reference/android/view/Choreographer
  - Frame callbacks and how animation and drawing are scheduled per vsync.

### Articles and talks (search by exact title)
- **"Android Rendering: Under the Hood"**-style talks (Google I/O 2018 "Drawn out: how Android
  renders", Chet Haase & Romain Guy)
  - The full pipeline from `invalidate()` to the GPU, RenderThread, display lists and why overdraw
    matters.
- **"Understanding Android's Looper, Handler and MessageQueue"**, *ProAndroidDev* (Medium)
  - Step-by-step diagrams of message posting and how `HandlerThread` works.
- **"How to debug ANRs" / "ANRs: Practical guide"**, Android Developers blog and
  Perfetto-based posts
  - Reading real ANR traces, `NativePollOnce`, and using Perfetto to see what main was doing before
    the ANR.
- **"Exploring the Android main thread"**, Pierre-Yves Ricau (Square engineering blog)
  - Deep, practical exploration of the main thread, idle handlers, and leaks through the
    MessageQueue (by the author of LeakCanary).

---

## Checklist

- [ ] I enabled StrictMode and triaged every violation
- [ ] I created and read two ANR traces (blocking and lock contention)
- [ ] I can explain Looper/Handler/Choreographer with a drawing
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
