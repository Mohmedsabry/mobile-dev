# Profiling Tools

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** Phase 2 (platform), Phase 3 file 03 (Compose performance)

## Why it matters

"The app feels slow" isn't actionable. Performance work starts with **measurement**:
- which frames are dropped,
- which function takes 300ms on the main thread,
- what runs during cold start,
- what Google Play reports as bad behavior (which affects your **store ranking and visibility**).

The first rule of performance: **measure, don't guess**. Most guesses are wrong.

---

## 1. The toolbox at a glance

| Question | Tool |
|---|---|
| What's slow in this interaction, frame by frame? | **Perfetto** system trace (via Studio's CPU profiler "System Trace" or `perfetto` CLI / record on device) |
| Which methods use CPU? | Studio CPU profiler: **sampling** (low overhead) or **tracing** (exact but heavy) |
| Is memory growing? What retains it? | Studio Memory profiler, **heap dump**, allocation tracking, LeakCanary (file 02) |
| How long is startup, how smooth is scrolling, measured reliably? | **Macrobenchmark** |
| How fast is this function in isolation? | **Microbenchmark** |
| How often does this composable recompose? | **Layout Inspector** recomposition counts, composition tracing |
| What do real users experience? | **Android vitals** (Play Console), Firebase Performance, JankStats, custom metrics |
| Network usage and timing | Network Inspector (Phase 5) |
| Power use | Power Profiler (supported devices), Battery Historian |

---

## 2. Android Studio Profiler

Profile a **release-like build**: debuggable builds are much slower (no ART optimizations, extra
checks, Compose debug overhead). Use a `benchmark` or `profileable` build type:

```kotlin
android {
    buildTypes {
        create("benchmark") {
            initWith(getByName("release"))
            signingConfig = signingConfigs.getByName("debug")
            matchingFallbacks += listOf("release")
            isDebuggable = false
        }
    }
}
```

```xml
<!-- AndroidManifest (benchmark/release): allows profiling without debuggable -->
<application>
    <profileable android:shell="true" />
</application>
```

Since Android Studio Hedgehog/Iguana, you can choose **"Profile with low overhead"** (profileable)
vs **"Profile with complete data"** (debuggable) when you launch.

### CPU profiling modes

| Mode | How | Overhead | Use |
|---|---|---|---|
| **System trace** (Perfetto) | kernel + framework + app trace events | low | **start here**: frames, threads, scheduling, I/O, locks |
| **Callstack sample** (Java/Kotlin sampling) | samples stacks every N µs | low/medium | "where is CPU time going" broadly |
| **Java/Kotlin method trace** | instruments every method entry/exit | **very high** (distorts timings) | exact call counts, small scenarios |
| **C/C++ sampling** (simpleperf) | native samples | low | NDK code |

Flame charts show aggregated stacks by time. Top-down and bottom-up trees find expensive
callees and callers.

### Memory profiler
- A live heap graph by category (Java, native, graphics, code, stack).
- **Heap dump:** every object, its shallow and **retained size**, and its references to GC roots.
  Use it to find what holds memory.
- **Record allocations:** what allocates during an interaction. Use it to find churn (lots of
  short-lived objects causing GC pauses).

---

## 3. System tracing with Perfetto

Perfetto records what **every thread and CPU** did over time: the main thread, RenderThread,
binder calls, GC, I/O, lock contention, and frame deadlines.

### Recording
- **Android Studio:** CPU Profiler → System Trace → Record.
- **On device:** Settings → Developer options → **System Tracing** (Quick Settings tile). Share the
  trace file.
- **CLI:** `adb shell perfetto -o /data/misc/perfetto-traces/trace.pftrace -t 10s sched freq gfx view am wm dalvik binder_driver`
- Open traces at **https://ui.perfetto.dev** (it runs in the browser, and the data stays local).

### Reading a trace
- **Main thread (`<your package>`)**: `Choreographer#doFrame` slices. Each frame's work
  (input, animation, measure/layout, draw). Compose shows `Recomposer:recompose`,
  `compose:lazylist:prefetch`, and composable names with composition tracing enabled.
- **RenderThread:** `DrawFrame` / `syncAndDrawFrame` (GPU commands).
- **Frame timeline track (Android 12+):** expected vs actual frame times. Janky frames are
  highlighted in red/yellow, with a **jank type** (App Deadline Missed, Buffer Stuffing, etc.).
- **Thread state colors:** Running (green), Runnable (blue: waiting for CPU), Sleeping, and
  **Uninterruptible sleep / blocked on I/O** (orange). Main-thread I/O shows up here!
- **Binder transactions:** slow IPC calls to system services.
- **GC events** (`HeapTaskDaemon`): many GCs mean allocation churn.

### Custom trace sections

```kotlin
import androidx.tracing.trace

suspend fun loadDashboard() = trace("Dashboard.load") {      // shows as a slice in Perfetto
    val appointments = trace("Dashboard.appointments") { repo.upcoming() }
    trace("Dashboard.map") { appointments.map(::toUi) }
}

// For async spans across threads/coroutines:
Trace.beginAsyncSection("sync", cookie); …; Trace.endAsyncSection("sync", cookie)
```

### Compose composition tracing

```kotlin
// build.gradle.kts
implementation("androidx.compose.runtime:runtime-tracing:<version>")
```

Composable function names then appear as slices in system traces, so you see exactly which
composables (re)compose in a janky frame.

---

## 4. Benchmark libraries

### Macrobenchmark: whole-app, real-user-like measurements

A separate `:benchmark` module (`com.android.test` plugin) drives your app through UI Automator
and measures it:

```kotlin
@RunWith(AndroidJUnit4::class)
class StartupBenchmark {
    @get:Rule val rule = MacrobenchmarkRule()

    @Test fun coldStartup() = rule.measureRepeated(
        packageName = "com.medicaprof.pro",
        metrics = listOf(StartupTimingMetric()),                 // timeToInitialDisplay, timeToFullDisplay
        iterations = 10,
        startupMode = StartupMode.COLD,
        compilationMode = CompilationMode.Partial(BaselineProfileMode.Require),   // with baseline profile
    ) {
        pressHome()
        startActivityAndWait()
    }

    @Test fun scrollDoctors() = rule.measureRepeated(
        packageName = "com.medicaprof.pro",
        metrics = listOf(FrameTimingMetric()),                   // frameDurationCpuMs, frameOverrunMs (P50/P90/P99)
        iterations = 5,
        setupBlock = { startActivityAndWait(); device.findObject(By.text("Doctors")).click() },
    ) {
        val list = device.findObject(By.res("doctor_list"))      // testTag + testTagsAsResourceId = true
        list.setGestureMargin(device.displayWidth / 5)
        repeat(3) { list.fling(Direction.DOWN) }
        device.waitForIdle()
    }
}
```

- Make Compose test tags visible to UI Automator with
  `Modifier.semantics { testTagsAsResourceId = true }` on the root.
- Other metrics:
  - `TraceSectionMetric("Dashboard.load")` measures your custom sections,
  - `MemoryUsageMetric`, `PowerMetric`.
- **Compilation modes:** `None` (worst case: interpreted/JIT), `Partial(baseline profile)` (what
  Play users get after install), `Full` (fully AOT). Compare them to see your baseline profile's
  effect (file 03).
- **Run on a physical device** (emulators give unreliable numbers), with the device locked to
  stable clocks if possible. Use percentiles (P50/P90/P99), not single runs.
- Results go to JSON plus Perfetto traces for each iteration. Click them in Studio to investigate.

### Microbenchmark: a function in a loop

```kotlin
@RunWith(AndroidJUnit4::class)
class MapperBenchmark {
    @get:Rule val benchmarkRule = BenchmarkRule()
    private val dtos = List(1_000) { anAppointmentDto(id = "a$it") }

    @Test fun mapAppointments() = benchmarkRule.measureRepeated { dtos.map { it.toDomain() } }
}
```

- It handles warmup, clock stability and statistical runs.
- Use it for hot code paths: parsing, mapping, sorting, regex, crypto, custom layout math.
- Don't micro-optimize without evidence that the code matters at the macro level.

---

## 5. Layout Inspector and recomposition counts

Android Studio's **Layout Inspector** on a running debug app:
- The live component tree for Compose and Views, with parameters and semantics.
- **Recomposition counts and skip counts** per composable (enable "Show Recomposition Counts").
  A composable that recomposes on every scroll frame or keystroke while it shouldn't shows high
  counts. Combine this with stability analysis (Phase 3, file 03, compiler reports).
- 3D view for overdraw and nesting.

Other debugging aids:
- **Developer options → Profile HWUI rendering** (on-screen bars) for quick jank spotting.
- **Debug GPU overdraw** for overdraw colors (less important on modern devices, but useful for
  spotting stacked opaque backgrounds).
- `adb shell dumpsys gfxinfo <pkg>` for frame statistics (janky frames, percentiles).
  `dumpsys gfxinfo <pkg> framestats` for raw per-frame data.

---

## 6. Android vitals in Play Console

Google measures real users (who opted in to usage and diagnostics) and shows:

| Core vital | "Bad behavior" threshold (overall) | Per-device threshold |
|---|---|---|
| **User-perceived crash rate** | 1.09% of daily active users | 8% |
| **User-perceived ANR rate** | 0.47% of daily active users | 8% |

These are the main published thresholds (check the current docs, as Google updates them). Going
over them can **reduce your app's visibility on Google Play** and show warnings on your store
listing.

Other vitals:
- excessive wake locks, excessive background Wi-Fi scans,
- slow cold/warm/hot start (thresholds around 5s/2s/1.5s),
- slow rendering (more than 50% of frames slower than 16ms) and frozen frames (> 700ms),
- permission denials, battery usage.

How to use them:
- **Filter** by app version, device, Android version and country.
- **ANR clusters** show the main-thread stack at the time of the ANR. Look for disk I/O, locks,
  binder calls, `SharedPreferences.apply` (Phase 5, file 04), and heavy `onCreate`.
- **Crash clusters** are deobfuscated if you upload mapping files (Phase 9).
- **Developer reporting API** to pull vitals into your own dashboards.
- Compare with **peer benchmarks** (apps in your category).

### ANR basics
An ANR fires when:
- the main thread doesn't respond to input within **5 seconds**,
- a `BroadcastReceiver` doesn't finish in time (10s foreground / 60s background),
- a foreground service doesn't call `startForeground` within 5–10s.

Common causes:
- main-thread disk or network I/O,
- `runBlocking` on main,
- lock contention with background threads,
- long binder calls,
- a slow `Application.onCreate`.

**StrictMode** in debug builds catches main-thread I/O early:

```kotlin
if (BuildConfig.DEBUG) {
    StrictMode.setThreadPolicy(StrictMode.ThreadPolicy.Builder().detectDiskReads().detectDiskWrites().detectNetwork().penaltyLog().build())
    StrictMode.setVmPolicy(StrictMode.VmPolicy.Builder().detectLeakedClosableObjects().detectActivityLeaks().penaltyLog().build())
}
```

---

## 7. Production monitoring

Lab measurements (benchmarks) and field measurements (real users) complement each other:
- **Firebase Performance Monitoring:** automatic startup and HTTP traces, plus custom traces.
- **JankStats** (file 03): per-frame jank reporting with UI state annotations.
- **ApplicationExitInfo** (Android 11+):
  `ActivityManager.getHistoricalProcessExitReasons()` tells you why your process died (ANR,
  crash, low memory kill, user force-stop) on the next start. Upload it to analytics.
- **Custom metrics:** time-to-interactive per screen, sync duration. Sample them, and keep PII out.

---

## Pitfalls

1. Profiling debug builds and "optimizing" debug-only slowness.
2. Method tracing for timing (its overhead distorts everything).
3. Benchmarking on emulators or with single runs.
4. Optimizing without a trace showing the problem.
5. Ignoring Play vitals until visibility drops.
6. Not uploading mapping files (unreadable stacks).
7. Micro-optimizing code that isn't on a hot path.

---

## Interview questions

1. How would you investigate "scrolling is janky on the doctors list"?
2. Sampling vs tracing profilers?
3. What can you see in a Perfetto trace? How do you spot main-thread I/O?
4. Macrobenchmark vs Microbenchmark?
5. Why profile release-like builds?
6. What are Android vitals' bad-behavior thresholds, and what happens if you exceed them?
7. What causes ANRs, and how do you find them?
8. How do you see recomposition counts?

---

## Exercises

1. **Cold start trace.** Record a Perfetto trace of MedicaProf's cold start (benchmark build).
   Annotate it: process start, `Application.onCreate`, first Activity, first frame, data loaded.
   List the three biggest costs.
2. **Scroll macrobenchmark.** Write a Macrobenchmark for scrolling the doctors list. Report the
   P50/P90/P99 frame overrun.
3. **Vitals review.** Read both apps' Play Console vitals. List the top three crash or ANR
   clusters with a hypothesis for each.
4. **Custom sections.** Add `trace {}` sections around data loading in one screen and measure them
   with `TraceSectionMetric`.
5. **StrictMode.** Enable StrictMode in debug for both apps and fix every main-thread I/O
   violation.

---

## Resources (with what you'll learn there)

### Official documentation
- **Inspect app performance (overview)**: https://developer.android.com/topic/performance/overview
  - The full performance toolbox and when to use each tool.
- **Profile your app (Android Studio Profiler)**: https://developer.android.com/studio/profile
  - CPU, memory, network, energy. Profileable vs debuggable, low-overhead mode.
- **Record traces / CPU profiler**: https://developer.android.com/studio/profile/record-traces
  - Trace types, flame charts, top-down and bottom-up views.
- **Perfetto documentation**: https://perfetto.dev/docs/
  - Recording configs, the UI, trace processor (SQL queries over traces), and Android data sources.
- **Overview of system tracing**: https://developer.android.com/topic/performance/tracing
  - Capturing traces on device, custom events (`androidx.tracing`), and reading frames.
- **Macrobenchmark**: https://developer.android.com/topic/performance/benchmarking/macrobenchmark-overview
  - Setup, metrics (startup, frames, trace sections, power), compilation modes, and CI.
- **Microbenchmark**: https://developer.android.com/topic/performance/benchmarking/microbenchmark-overview
  - Setup, accuracy (clock locking), profiling microbenchmarks.
- **Android vitals**: https://developer.android.com/topic/performance/vitals
  - Core vitals, bad-behavior thresholds, ANRs, crashes, startup, rendering, and how they affect
    Play visibility.
- **ANRs**: https://developer.android.com/topic/performance/vitals/anr
  - ANR triggers, diagnosing with traces, and common patterns.
- **Compose performance tooling / composition tracing**: https://developer.android.com/develop/ui/compose/tooling/tracing
  - Enabling composable names in system traces.
- **Layout Inspector**: https://developer.android.com/studio/debug/layout-inspector
  - Recomposition counts, attributes, and the 3D view.
- **StrictMode**: https://developer.android.com/reference/android/os/StrictMode
  - Thread and VM policies, and penalties.

### Articles and talks (search by exact title)
- **"Performance debugging with Perfetto"** / **"Using Perfetto to debug jank"**, Android
  Developers talks (Android Dev Summit / I/O)
  - Live walkthroughs of real jank traces: frame timeline, thread states, binder.
- **"Jetpack Compose performance"** and **"Making apps blazing fast with Baseline Profiles"**,
  Google I/O talks (Ben Trengrove, Rahul Ravikumar)
  - Measuring Compose apps with Macrobenchmark, and finding recomposition issues.
- **"Android Vitals: a series"**, Py (Pierre-Yves Ricau) (blog.p-y.wtf)
  - Deep dives into how vitals are measured (startup, ANRs, process lifecycle) by an ex-Square
    engineer. Exceptional depth.
- **"Fixing an ANR"** / **"How to find the cause of ANRs"**, *ProAndroidDev* (Medium)
  - Reading ANR traces from Play Console with real examples.
- **"Perfetto SQL: querying traces"**, Perfetto docs (trace processor)
  - Writing SQL over traces to compute metrics like main-thread time per slice automatically.

---

## Checklist

- [ ] I can record and read a Perfetto trace
- [ ] I wrote startup and scroll Macrobenchmarks
- [ ] I reviewed Play vitals and know the thresholds
- [ ] StrictMode is enabled in debug and clean
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
