# Phase 18: Memory Management — Overview

**Weeks:** 55–58 (or study it right after Phase 7, Performance)  
**Goal:** Understand memory **from the hardware up to the server**: virtual memory and pages, how
the JVM/ART lays out objects and collects garbage, how Android decides which process to kill,
leaks, bitmaps and graphics memory, native memory and memory safety, memory in Compose and
coroutines, measuring memory in the lab and in production, memory on JVM servers and databases,
and memory in Swift / Kotlin/Native.

Phase 7 file 02 (Memory and Leaks) is the practical introduction. This phase is the **deep
dive**, the level expected from someone who owns performance for an app or a platform team.

## Files in order

1. [How Memory Works: Hardware and the OS](01-how-memory-works-hardware-and-os.md)
1. [JVM and Kotlin Object Memory](02-jvm-and-kotlin-object-memory.md)
1. [Garbage Collection in Depth (ART and HotSpot)](03-garbage-collection-in-depth.md)
1. [Android Process Memory, Memory Pressure and the Low-Memory Killer](04-android-process-memory-and-lmk.md)
1. [Memory Leaks: Deep Dive and Heap Dump Analysis](05-memory-leaks-deep-dive.md)
1. [Bitmaps, Images and Graphics Memory](06-bitmaps-images-and-graphics-memory.md)
1. [Native Memory and Memory Safety](07-native-memory-and-memory-safety.md)
1. [Memory in Compose, Coroutines and Flow](08-compose-coroutines-and-flow-memory.md)
1. [Measuring Memory: Profilers, Perfetto and Production Monitoring](09-measuring-memory-profilers-perfetto-production.md)
1. [Server-Side Memory: JVM in Containers, Caches and Databases](10-server-side-memory-jvm-containers-databases.md)
1. [Memory in Swift (ARC) and Kotlin/Native](11-memory-in-swift-and-kotlin-native.md)

## How this phase connects to the rest

- It builds on Phase 7 (performance), Phase 10 file 04 (operating systems, the JMM, lmkd) and
  Phase 1 file 10 (Kotlin under the hood).
- File 10 extends Phase 11 (backend) and Phase 12 (Docker, Kubernetes, observability).
- File 11 extends Phase 14 (KMP, Swift).

## Capstone (end of phase)

"MedicaProf Memory Report": a written report (like a real performance investigation) for Pro or
MedicaLab:
- a **memory budget** per screen (PSS / Java heap / native / graphics) measured with
  `dumpsys meminfo` and Macrobenchmark `MemoryUsageMetric`,
- **zero LeakCanary leaks** across the main flows, plus a leak regression test in CI
  (LeakCanary instrumentation test or `DetectLeaksAfterTestSuccess`),
- an **image audit** (decoded sizes vs display sizes, cache sizes, hardware bitmaps),
- a **Perfetto trace** of the appointment list scroll with Java and native heap profiles, with
  allocation hot spots fixed,
- **production monitoring:** `ApplicationExitInfo` low-memory exits and OOM crash rates reported
  to analytics / Crashlytics,
- **16 KB page size** compatibility verified for all native libraries,
- for the backend: the Ktor server tuned for its container (heap %, GC choice), with a load test
  showing no OOMKilled pods and a stable heap.

## Done when

- [ ] Every file's checklist is ticked in [PROGRESS.md](../PROGRESS.md)
- [ ] The memory report is written and shared with your team
- [ ] You can explain each file's main idea in 2 minutes without notes
