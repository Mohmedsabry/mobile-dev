# How Memory Works: Hardware and the OS

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** Phase 10 file 04 (operating systems), Phase 7 file 02 (memory and leaks)

## Why it matters

Every memory number you'll see in a profiler (Java heap, native heap, PSS, RSS, "Graphics",
"Private dirty") comes from how the **hardware** and the **Linux kernel** manage memory. If you
don't know what a page or PSS is, you can't read `dumpsys meminfo`, you can't explain why your app
was killed with "only" 150 MB of heap, and you can't reason about the Android 15 move to **16 KB
pages**.

This file builds the foundation for the whole phase.

---

## 1. The memory hierarchy

| Level | Typical size | Latency (approx.) |
|---|---|---|
| CPU registers | bytes | < 1 ns |
| L1 cache | 32–128 KB per core | ~1 ns |
| L2 cache | 256 KB–2 MB per core | ~3–10 ns |
| L3 / system-level cache | 4–16 MB shared | ~10–40 ns |
| DRAM (LPDDR on phones) | 4–16 GB | ~80–120 ns |
| Flash storage (UFS) | 64 GB–1 TB | ~50–100 µs |

**Consequences for code:**
- **Locality matters.** Data that is close together in memory is fetched together in a **cache
  line** (usually 64 bytes). An `IntArray` is scanned much faster than a `List<Int>` of boxed
  `Integer` objects spread around the heap (file 02).
- **Cache misses** cost about 100× more than cache hits. That's why "fewer allocations" and
  "compact data" make code faster, not only smaller.
- **False sharing:** two threads writing to different variables in the **same cache line** slow
  each other down (relevant for concurrent counters on servers).

---

## 2. Virtual memory and pages

Each process sees its **own virtual address space**. The CPU's **MMU** translates virtual
addresses to physical addresses with **page tables**, in units of **pages**.

- **Page size:** traditionally **4 KB** on Android/ARM. Android 15 added support for devices with
  **16 KB pages** (see section 6).
- The **TLB** (translation lookaside buffer) caches recent translations. Bigger pages mean fewer
  TLB misses, which is faster.
- **Page fault:** the process touches a virtual page that isn't in RAM yet.
  - A **minor fault:** the page is in memory (for example in the page cache) but not mapped yet. Cheap.
  - A **major fault:** the page must be read from storage. Slow. Many major faults at app start
    make startup slow (this is what Baseline Profiles and startup profiles help with, Phase 7).
- **Demand paging:** memory is only given when it's **touched**, not when it's reserved.
  Allocating a 100 MB array that you never write uses almost no physical memory.

### Kinds of pages

| Page type | Example | Can the kernel reclaim it? |
|---|---|---|
| **Clean file-backed** | app code (`.oat`, `.so`, `.dex` mapped from disk), resources | yes: drop it and re-read from disk later |
| **Dirty file-backed** | a written memory-mapped file | written back to disk, then dropped |
| **Anonymous (dirty)** | Java heap, native `malloc`, stacks | **no disk swap on Android**, but can be **compressed into zRAM** |

**Android has no swap to disk** (flash wears out and is slow). Instead it uses **zRAM**: a
compressed RAM area. Dirty anonymous pages can be compressed (roughly 2–3×), which saves memory,
but compression costs CPU, and compressed memory still counts.

**Key takeaway:** **dirty private memory is the expensive kind.** Clean pages can be dropped and
reloaded. Most of an app's memory cost is its dirty memory (heaps, bitmaps, caches).

---

## 3. Measuring process memory: VSS, RSS, PSS, USS

| Metric | Meaning | Use |
|---|---|---|
| **VSS / VSZ** (virtual size) | all reserved virtual memory | mostly useless (it includes unused reservations) |
| **RSS** (resident set size) | pages in RAM, **counting shared pages fully** | overestimates (shared libraries counted in every process) |
| **PSS** (proportional set size) | private pages + **shared pages divided by the number of sharers** | **Android's main metric**: the PSS of all processes adds up to the real usage |
| **USS** (unique set size) | only private pages | what is freed if the process dies |

- **Zygote sharing:** all Android app processes are forked from **zygote**, which already loaded
  the framework classes, resources and libraries. Those pages are **shared** (copy-on-write), so
  each app pays only a fraction in PSS (Phase 10 file 04).
- **Copy-on-write (COW):** after `fork`, parent and child share pages until one writes. Then the
  page is copied, and it becomes private dirty memory.
- `dumpsys meminfo <package>` reports PSS, **Private Dirty**, **Private Clean**, and **Swap PSS
  Dirty** (zRAM) per category (Java Heap, Native Heap, Code, Stack, Graphics, …). File 09 reads it
  line by line.

---

## 4. A process's address space

```
high addresses
  [ stack(s) ]        one per thread (main thread ~8 MB reserved, Java threads ~1 MB) — grows down
  [ mmap region ]     shared libraries (.so), mapped files (.oat, .vdex, .art), anonymous mmaps,
                      ART heap spaces, thread stacks, ashmem / memfd, GPU buffers
  [ heap (brk) ]      native malloc arenas (Scudo/jemalloc use mmap too)
  [ data / bss ]      globals
  [ text ]            program code
low addresses
```

- `cat /proc/<pid>/maps` (or `smaps` for per-mapping RSS/PSS) shows every mapping. On a debuggable
  app: `adb shell run-as com.medicaprof.pro cat /proc/self/maps`.
- `mmap` maps a file or anonymous memory into the address space. ART maps `.oat` / `.vdex` code
  files, and databases (SQLite can use `mmap`) are file-backed.
- **Stacks:** deep recursion → `StackOverflowError`. Each thread reserves stack memory. Thousands
  of threads use a lot of memory, which is one reason coroutines scale better than threads
  (Phase 1 file 07).

---

## 5. Kernel memory management on Android

- **Page cache:** recently read files stay in RAM. "Free" memory on Linux is mostly used as
  cache, so a phone with "little free memory" is normal.
- **kswapd:** a kernel thread that reclaims pages in the background when free memory gets low
  (drops clean pages, compresses anonymous pages into zRAM).
- **Direct reclaim:** if memory runs out faster than kswapd can free it, the allocating thread
  (maybe your UI thread!) has to reclaim memory itself. This causes jank.
- **PSI (Pressure Stall Information):** the kernel measures how much time tasks are stalled
  waiting for memory. **lmkd** (Android's low-memory killer daemon) uses PSI to decide when to kill
  processes (file 04).
- **ashmem / memfd:** shared memory regions between processes (used for bitmaps over Binder,
  graphics buffers, `SharedMemory` API).
- **ION / DMA-BUF:** memory for the GPU, the camera and the display, shared between drivers.
  It shows up as "Graphics" / "GL" / "EGL" memory (file 06).

---

## 6. 16 KB page size (Android 15+)

Some new Android devices use **16 KB memory pages** instead of 4 KB. This improves performance
(fewer TLB misses, faster app launch, better battery) but uses a little more memory.

**What it means for apps:**
- **Pure Kotlin/Java apps:** nothing to do.
- **Apps with native code (`.so`)** (your own NDK code, **or SDKs** like some image, video, ML,
  database or analytics libraries) must have their ELF segments **aligned to 16 KB**. Otherwise
  the app may crash or fail to install on 16 KB devices.
- **Google Play requires** that new apps and updates targeting Android 15+ support 16 KB pages
  (from late 2025; check the current deadline).

**How to check and fix:**
- **APK Analyzer** in Android Studio shows alignment warnings for `.so` files. Lint also warns.
- Build with a recent **NDK (r28+ aligns to 16 KB by default)** and recent AGP (which zip-aligns
  uncompressed libraries to 16 KB).
- **Update third-party SDKs** that bundle native libraries.
- Never hard-code `4096` as the page size in native code: use `getpagesize()` / `sysconf(_SC_PAGESIZE)`.
- Test on the **16 KB emulator image** or on a device with the 16 KB developer option.

---

## 7. Practical tools for this level

```bash
adb shell cat /proc/meminfo                 # system-wide: MemTotal, MemAvailable, Cached, SwapTotal (zRAM)…
adb shell dumpsys meminfo                   # all processes by PSS, grouped by oom_adj category
adb shell dumpsys meminfo com.medicaprof.pro
adb shell showmap <pid>                     # per-mapping PSS (root / debuggable builds)
adb shell cat /proc/pressure/memory         # PSI: some/full stall percentages
adb shell getconf PAGE_SIZE                 # 4096 or 16384
```

---

## Pitfalls

- Reading **RSS** or **VSS** as "how much memory my app uses" (use PSS / private dirty).
- Thinking "free memory is low" means a problem. Linux uses free memory as cache.
- Ignoring native and graphics memory because the Java heap looks fine.
- Assuming swap exists. On Android, dirty pages stay in RAM (compressed at best).
- Hard-coding a 4 KB page size, or shipping unaligned `.so` files from old SDKs.
- Creating thousands of threads (stack memory).

---

## Interview questions

1. What's the difference between RSS, PSS and USS? Which one does Android use, and why?
2. What's a page fault? Minor vs major?
3. Why does Android use zRAM instead of swap?
4. Why are dirty private pages more expensive than clean pages?
5. How does zygote save memory for all apps?
6. What did the 16 KB page size change, and which apps must act?
7. Why does a `List<Int>` scan slower than an `IntArray`?

---

## Exercises

1. **meminfo tour.** Run `adb shell dumpsys meminfo com.medicaprof.pro` on the home screen. For
   each row (Java Heap, Native Heap, Code, Stack, Graphics, Private Other, System), write one
   sentence on what it contains.
2. **PSS vs RSS.** Compare `dumpsys meminfo` PSS with `top`'s RES for your app. Explain the gap.
3. **maps.** On a debug build, list the 10 largest mappings from `/proc/self/smaps`. Identify the
   `.oat`, `.so`, ART heap and stack mappings.
4. **16 KB check.** Open your release APK/AAB in APK Analyzer. List every `.so`, its owner (your
   code or which SDK), and its alignment. Run the app on the 16 KB emulator.
5. **Locality benchmark.** With a microbenchmark (Jetpack Microbenchmark), compare summing
   1,000,000 values in `IntArray` vs `List<Int>` vs `LinkedList<Int>`. Explain the results with
   cache lines and boxing.

---

## Resources (with what you'll learn there)

### Official documentation
- **Overview of memory management (Android)**: https://developer.android.com/topic/performance/memory-overview
  - Garbage collection, shared memory, how Android allocates and reclaims app memory, and
    switching between apps.
- **Memory allocation among processes**: https://developer.android.com/topic/performance/memory-management
  - Page types, kswapd, zRAM, the low-memory killer, and how PSS is calculated.
- **Support 16 KB page sizes**: https://developer.android.com/guide/practices/page-sizes
  - Who is affected, checking alignment, NDK/AGP versions, testing on emulators, and the Play
    requirement.
- **Investigate RAM usage / dumpsys meminfo**: https://developer.android.com/studio/command-line/dumpsys#meminfo
  - The meaning of each meminfo field.
- **AOSP: Low memory killer daemon (lmkd)**: https://source.android.com/docs/core/perf/lmkd
  - How lmkd uses PSI and oom_adj to choose processes to kill.
- **Linux kernel docs: Pressure Stall Information**: https://docs.kernel.org/accounting/psi.html
  - What PSI "some" and "full" mean.

### Books and articles (search by exact title)
- **"What Every Programmer Should Know About Memory"** (Ulrich Drepper, 2007)
  - The classic deep explanation of caches, DRAM, NUMA and virtual memory, and what they mean
    for code performance.
- **"Operating Systems: Three Easy Pieces"** (Arpaci-Dusseau), chapters on virtual memory (free online at ostep.org)
  - Address spaces, paging, TLBs, page replacement and swapping, explained step by step.
- **"Computer Systems: A Programmer's Perspective"** (Bryant, O'Hallaron), chapters 6 (memory hierarchy) and 9 (virtual memory)
  - Caches and locality with measurements, and how `malloc` and `mmap` work.
- **"Latency Numbers Every Programmer Should Know"** (Jeff Dean's numbers; interactive version by Colin Scott)
  - The orders of magnitude of cache, RAM, disk and network latency.
- **"Adding 16 KB page size to Android"** (Android Developers blog)
  - Why Google moved to 16 KB pages, the measured performance gains, and the migration plan.
- **"Understanding Android memory usage"** (Dianne Hackborn, Stack Overflow answer and Google I/O talk "Memory management for Android apps")
  - The classic explanation of PSS, private dirty and shared memory on Android.

---

## Checklist

- [ ] I can explain the memory hierarchy and why locality matters
- [ ] I know virtual memory, pages, page faults and copy-on-write
- [ ] I can define RSS, PSS and USS, and read dumpsys meminfo at a high level
- [ ] I know why zRAM exists and why dirty memory is expensive
- [ ] My app's native libraries support 16 KB pages

## My notes

_Write your 5-line summary here after finishing the file._
