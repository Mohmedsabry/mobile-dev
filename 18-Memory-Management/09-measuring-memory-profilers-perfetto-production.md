# Measuring Memory: Profilers, Perfetto and Production Monitoring

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 7 file 01 (profiling tools), files 01–08

## Why it matters

"The app uses too much memory" isn't actionable. "The appointment list uses 182 MB PSS on a 3 GB
device, 60 MB of it is decoded avatars at 4× the needed size, and it grew 12 MB per patient file
opened because of a leaked listener" is.

Seniors **measure first**:
- with the right tool for each question,
- on **release-like builds**,
- with **budgets** and **CI checks** so regressions are caught,
- and with **production signals** so real users' problems are visible.

---

## 1. Choose the tool for the question

| Question | Tool |
|---|---|
| How much memory does my app use right now, by category? | `adb shell dumpsys meminfo <pkg>` |
| Is memory growing over time / during an action? | Android Studio **Memory Profiler** timeline, or a Perfetto trace with memory counters |
| What objects are in the Java heap, and who keeps them? | **Heap dump** (Studio, LeakCanary, MAT; file 05) |
| What code allocates the most (churn)? | **Allocation tracking** (Studio "Record Java/Kotlin allocations"), Perfetto Java heap sampling |
| What native code allocates, and what's unreleased? | Studio "Track native allocations" / **Perfetto heapprofd** (file 07) |
| How much memory over a whole user flow, reproducibly? | **Macrobenchmark** `MemoryUsageMetric` |
| How much memory do real users' apps use? Do they get killed? | Production sampling + `ApplicationExitInfo` (file 04) + crash keys |
| Which processes use memory over hours? | `adb shell dumpsys procstats` |

**Always profile a release-like build:** `debuggable=false` + `<profileable android:shell="true"/>`.
Debug builds have no R8 and extra debug overhead (and LeakCanary), so their numbers are misleading.
Use a `benchmark` build type (Phase 7).

---

## 2. Reading `dumpsys meminfo`

```
** MEMINFO in pid 12345 [com.medicaprof.pro] **
                   Pss  Private  Private  SwapPss      Rss     Heap     Heap     Heap
                 Total    Dirty    Clean    Dirty    Total     Size    Alloc     Free
                ------   ------   ------   ------   ------   ------   ------   ------
  Native Heap    38210    38100        0      120    40112    52224    41870    10353
  Dalvik Heap    21544    21300        0       40    28800    32768    24576     8192
 Dalvik Other     6120     5980        0        0     7700
        Stack     1408     1408        0        0     1420
       Ashmem      132       68        0        0      900
    Other dev       52        0       48        0      400
     .so mmap     9800      600     6200        0    38000
    .jar mmap     1900        0      400        0    20000
    .apk mmap     2100        0     1300        0     9000
    .dex mmap      880       20      760        0     3000
    .oat mmap     1600        0      700        0    12000
    .art mmap     5200     4700       20        0    16000
   Other mmap      900       40      400        0     4000
   EGL mtrack    24600    24600        0        0    24600
    GL mtrack     8300     8300        0        0     8300
      Unknown     2200     2180        0        0     2500
        TOTAL   124946   107296     9828      160   217232    84992    66446    18545

 App Summary
                       Pss(KB)                        Rss(KB)
                        ------                         ------
           Java Heap:    26020                          44800
         Native Heap:    38100                          40112
                Code:    10900                          82000
               Stack:     1408                           1420
            Graphics:    32900                          32900
       Private Other:     7796
              System:     7822
             Unknown:                                    16000

           TOTAL PSS:   124946            TOTAL RSS:   217232      TOTAL SWAP PSS:      160

 Objects
               Views:      412         ViewRootImpl:        1
         AppContexts:        3           Activities:        1
              Assets:       12        AssetManagers:        0
       Local Binders:       42        Proxy Binders:       48
       Parcel memory:       10         Parcel count:       40
    Death Recipients:        2             WebViews:        0
```

**How to read it:**
- **TOTAL PSS** is the main number to track and budget. **Private Dirty** is what this app really
  costs (it can't be shared or dropped).
- **Java Heap** (Dalvik Heap + `.art mmap`): your Kotlin/Java objects.
- **Native Heap:** malloc. This includes **bitmap pixels** (Android 8+), SQLite, and native SDKs.
- **Graphics** (EGL/GL mtrack): window buffers, textures, GPU memory (file 06).
- **Code** (`.so`, `.dex`, `.oat`, `.jar`, `.apk` mmaps): mostly **clean**, so it's cheaper.
- **SwapPss Dirty:** memory compressed in zRAM.
- **Objects → Activities / AppContexts / ViewRootImpl:** a quick **leak check**. After you leave all
  screens but one, `Activities` should be 1. If it keeps growing as you navigate, you have a leak.
  `WebViews` and `Views` counts are also useful.

`dumpsys meminfo -d <pkg>` adds more detail. `dumpsys meminfo` (without a package) lists all
processes by PSS and oom category (file 04).

---

## 3. Android Studio Memory Profiler

- **Timeline:** Java, Native, Graphics, Stack, Code, Others, in near real time. Use it to see
  **growth** during an action, and the **GC events**.
- **Heap dump:** classes with allocations, native size, shallow and retained sizes, a "leaks"
  filter for destroyed activities and fragments, and references to GC roots (file 05).
- **Record Java/Kotlin allocations:** every allocation (or a sample) with its stack trace during a
  recording. Sort by count or size, and group by callstack to find churn.
- **Track native allocations** (API 29+): heapprofd-based (file 07).
- Tip: **force GC** before taking a heap dump, and repeat the action several times (open/close a
  screen 10×) so the signal is clear.

---

## 4. Perfetto: system-wide traces with memory

Perfetto records **what the whole system does** over time: CPU scheduling, frames, Binder, and
memory counters, plus heap profiles.

- **Memory counters:** `mem.rss`, `mem.rss.anon`, `mem.rss.file`, `mem.swap` per process, plus
  system memory and lmkd kills (`mem.lmk` events). You can see your app's memory **next to** frame
  jank and GC on the same timeline.
- **Java heap dumps in traces** (`android.java_hprof` data source) and **native heap profiles**
  (`android.heapprofd`).
- **Trace Processor SQL** lets you query traces: for example, the peak RSS of your process during
  a scroll.

```bash
# Record a 20 s trace with memory counters and Java heap graph via the Perfetto config UI
#   or the record_android_trace helper; then open it in https://ui.perfetto.dev
# Example SQL in the Perfetto UI query tab:
SELECT MAX(value) / 1024 / 1024 AS peak_rss_mb
FROM counter JOIN process_counter_track t ON counter.track_id = t.id
JOIN process USING (upid)
WHERE process.name = 'com.medicaprof.pro' AND t.name = 'mem.rss';
```

- **Studio's System Trace** also uses Perfetto for its traces.
- **Macrobenchmark** saves a Perfetto trace for each iteration. Open it to see why a number changed.

---

## 5. Macrobenchmark memory metrics (reproducible lab numbers)

```kotlin
@OptIn(ExperimentalMetricApi::class)
@RunWith(AndroidJUnit4::class)
class AppointmentListMemoryBenchmark {
    @get:Rule val rule = MacrobenchmarkRule()

    @Test
    fun scrollAppointments() = rule.measureRepeated(
        packageName = "com.medicaprof.pro",
        metrics = listOf(
            FrameTimingMetric(),
            MemoryUsageMetric(MemoryUsageMetric.Mode.Max),   // peak during the measured block
            MemoryUsageMetric(MemoryUsageMetric.Mode.Last),  // what's left at the end
        ),
        iterations = 5,
        startupMode = StartupMode.WARM,
        setupBlock = { startActivityAndWait(); device.findObject(By.res("calendar_tab")).click() },
    ) {
        val list = device.findObject(By.res("appointment_list"))
        list.setGestureMargin(device.displayWidth / 5)
        repeat(3) { list.fling(Direction.DOWN); device.waitForIdle() }
    }
}
```

- The memory metric reports sub-metrics such as **heap size**, **RSS anon**, **RSS file**, and
  **GPU** memory (the exact names depend on the library version).
- `Mode.Max` = peak during the block. `Mode.Last` = at the end (useful for "memory left after
  closing the screen").
- Run it on a **physical, low-to-mid-range device** (or a stable device farm), with the same OS
  version, for comparable numbers.

---

## 6. Memory budgets and CI

**Set budgets** per important flow, for example:

| Flow | Budget (PSS, mid-range 4 GB device) |
|---|---|
| Cold start → Home | ≤ 110 MB |
| Calendar list scroll (peak) | ≤ 150 MB |
| Open/close 10 patient files (memory left at the end) | ≤ +5 MB vs start |
| Background (after `TRIM_MEMORY_BACKGROUND`) | ≤ 60 MB |

**In CI:**
- Run the Macrobenchmarks nightly on a real device (Firebase Test Lab, a self-hosted device, or
  Gradle Managed Devices for smoke runs). Parse the JSON output, compare it with the budgets and the
  last good run, and **fail or alert** on regressions above a threshold (for example +10%).
- Run **LeakCanary instrumented tests** on the main flows (file 05).
- Track trends on a dashboard: noise is normal, so look at medians across runs.

---

## 7. Production monitoring

Lab numbers miss real-world variety: device RAM, data size (a doctor with 5,000 patients), session
length, and other apps.

**Signals to collect (sampled, no PHI):**
- **Java heap used** (`Runtime.totalMemory() - freeMemory()`), cheap, at screen changes.
- **Native heap** (`Debug.getNativeHeapAllocatedSize()`), cheap.
- **PSS:** `Debug.getPss()` or `Debug.MemoryInfo` is **expensive** (hundreds of ms). Sample rarely,
  off the main thread. (`ActivityManager.getProcessMemoryInfo` is rate-limited on newer Android
  versions.)
- **Device context:** `totalMem`, `memoryClass`, `isLowRamDevice`.
- **Low-memory exits** from `ApplicationExitInfo`, with importance and PSS at death (file 04).
- **OOM crashes** with custom keys: heap used/max, native heap, current screen, number of items
  loaded.
- **Session length vs memory:** memory that grows with session length points to leaks or unbounded
  caches.

```kotlin
class MemorySampler(private val analytics: Analytics, private val scope: CoroutineScope) {
    fun onScreen(screen: String) {
        if (Random.nextInt(100) >= 5) return     // 5% sampling
        scope.launch(Dispatchers.Default) {
            val rt = Runtime.getRuntime()
            analytics.log("memory_sample", mapOf(
                "screen" to screen,
                "java_used_mb" to (rt.totalMemory() - rt.freeMemory()) / 1_048_576,
                "java_max_mb" to rt.maxMemory() / 1_048_576,
                "native_mb" to Debug.getNativeHeapAllocatedSize() / 1_048_576,
            ))
        }
    }
}
```

- Use **Firebase Performance custom traces** with metrics, or your analytics backend, to slice the
  data by device class and app version (Phase 16 file 05).
- Compare **app versions**: a memory jump in version 2.4 for the Calendar screen is a regression
  to investigate in the lab.

---

## 8. An investigation playbook

1. **Define the symptom** with data: which screen, which devices, which metric (OOM, LMK kills,
   jank, PSS).
2. **Reproduce** on a similar device with a release-like build and realistic data.
3. **Measure the categories** with `dumpsys meminfo`: Java, native, or graphics?
4. **Drill down:**
   - Java → heap dump (retained size, dominators), allocation tracking for churn.
   - Native → heapprofd / Perfetto.
   - Graphics → layers, surfaces, image sizes.
5. **Fix one thing** at a time, and measure again with the same scenario.
6. **Protect it:** add a Macrobenchmark budget or a LeakCanary test, and a production metric.
7. **Write it up** (problem, evidence, fix, result). This is great material for your brag document
   (Phase 15 file 06).

---

## Pitfalls

- Profiling debug builds and trusting the numbers.
- Looking only at the Java heap.
- Taking heap dumps without forcing GC, or after a single repetition.
- Calling `Debug.getMemoryInfo()` often on the main thread in production.
- Budgets without CI enforcement, which drift upward.
- Comparing numbers from different devices or OS versions.
- Collecting PHI in memory telemetry or heap dumps.
- Changing several things at once, so you don't know what helped.

---

## Interview questions

1. Which tool do you use for churn, leaks, native leaks, and peak memory per flow?
2. Walk me through `dumpsys meminfo`: what are PSS, Private Dirty and the App Summary rows?
3. How can the Objects section help you detect leaks?
4. Why profile a profileable release build instead of a debug build?
5. How would you set and enforce memory budgets?
6. What memory signals do you collect in production, and what's expensive to collect?
7. Describe your process for investigating "the app gets killed a lot on low-end phones".

---

## Exercises

1. **Baseline.** Record `dumpsys meminfo` for 5 key screens of Pro on a release-like build. Put the
   App Summary rows in a table. This is your baseline.
2. **Perfetto.** Record a trace while scrolling the calendar, with memory counters and a Java heap
   sample. Find the peak RSS with SQL, and correlate it with janky frames.
3. **Macrobenchmark.** Add `MemoryUsageMetric` (Max and Last) to a scroll benchmark and an
   "open/close 10 patients" benchmark. Run them 3 times and note the variance.
4. **Budget in CI.** Write a script that reads the benchmark JSON and fails if peak memory grows
   more than 10% over the stored baseline. Run it in your CI (Phase 9 file 02).
5. **Production sampling.** Add the `MemorySampler` (5% sampling, no PHI) and an
   `ApplicationExitInfo` reporter. Build a dashboard by device RAM class.
6. **Write-up.** Do one full investigation with the playbook, and write a one-page report.

---

## Resources (with what you'll learn there)

### Official documentation
- **Inspect your app's memory usage with Memory Profiler**: https://developer.android.com/studio/profile/memory-profiler
  - Timeline categories, heap dumps, allocation recording, and native allocations.
- **Record Java/Kotlin allocations**: https://developer.android.com/studio/profile/record-java-kotlin-allocations
  - Finding allocation churn with call stacks.
- **dumpsys meminfo**: https://developer.android.com/tools/dumpsys#meminfo
  - What each field means.
- **Configure your app as profileable**: https://developer.android.com/guide/topics/manifest/profileable-element
  - Profiling release-like builds.
- **Perfetto documentation: memory**: https://perfetto.dev/docs/case-studies/memory
  - The official case study on investigating Android memory with Perfetto (counters, heapprofd,
    Java heap dumps).
- **Perfetto: Java heap dumps** and **Trace Processor**: https://perfetto.dev/docs/data-sources/java-heap-profiler and https://perfetto.dev/docs/analysis/trace-processor
  - Heap graphs inside traces, and querying traces with SQL.
- **Macrobenchmark metrics (including MemoryUsageMetric)**: https://developer.android.com/topic/performance/benchmarking/macrobenchmark-metrics
  - Available metrics, modes, and how to read results.
- **dumpsys procstats**: https://developer.android.com/tools/dumpsys#procstats
  - Long-term memory statistics per process.
- **Firebase Performance Monitoring: custom traces and metrics**: https://firebase.google.com/docs/perf-mon/custom-code-traces?platform=android
  - Sending custom memory metrics from production.

### Articles and talks (search by exact title)
- **"Android memory profiling: a field guide"** / **"Fixing memory issues in Android apps"** (Android Developers Medium and I/O talks, e.g. "Debugging Memory Issues")
  - End-to-end demos from symptom to fix.
- **"Perfetto: system profiling, app tracing and trace analysis"** (Google talks and the Perfetto blog)
  - How to use Perfetto beyond CPU traces.
- **"Measuring memory in production at scale"** (engineering blogs from large app teams, e.g. Uber, Meta, Airbnb; search by title)
  - How big teams sample memory, set budgets and catch regressions.
- **"Benchmarking in CI"** (Android Developers docs: https://developer.android.com/topic/performance/benchmarking/benchmarking-in-ci)
  - Running benchmarks reliably in CI and detecting regressions with step-fit analysis.

---

## Checklist

- [ ] I pick the right tool for each memory question
- [ ] I can read `dumpsys meminfo` completely, including the Objects section
- [ ] I can capture and query Perfetto traces with memory data
- [ ] I have Macrobenchmark memory budgets enforced in CI
- [ ] I collect sampled, PHI-free memory signals in production
- [ ] I follow a playbook and write up investigations

## My notes

_Write your 5-line summary here after finishing the file._
