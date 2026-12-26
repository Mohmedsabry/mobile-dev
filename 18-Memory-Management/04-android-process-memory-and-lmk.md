# Android Process Memory, Memory Pressure and the Low-Memory Killer

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01–03, Phase 2 files 01 (lifecycle) and 02 (process death)

## Why it matters

On Android, your app doesn't "run out of memory" only through `OutOfMemoryError`. Much more
often, **the system kills your process** to free memory for other apps. This happens in the
background (the user comes back and the app restarts, Phase 2 file 02), and sometimes even in the
foreground on low-RAM devices.

Every MB you hold in the background makes your app **more likely to be killed**. Seniors know the
limits per app, the process priorities, how lmkd chooses victims, what `onTrimMemory` is for, how
to **detect** these kills in production, and how to design for low-RAM devices (very common among
MedicaLab's patient users).

---

## 1. Per-app limits

```kotlin
val am = context.getSystemService<ActivityManager>()!!
val heapLimitMb = am.memoryClass            // e.g. 192–512 MB: max Java heap for normal apps
val largeHeapMb = am.largeMemoryClass       // with android:largeHeap="true"
val isLowRam = am.isLowRamDevice            // Android Go / low-RAM devices
val info = ActivityManager.MemoryInfo().also { am.getMemoryInfo(it) }
// info.availMem, info.totalMem, info.lowMemory, info.threshold
Runtime.getRuntime().maxMemory()            // the same Java heap limit, in bytes
```

- The **memory class** limits only the **Java heap**. Native memory (bitmaps since Android 8, NDK
  code, ML models) is **not** limited by it, but it **counts toward PSS**, and so toward the risk
  of being killed.
- **`largeHeap="true"`** raises the Java heap limit. It doesn't make the device have more RAM. It
  makes GC pauses longer and your app a **bigger target** for lmkd. Use it only for apps that
  really need it (photo editors), never to hide a leak.
- **Low-RAM / Android Go devices** (1–2 GB): smaller memory class, fewer cached processes. Test on
  them (an emulator with 2 GB RAM, or a real low-end phone).

---

## 2. Process importance: who gets killed first

Android ranks processes by importance. Each gets an **`oom_score_adj`** (higher = killed sooner).

| State (approximate `oom_adj` category) | Example |
|---|---|
| **Foreground** (`FOREGROUND_APP`, ~0) | the activity the user sees, or a process running code for it |
| **Visible** (~100) | a visible but not focused activity (behind a dialog, split screen) |
| **Perceptible** (~200) | foreground service (music, navigation, upload with notification) |
| **Service** (~500) | started background services (heavily restricted in modern Android) |
| **Home / previous** (~600–700) | the launcher, the app the user just left |
| **Cached** (900–999) | apps in the background with no active components: **the first candidates** |

```bash
adb shell dumpsys activity processes | grep -A3 com.medicaprof   # see the current adj and state
adb shell cat /proc/<pid>/oom_score_adj
adb shell dumpsys meminfo   # the summary groups processes by these categories
```

- **Cached processes** are kept only as a speed-up for switching back. They're killed in LRU order,
  weighted by their **size**. A cached app using 300 MB goes before one using 60 MB.
- **Freezing cached apps (Android 14+ and some earlier devices):** cached processes are
  **frozen** (no CPU at all) shortly after going to the background. Background work must use
  WorkManager and the proper APIs. A coroutine "running in the background" in a cached process
  simply stops.

---

## 3. lmkd: how the kill decision is made

- **lmkd** (the user-space low-memory killer daemon) watches **memory pressure** using the kernel's
  **PSI** (Pressure Stall Information) and other signals (free memory, zRAM usage, thrashing).
- When pressure is high, lmkd kills processes starting from the **highest `oom_score_adj`**, and
  among equals, the biggest ones.
- Under critical pressure it can kill **perceptible and even foreground** processes, especially
  on low-RAM devices.
- The user sees: the app restarts from scratch, or the activity is restored (with saved state).
  There's **no crash dialog** and **no stack trace**.

**What this means for design:**
- **Process death is normal** (Phase 2 file 02): save UI state in `SavedStateHandle`, persist drafts
  (prescription drafts!) in Room/DataStore, and never keep critical state only in memory.
- **Shrink in the background:** release caches when your UI is hidden (section 4). A smaller cached
  app survives longer, so the user's next return is a warm start, not a cold one.

---

## 4. `onTrimMemory` / `ComponentCallbacks2`

```kotlin
class MedicaApp : Application(), ComponentCallbacks2 {
    override fun onTrimMemory(level: Int) {
        super.onTrimMemory(level)
        when {
            level >= ComponentCallbacks2.TRIM_MEMORY_BACKGROUND -> {
                // app is in the LRU list (cached): release as much as possible
                imageLoader.memoryCache?.clear()
                appointmentsCache.clear()
            }
            level >= ComponentCallbacks2.TRIM_MEMORY_UI_HIDDEN -> {
                // UI just went to the background: release UI-only resources
                imageLoader.memoryCache?.trimToSize(imageLoader.memoryCache!!.maxSize / 2)
            }
        }
    }
}
```

- **Android 14 deprecated the `TRIM_MEMORY_RUNNING_*` levels and `TRIM_MEMORY_COMPLETE`/`MODERATE`**
  (they aren't delivered to apps anymore). Rely on **`TRIM_MEMORY_UI_HIDDEN`** and
  **`TRIM_MEMORY_BACKGROUND`**.
- Use `>=` comparisons, because new levels may be added.
- Image loaders (Coil, Glide) already listen to trim callbacks. Register your **own** caches too.
- `onLowMemory()` is the old callback, roughly equal to the critical level. Treat it like
  `TRIM_MEMORY_BACKGROUND`.

---

## 5. Detecting kills and OOMs in production

### `ApplicationExitInfo` (API 30+)

```kotlin
fun reportPreviousExits(context: Context, analytics: Analytics) {
    val am = context.getSystemService<ActivityManager>()!!
    val exits = am.getHistoricalProcessExitReasons(context.packageName, 0, 10)
    val lastSeen = prefs.lastReportedExitTimestamp
    exits.filter { it.timestamp > lastSeen }.forEach { e ->
        analytics.log("process_exit", mapOf(
            "reason" to e.reason,          // REASON_LOW_MEMORY, REASON_CRASH, REASON_ANR, REASON_USER_REQUESTED, REASON_SIGNALED, …
            "importance" to e.importance,  // was it foreground or cached when it died?
            "pss_kb" to e.pss,             // memory at death
            "rss_kb" to e.rss,
            "description" to (e.description ?: ""),
        ))
    }
    exits.maxOfOrNull { it.timestamp }?.let { prefs.lastReportedExitTimestamp = it }
}
```

- **`REASON_LOW_MEMORY`** with `importance = FOREGROUND` means users experienced a "crash" that
  Crashlytics never saw. Track it per device RAM class and per screen.
- `REASON_CRASH_NATIVE` / `REASON_ANR` exits also give you a trace (`getTraceInputStream()`).
- Some exit reasons are recorded as `REASON_SIGNALED` (killed by a signal) or `REASON_OTHER`.
  Combine them with `pss` and `importance`.

### OOM crashes
- `OutOfMemoryError` crashes appear in Crashlytics. Group them by **what allocated** (the stack
  trace often shows the *last* allocation, not the cause) and by device memory class.
- Add **custom keys** to crash reports: `heap_used_mb`, `heap_max_mb`, `native_heap_mb`
  (`Debug.getNativeHeapAllocatedSize()`), the current screen, the number of images in memory.
- **Android vitals** in Play Console: the "user-perceived" crash and ANR rates. Low-memory kills
  aren't shown as crashes, which is why `ApplicationExitInfo` matters.

---

## 6. Designing for low-RAM devices

- **Budget memory per screen** (file 09): for example, "the appointment list must stay under
  120 MB PSS on a 2 GB device".
- **Images:** smaller memory caches on low-RAM devices (Coil does this automatically), RGB_565 or
  hardware bitmaps, thumbnails in lists (file 06).
- **Paging** instead of loading all records (Phase 5 file 05).
- **Fewer processes:** don't add `android:process=":sync"` without a real reason. Every process
  pays the base cost of ART and the framework (tens of MB).
- **Disable heavy features** on low-RAM devices (`isLowRamDevice`): fewer animations, no
  on-device AI models (Phase 17 file 07), a smaller offline cache.
- **WebView** is very heavy (a separate renderer process). Avoid keeping several alive.
- **Test:** a 2 GB emulator, "Don't keep activities" (developer options), and
  `adb shell am kill com.medicaprof.pro` in the background to check restoration (Phase 2 file 02).
  `adb shell am send-trim-memory com.medicaprof.pro RUNNING_CRITICAL` triggers trim callbacks on
  older versions. Use `UI_HIDDEN` / `BACKGROUND` levels to test the modern paths.

---

## Pitfalls

- Using `largeHeap` to hide leaks.
- Assuming the memory class limits total memory (it limits only the Java heap).
- Keeping big caches when the UI is hidden, so the app is killed first and cold-starts every time.
- Relying on `TRIM_MEMORY_RUNNING_*` levels (deprecated in Android 14).
- No production signal for low-memory kills (only looking at crash rates).
- Extra processes "for isolation" without measuring their cost.
- Background work in plain coroutines in a cached process (frozen, then killed).
- Not testing on low-RAM devices.

---

## Interview questions

1. What does `memoryClass` limit, and what doesn't it limit?
2. Why is `largeHeap` usually a bad idea?
3. How does Android decide which process to kill? What is `oom_score_adj`?
4. What does lmkd use to measure memory pressure?
5. Which `onTrimMemory` levels matter today, and what do you do at each?
6. How do you find out that users' apps were killed for low memory?
7. What happens to cached apps on Android 14+ (freezing)?
8. How would you adapt an app for 2 GB devices?

---

## Exercises

1. **Limits.** Log `memoryClass`, `largeMemoryClass`, `isLowRamDevice` and `totalMem` on 3 devices
   or emulators. Keep a table.
2. **Process states.** Open Pro, press Home, then open 5 heavy apps. Watch Pro's `oom_score_adj`
   with `dumpsys activity processes` until it's killed. Note the PSS at each step.
3. **Trim.** Implement `onTrimMemory` for your caches (images, appointments, search results).
   Measure the PSS before and after moving to the background.
4. **Exit reasons.** Add `ApplicationExitInfo` reporting to analytics (no PHI), with a dashboard of
   low-memory exits by importance and device RAM.
5. **Low-RAM pass.** Run Pro on a 2 GB emulator with "Don't keep activities". List and fix any
   state lost after restoration.

---

## Resources (with what you'll learn there)

### Official documentation
- **Memory allocation among processes**: https://developer.android.com/topic/performance/memory-management
  - Process categories, the low-memory killer, and how PSS influences kills.
- **Processes and app lifecycle**: https://developer.android.com/guide/components/activities/process-lifecycle
  - Foreground, visible, service and cached processes, and what affects their ranking.
- **Manage your app's memory: release memory in response to events**: https://developer.android.com/topic/performance/memory#release
  - `onTrimMemory`, checking available memory, and avoiding waste.
- **ComponentCallbacks2 (API reference)**: https://developer.android.com/reference/android/content/ComponentCallbacks2
  - Trim levels and which ones are deprecated in Android 14.
- **ApplicationExitInfo (API reference)**: https://developer.android.com/reference/android/app/ApplicationExitInfo
  - All exit reasons, importance, PSS/RSS at death, and traces.
- **Cached apps freezer (Android 14 behavior changes / AOSP docs)**: https://source.android.com/docs/core/perf/cached-apps-freezer
  - How cached processes are frozen, and what it means for background work.
- **Low memory killer daemon (lmkd)**: https://source.android.com/docs/core/perf/lmkd
  - PSI-based kill decisions and configuration properties.
- **Optimize for Android (Go edition)**: https://developer.android.com/guide/topics/androidgo
  - Memory targets and best practices for low-RAM devices.

### Articles and talks (search by exact title)
- **"Who killed my app? Understanding Android process death"** / **"Process death on Android"** (community articles, e.g. ProAndroidDev; search by title)
  - Practical explanation of process death and how to test it.
- **"Learning from Android app exit reasons"** / **"ApplicationExitInfo: why did my app die?"** (Android Developers Medium and community posts)
  - Using exit reasons in production to find hidden low-memory kills.
- **"Memory management in Android"** (Google I/O talks, e.g. "Understanding Android memory usage" and "Android memory and performance" sessions)
  - How Android shares memory, PSS, and why background memory matters.
- **"Android Vitals: user-perceived crash and ANR rates"** (Play Console Help)
  - What Play measures, and what it doesn't (low-memory kills).

---

## Checklist

- [ ] I know the per-app limits and what they cover
- [ ] I can explain process importance, `oom_score_adj` and lmkd
- [ ] My app releases memory on `UI_HIDDEN` and `BACKGROUND`
- [ ] I track low-memory exits in production with `ApplicationExitInfo`
- [ ] My app works well on low-RAM devices and survives process death

## My notes

_Write your 5-line summary here after finishing the file._
