# Native Memory and Memory Safety

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01–04, Phase 8 file 01 (threat model)

## Why it matters

Even an app written fully in Kotlin uses a lot of **native memory**:
- bitmaps (since Android 8),
- SQLite and Room,
- the WebView,
- media codecs and camera buffers,
- ML runtimes (LiteRT),
- and the native code inside third-party SDKs.

Native memory isn't managed by the GC, isn't limited by `memoryClass`, and its bugs are different:
- **native leaks** grow forever,
- **memory-safety bugs** (buffer overflows, use-after-free) cause crashes (`SIGSEGV`) and
  **security vulnerabilities**.

Google reports that memory-safety bugs have historically been the largest class of severe Android
security vulnerabilities. That's why Android is adding memory-safe Rust code and hardware
protections like **MTE**.

Seniors know how native memory is allocated, how JNI references leak, how to profile native heaps
(heapprofd/Perfetto), how to find memory-safety bugs (ASan/HWASan/MTE), and how to read native
crashes.

---

## 1. Native allocation on Android

- C/C++ code uses `malloc`/`free`, `new`/`delete`, and `mmap`.
- **Allocator:** Android uses **Scudo** (since Android 11) as the default `malloc`, a hardened
  allocator that detects some misuse (double free, some corruptions) and makes exploitation harder.
  Older versions used jemalloc/dlmalloc.
- `Debug.getNativeHeapAllocatedSize()` / `getNativeHeapSize()` give the native heap numbers from
  Kotlin. `dumpsys meminfo` shows **Native Heap** (malloc), plus `.so mmap`, `Other mmap`,
  `Unknown`.
- **Java objects that own native memory:** `Bitmap`, `HardwareBuffer`, SQLite cursors, `MediaCodec`,
  `ImageReader`/`ImageProxy`, LiteRT `Interpreter`, `ByteBuffer.allocateDirect`. Their native memory
  is freed when you **close/release** them, or (for some) when the Java object is collected (via
  `NativeAllocationRegistry` / `Cleaner`). **Always close explicitly** (`use { }`). Waiting for GC
  means waiting an unknown amount of time.

```kotlin
// Cursors, codecs, interpreters, ImageProxy: close deterministically
db.query(sql).use { cursor -> while (cursor.moveToNext()) { /* … */ } }
interpreter.use { it.run(input, output) }
```

---

## 2. JNI and memory

If you write NDK code (or review an SDK that does):

| Reference type | Lifetime | Leak risk |
|---|---|---|
| **Local reference** (`jobject` from JNI calls) | until the native method returns | the local reference table has a limit (classically 512 slots). Creating many in a loop → "local reference table overflow" crash. Use `DeleteLocalRef` or `PushLocalFrame`/`PopLocalFrame` |
| **Global reference** (`NewGlobalRef`) | until `DeleteGlobalRef` | **a GC root**: the Java object never dies. A classic native → Java leak |
| **Weak global reference** (`NewWeakGlobalRef`) | doesn't prevent collection | must check if it's still alive before use |

```cpp
extern "C" JNIEXPORT void JNICALL
Java_com_medicaprof_native_Ecg_registerListener(JNIEnv* env, jobject thiz, jobject listener) {
    // Keep it beyond this call → global ref; MUST be deleted in unregister()
    gListener = env->NewGlobalRef(listener);
}
extern "C" JNIEXPORT void JNICALL
Java_com_medicaprof_native_Ecg_unregisterListener(JNIEnv* env, jobject) {
    if (gListener) { env->DeleteGlobalRef(gListener); gListener = nullptr; }
}
```

**Other JNI rules:**
- `GetByteArrayElements` / `GetStringUTFChars` must be paired with their `Release…` calls.
  Prefer `GetByteArrayRegion` for small copies, or **direct `ByteBuffer`s** for zero-copy sharing.
- Never cache a `JNIEnv*` across threads. Attach native threads with `AttachCurrentThread`, and
  detach them before they exit.
- **CheckJNI** (enabled by default on debuggable apps / the emulator) catches many misuse bugs.
  Read its aborts carefully.

---

## 3. Native memory leaks: finding them

**Symptoms:** "Native Heap" in `dumpsys meminfo` grows over time, while the Java heap is stable.
There's no LeakCanary for this.

**Tools:**
- **Android Studio Memory Profiler → "Track native allocations"** (API 29+, uses heapprofd): records
  native allocations with call stacks, and shows what's still unreleased.
- **Perfetto with heapprofd:** a native heap profile with call stacks, viewed in
  ui.perfetto.dev as a flame graph of **unreleased** memory. It works on profileable or
  debuggable builds (file 09).

```bash
# Native heap profile of the running app for 30 s (tools/heap_profile script from Perfetto)
python3 heap_profile -n com.medicaprof.pro -d 30000
# open the produced trace in https://ui.perfetto.dev → "Unreleased malloc size" flame graph
```

- **`malloc_debug` / `libmemunreachable`:** `dumpsys meminfo --unreachable <pid>` (debuggable apps)
  lists native allocations that **nothing points to anymore**. These are definitely leaks.
- **Common native leaks:** not closing cursors, codecs or `ImageReader` images; SDK native leaks
  (update the SDK, report it); global JNI references; caches in C++ code without limits.

**Make the app profileable:** add `<profileable android:shell="true"/>` in the manifest of a release
build variant used for profiling. That gives realistic performance with profiling access
(Phase 7 file 01).

---

## 4. Memory-safety bugs

| Bug | Example | Consequence |
|---|---|---|
| **Buffer overflow** | writing 300 bytes into a 256-byte buffer | memory corruption, crashes, **code execution exploits** |
| **Use-after-free** | using a pointer after `free` | random crashes, exploitable |
| **Double free** | `free(p)` twice | allocator corruption (Scudo aborts) |
| **Uninitialized memory** | reading a variable never written | random behavior, information leaks |
| **Data races** | two threads write without synchronization | corruption, crashes |

**Why they matter for a medical app:** an image or PDF parser in native code that processes a file
received from an untrusted source (a patient upload, a chat attachment) is an **attack surface**.
A crafted file could exploit a parser bug. Keep native SDKs updated, and parse untrusted files
in the most memory-safe way possible (platform decoders, which are hardened and updated through
system updates, or isolated processes).

### Tools to find them

| Tool | How | Cost |
|---|---|---|
| **ASan** (AddressSanitizer) | compiler instrumentation + shadow memory, detects overflows and use-after-free precisely | ~2× slower, ~2–3× memory. Debug/testing builds only |
| **HWASan** (Hardware-assisted ASan, arm64) | uses pointer tagging (Top-Byte Ignore) | much lower memory overhead than ASan. Needs arm64 devices with HWASan-enabled system images or special builds |
| **MTE** (Memory Tagging Extension, Armv9; for example Pixel 8 and newer) | the **hardware** tags memory and pointers; mismatches trap | low overhead, so it's usable on real devices. Apps can opt in with `android:memtagMode="sync"` (debugging) or `"async"` |
| **GWP-ASan** | samples a tiny fraction of allocations with guard pages, **in production** | almost free; finds bugs in the field. Enabled for some system processes, and apps can opt in (`android:gwpAsanMode="always"`) |
| **UBSan** | undefined behavior (integer overflow, bad shifts) | testing builds |
| **Fuzzing** (libFuzzer) with ASan | random inputs to parsers | finds bugs before attackers do |

```groovy
// app/build.gradle(.kts) — an ASan/HWASan build type for native testing (simplified)
android {
    buildTypes {
        create("asan") {
            initWith(getByName("debug"))
            externalNativeBuild { cmake { arguments += listOf("-DANDROID_SANITIZE=hwaddress") } }
        }
    }
}
```

**Memory-safe languages:** Android adds new native code in **Rust** where possible, and Google
reports that memory-safety vulnerabilities dropped as the share of new memory-unsafe code fell.
For app teams: prefer Kotlin/Java, then platform APIs, and only then your own C/C++. If you need
native code, consider Rust for new parsers.

---

## 5. Reading native crashes

A native crash shows up as a **tombstone** (`/data/tombstones/`, in logcat, Play Console, and
Crashlytics with NDK support):

```
signal 11 (SIGSEGV), code 1 (SEGV_MAPERR), fault addr 0x0000000000000010
backtrace:
  #00 pc 000000000004a2c4  /data/app/…/lib/arm64/libecg.so (parse_packet+132)
  #01 pc 0000000000049f10  /data/app/…/lib/arm64/libecg.so (on_data+64)
```

- **SIGSEGV with a small fault address** (0x10) → probably a null pointer + field offset.
- **SIGABRT** with a Scudo message → heap corruption, double free.
- **`SEGV_MTESERR`** (MTE) → a tag mismatch: the exact bad access.
- **Symbolication:** upload **native debug symbols** to Play Console and Crashlytics
  (`android.buildTypes.release.ndk.debugSymbolLevel = "FULL"`). Otherwise traces show only addresses.
- `ndk-stack` symbolizes logcat traces locally with your unstripped `.so` files.

---

## 6. Practical rules for app teams

1. Keep native code minimal. Prefer Kotlin and platform APIs.
2. **Inventory native libraries** (APK Analyzer → `lib/`): which SDK brings which `.so`, its
   version, and its 16 KB alignment (file 01).
3. Close native-backed objects deterministically (`use { }`).
4. Track the **native heap** in memory budgets, not just the Java heap (file 09).
5. Run instrumented tests on a **HWASan or MTE** device or build for any code that has C/C++.
6. Upload native symbols for every release.
7. Update SDKs with native parsers promptly (security fixes).

---

## Pitfalls

- Looking only at the Java heap while the native heap grows.
- Relying on GC to free native-backed objects (cursors, codecs, interpreters).
- JNI global references that are never deleted.
- Creating JNI local references in a loop without deleting them.
- Shipping release builds without native debug symbols.
- Old native SDKs (memory-safety CVEs, no 16 KB support).
- Running ASan builds in production (too slow).
- Parsing untrusted files with your own C/C++ code without fuzzing.

---

## Interview questions

1. Which Java/Kotlin objects own native memory, and how should you release it?
2. Local vs global vs weak global JNI references: what leaks and why?
3. How would you find a native memory leak?
4. What is Scudo?
5. ASan vs HWASan vs MTE vs GWP-ASan: when do you use each one?
6. Why is memory safety a security topic, and why does Android adopt Rust?
7. How do you read a native crash tombstone?
8. Why must you upload native debug symbols?

---

## Exercises

1. **Native inventory.** List all `.so` files in your release AAB with their SDK and version, and
   check them for known CVEs and 16 KB alignment.
2. **Close everything.** Search MedicaProf / Pro for cursors, `ImageProxy`, `MediaPlayer`/ExoPlayer,
   and interpreters that aren't closed deterministically. Fix them with `use { }` and lifecycle
   callbacks.
3. **Native profile.** On a profileable build, record a native allocation profile with Perfetto
   heapprofd while scrolling images. Find the top 3 allocation stacks.
4. **JNI lab (optional).** Write a tiny NDK function that leaks a global reference. Find it with a
   Java heap dump (the object kept by a "JNI Global" root), then fix it.
5. **Sanitizer.** Build a small C parser with HWASan (or ASan on the emulator). Plant a buffer
   overflow and see the report. Then run it with a simple fuzzer.

---

## Resources (with what you'll learn there)

### Official documentation
- **Debug native memory use (Android Studio native allocations)**: https://developer.android.com/studio/profile/memory-profiler#native-memory
  - Recording native allocations with call stacks in the profiler.
- **Perfetto: Heap profiling (heapprofd)**: https://perfetto.dev/docs/data-sources/native-heap-profiler
  - How native heap profiling works, how to record, and how to read the flame graphs.
- **JNI tips**: https://developer.android.com/training/articles/perf-jni
  - Local/global references, threads, `JNIEnv`, arrays and strings, and common mistakes.
- **NDK: Address Sanitizer / HWASan**: https://developer.android.com/ndk/guides/asan and https://developer.android.com/ndk/guides/hwasan
  - Building and running sanitized native code.
- **Arm Memory Tagging Extension (MTE) on Android**: https://developer.android.com/ndk/guides/arm-mte
  - Enabling MTE for your app, sync vs async modes, and reading MTE crash reports.
- **GWP-ASan**: https://developer.android.com/ndk/guides/gwp-asan
  - Sampling allocations in production to find heap bugs.
- **Scudo hardened allocator (AOSP)**: https://source.android.com/docs/security/test/scudo
  - Why Android moved to Scudo, and what it detects.
- **Diagnosing native crashes / tombstones (AOSP)**: https://source.android.com/docs/core/tests/debug/native-crash
  - Reading crash dumps and common signal types.
- **Upload native debug symbols (Play Console / Crashlytics NDK)**: https://developer.android.com/build/include-native-symbols and https://firebase.google.com/docs/crashlytics/ndk-reports
  - Getting readable native stack traces in production.

### Articles (search by exact title)
- **"Memory Safe Languages in Android 13"** and **"Eliminating Memory Safety Vulnerabilities at the Source"** (Google Security Blog)
  - Data showing memory-safety bugs dropping as Android moved new code to Rust.
- **"Arm Memory Tagging Extension: a hardware approach to memory safety"** (Arm and Google blog posts, including the Pixel 8 MTE announcement)
  - How MTE works, and its performance cost.
- **"Use-after-free and buffer overflows explained"** (OWASP / CWE pages CWE-416, CWE-787)
  - Precise definitions of the most dangerous memory-safety bug classes.
- **"Fuzzing on Android"** (AOSP docs: https://source.android.com/docs/security/test/fuzz-sanitize)
  - libFuzzer with sanitizers to find parser bugs.

---

## Checklist

- [ ] I know which objects own native memory and I close them deterministically
- [ ] I can handle JNI references correctly
- [ ] I can profile the native heap with the profiler and Perfetto
- [ ] I know ASan, HWASan, MTE and GWP-ASan and when to use each
- [ ] My releases upload native symbols, and my native SDKs are inventoried and current

## My notes

_Write your 5-line summary here after finishing the file._
