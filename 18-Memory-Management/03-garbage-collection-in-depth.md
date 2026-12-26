# Garbage Collection in Depth (ART and HotSpot)

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01 and 02, Phase 10 file 04 (GC overview)

## Why it matters

The garbage collector decides **when** memory is freed and how much **CPU and pause time** that
costs. On Android, allocation churn causes frequent GCs, which steal CPU from rendering and cause
jank. On servers, the wrong GC or heap size causes latency spikes or `OOMKilled` containers.

Seniors understand reachability and GC roots (to reason about leaks), the main algorithms and
their trade-offs, what ART does today, how to read GC logs, and how to choose and tune a GC on
the JVM.

---

## 1. Reachability and GC roots

An object is **alive** if it can be reached from a **GC root** through a chain of strong
references. Everything else is garbage, **including cycles**: two objects pointing to each other
but unreachable are collected.

**GC roots include:**
- local variables and parameters on **thread stacks** (every live thread),
- **static fields** (via loaded classes), and so **singletons and companion objects**,
- **JNI global references** (native code holding Java objects),
- objects used as **monitors** (synchronized locks),
- the system class loader and its classes,
- for Android: framework internals like the main thread `Looper`'s message queue (so `Message`
  objects in a `Handler` queue keep their targets alive).

**Leak = a reachable object you don't need anymore.** The GC is working correctly. Your
references are wrong (file 05).

---

## 2. Core algorithms

| Algorithm | How it works | + | − |
|---|---|---|---|
| **Reference counting** | each object counts references; free at 0 | immediate, simple | **can't free cycles**, counter updates are costly (Swift ARC uses it, file 11) |
| **Mark-sweep** | mark everything reachable, sweep the rest into free lists | doesn't move objects | **fragmentation**, allocation from free lists is slower |
| **Mark-compact** | mark, then slide live objects together | no fragmentation, bump allocation | compaction is expensive and needs object moves |
| **Copying (semi-space)** | copy live objects to an empty space, free the old space completely | fast when most objects are dead, no fragmentation | needs extra space, copies live data |
| **Generational** | separate young and old objects; collect young often (copying), old rarely | most objects die young (the **generational hypothesis**), so young GCs are cheap | needs **write barriers** to track old → young references |

**Supporting ideas:**
- **Tri-color marking** (white = not seen, gray = seen but children not scanned, black = done)
  makes **concurrent** marking possible while the app keeps running.
- **Barriers:**
  - **write barriers:** code run on reference writes, to record old → young references (card
    tables) or keep concurrent marking correct,
  - **read barriers:** code run on reference reads, for concurrent copying/moving collectors.
  - Barriers make normal code slightly slower, in exchange for shorter pauses.
- **Stop-the-world (STW) pause:** all application threads stop. The goal of modern collectors is
  to make pauses very short (sub-millisecond), by doing most work concurrently.
- **Bump-pointer allocation / TLABs:** each thread allocates from its own buffer by moving a
  pointer. It's extremely fast. This is why allocation is cheap and **collection** is the real cost.

---

## 3. GC on Android: from Dalvik to modern ART

**History (useful for interviews and old blog posts):**
- **Dalvik:** mark-sweep with long STW pauses (logs like `GC_FOR_ALLOC freed …, paused 40ms`).
  Allocation-heavy code caused visible jank.
- **ART (Android 5–7):** concurrent mark-sweep (CMS) with much shorter pauses, plus a compacting
  collector when the app is in the background.
- **Android 8:** the **Concurrent Copying (CC)** collector: region-based, concurrent compaction with
  **read barriers**. Pauses became tiny, there's no fragmentation, and memory use went down.
  Later releases added **generational** (young-generation) collection to CC.
- **Recent ART (updated via the ART Mainline module):** a **concurrent mark-compact (CMC)**
  collector that uses the Linux **userfaultfd** feature. It uses less memory than CC (no
  read-barrier overhead in compiled code) while keeping pauses short. Which collector runs depends
  on the Android version and the ART module version.

**ART heap spaces (simplified):**
- **Image space:** the boot image (framework classes and objects), preloaded and shared.
- **Zygote space:** objects created by zygote before the fork, shared.
- **Main allocation space (regions):** your app's objects.
- **Large object space:** big primitive arrays and strings (≥ roughly 12 KB), allocated
  separately.
- **Non-moving space:** objects that must not move (for example some class objects).

**Heap sizing:**
- The heap grows as needed, up to the **memory class** limit (`ActivityManager.getMemoryClass()`,
  for example 256 MB; `largeHeap` raises it, but don't use it as a fix, see file 04).
- ART aims for a target utilization (free space after GC). It grows the heap if you allocate fast,
  and trims it when you're in the background.
- **`OutOfMemoryError`** happens when an allocation can't be satisfied **after** a full GC, often
  for a **large** allocation (a big bitmap or array) even when the total heap isn't full.

### Reading ART GC logs (logcat)

```
I/art: Background concurrent copying GC freed 25432(1MB) AllocSpace objects, 3(120KB) LOS objects,
       49% free, 9MB/18MB, paused 43us,32us total 112.523ms
```

- **The reason:** `Background` (normal concurrent GC), `Alloc` (an allocation had to wait for GC:
  bad on the UI thread), `Explicit` (`System.gc()`), `NativeAlloc` (triggered by native allocation
  pressure, for example bitmaps), `HeapTrim`.
- **freed:** objects and bytes in the normal space and the Large Object Space (LOS).
- **49% free, 9MB/18MB:** live data / current heap size after the GC.
- **paused:** STW time (microseconds today). **total:** the whole GC duration (mostly concurrent,
  but it uses CPU).
- Many GCs per second while scrolling = **allocation churn** (file 08). Fix the allocations, not
  the GC.

### What GC costs your app today
- Pauses are tiny, but GC still:
  - uses **CPU** (on a background thread, competing with RenderThread and your work),
  - causes **cache pollution**,
  - can **block allocation** when the heap is full (`Alloc` GCs),
  - costs **battery**.
- **`System.gc()`** is a hint. Don't call it in production code. In tests and benchmarks it's
  fine (`Runtime.getRuntime().gc()` + a wait) to stabilize measurements.

---

## 4. GC on the server: HotSpot collectors

| Collector | Goal | When |
|---|---|---|
| **Serial** | small footprint | tiny containers (< ~1 CPU / small heaps), CLIs |
| **Parallel** | max **throughput** | batch jobs where pauses don't matter |
| **G1** (default) | balanced: pause-time **target** (`-XX:MaxGCPauseMillis=200`), region-based, concurrent marking, mixed collections | most services, including Ktor/Spring |
| **ZGC** (generational mode in modern JDKs) | **very low pauses** (sub-millisecond) even with huge heaps, concurrent everything, colored pointers + load barriers | latency-sensitive APIs, large heaps |
| **Shenandoah** | low pause, concurrent compaction (Brooks pointers / load barriers) | similar to ZGC (available in many OpenJDK builds) |

**Choose by goal:**
- **throughput** (batch) → Parallel,
- **latency** (API p99) → G1 with a tuned pause target, or ZGC,
- **footprint** (small container) → Serial or G1 with a small heap.

**GC logging (JDK 9+ unified logging):**

```bash
java -Xlog:gc*:file=/var/log/gc.log:time,uptime,level,tags:filecount=5,filesize=20m \
     -XX:+UseG1GC -XX:MaxRAMPercentage=75 -jar medica-server.jar
```

Analyze logs with GCeasy or GCViewer: pause distribution, allocation rate, promotion rate, and
whether the heap after a full GC keeps growing (a leak).

**Other memory areas on the JVM** (file 10): Metaspace (class metadata), code cache, thread
stacks, direct (off-heap) buffers. The heap is not the whole process.

---

## 5. Finalization, references and the GC

- Objects with `finalize()` need **two** GC cycles to be freed, and they wait in a queue for the
  single finalizer thread. On Android, a finalizer that takes too long crashes the app with a
  `TimeoutException` from the `FinalizerWatchdogDaemon`.
- Soft, weak and phantom references are processed in special GC phases. Thousands of them make GC
  slower.
- **Native memory pressure:** ART tracks native allocations registered with
  `NativeAllocationRegistry` (bitmaps, some framework objects) and triggers a GC when they grow,
  so that the Java objects holding native memory get collected (file 07).

---

## 6. Practical guidance

**Android:**
1. Reduce **allocation rate** in hot paths (scroll, animation, draw, per-frame logic).
2. Keep **live data** small (caches with limits, paging, no huge in-memory lists).
3. Avoid large allocations in one piece (huge bitmaps or arrays). Downsample and stream.
4. Watch the logs and profiles for `Alloc` GCs and frequent GCs during interaction.
5. Never call `System.gc()` in production, and never set `largeHeap` as a fix.

**Server:**
1. Size the heap for the container (`MaxRAMPercentage`), leaving room for non-heap memory.
2. Start with G1. Move to ZGC for strict latency goals or large heaps.
3. Turn on GC logs in production, and alert on GC time % and on heap-after-GC growth.
4. Tune only with data: one change at a time, under realistic load.

---

## Pitfalls

- Thinking leaks are "GC bugs".
- Believing reference counting handles cycles (it doesn't; tracing GCs do).
- Calling `System.gc()` to "fix" memory.
- Reading total GC time as pause time (most of it is concurrent).
- Ignoring `Alloc`-reason GCs on the main thread.
- Using `finalize()` for cleanup.
- On servers: setting `-Xmx` to the container limit (no room for non-heap memory, so `OOMKilled`).
- Switching collectors without measuring.

---

## Interview questions

1. What are GC roots? Give five examples on Android.
2. Mark-sweep vs mark-compact vs copying: what are the trade-offs?
3. What is the generational hypothesis, and why does it need write barriers?
4. How did GC change from Dalvik to ART's concurrent copying and mark-compact collectors?
5. How do you read an ART GC log line? What does an `Alloc` GC mean?
6. Why can `OutOfMemoryError` happen when the heap isn't full?
7. G1 vs ZGC vs Parallel: which would you choose for a booking API, and why?
8. Why are finalizers bad for GC?

---

## Exercises

1. **GC logs.** Scroll the appointment list in Pro with logcat filtered by `art` / `GC`. Count
   GCs per 10 seconds of scrolling, and note the reasons. Then reduce allocations (file 08) and
   compare.
2. **Draw it.** Draw tri-color marking on a small object graph with a cycle, and show why the cycle
   is collected.
3. **Large allocation OOM.** In a test app, allocate many 10 MB arrays and catch the
   `OutOfMemoryError`. Look at the heap dump, and explain the LOS role.
4. **Server GC comparison.** Load test your Ktor server (Phase 11) with G1 and then ZGC (same
   heap). Compare p99 latency, CPU and GC logs in GCeasy. Write the conclusion as an ADR.

---

## Resources (with what you'll learn there)

### Official documentation
- **ART garbage collection (AOSP)**: https://source.android.com/docs/core/runtime/gc-debug
  - ART collectors, GC log formats, GC reasons, and debugging GC issues.
- **ART improvements (AOSP): concurrent copying, generational CC**: https://source.android.com/docs/core/runtime/improvements
  - What changed in ART per Android version, including the CC collector.
- **Overview of memory management (Android): garbage collection**: https://developer.android.com/topic/performance/memory-overview#gc
  - The generational heap and why allocation churn matters.
- **Java HotSpot VM Garbage Collection Tuning Guide** (Oracle, for your JDK version): https://docs.oracle.com/en/java/javase/21/gctuning/
  - Ergonomics, G1, ZGC, Parallel, and how to tune for throughput, latency and footprint.
- **JEP 439: Generational ZGC** and **JEP 474: ZGC generational mode by default**: https://openjdk.org/jeps/439
  - Why generational ZGC is better, and its design.
- **Unified JVM logging (-Xlog)**: https://openjdk.org/jeps/158
  - Turning on and configuring GC logs.

### Books and articles (search by exact title)
- **"The Garbage Collection Handbook: The Art of Automatic Memory Management"** (Jones, Hosking, Moss)
  - The reference book: every algorithm, barriers, concurrent and real-time collectors.
- **"Understanding the Android Runtime GC"** / **"Android Garbage Collection: from Dalvik to ART"** (community articles on Medium/ProAndroidDev; search by title)
  - Readable summaries of Android GC history and log reading.
- **"Introducing the new ART garbage collector: userfaultfd-based concurrent mark-compact"** (AOSP / Android developers blog posts about ART Mainline updates)
  - Why ART moved toward CMC and the memory savings it brings.
- **"Garbage-First Garbage Collection"** (Detlefs et al., original G1 paper)
  - The design of G1's regions, remembered sets and pause prediction.
- **"Shipilëv: JVM Anatomy Quarks"** (shipilev.net/jvm/anatomy-quarks)
  - Short deep dives: TLABs, compressed references, GC barriers, and more.
- **GCeasy**: https://gceasy.io/ and **GCViewer** (github.com/chewiebug/GCViewer)
  - Tools to analyze GC logs visually.

---

## Checklist

- [ ] I can explain reachability, GC roots and why cycles are collected
- [ ] I know the main GC algorithms and barriers
- [ ] I can describe ART's collectors and read ART GC logs
- [ ] I can choose and configure a HotSpot collector for a service
- [ ] I fix allocation rates and live data size instead of fighting the GC

## My notes

_Write your 5-line summary here after finishing the file._
