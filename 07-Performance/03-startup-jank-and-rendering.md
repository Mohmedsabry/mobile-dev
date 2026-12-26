# App Startup, Jank and Rendering

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 01–02, Phase 3 file 03

## Why it matters

Startup is the first impression: users abandon slow-starting apps, and Play vitals tracks it.
Jank (stuttering scroll and animations) makes an app feel cheap even if it's correct. Both are
measurable and fixable with well-known techniques:
- lazy initialization,
- baseline profiles,
- avoiding main-thread work,
- R8.

These often give **20–40% startup improvements** for little code.

---

## 1. Startup types and metrics

| Type | What exists already | Typical cost |
|---|---|---|
| **Cold** | nothing: process created, `Application` created, Activity created, first frame | highest. Play's "slow" threshold is about 5s |
| **Warm** | process alive, Activity recreated (user backed out, or after an Activity was destroyed) | medium (~2s threshold) |
| **Hot** | process and Activity alive, just brought to the foreground | lowest (~1.5s threshold) |

### Metrics
- **TTID (Time To Initial Display):** until the first frame is drawn. Logcat shows
  `ActivityTaskManager: Displayed com.medicaprof.pro/.MainActivity: +1s234ms`.
- **TTFD (Time To Full Display):** until the content is **usable** (data loaded, not just a
  shimmer). You report it yourself:

```kotlin
// Compose: report when real content is shown
@Composable fun HomeScreen(state: HomeUiState) {
    ReportDrawnWhen { state.content is ContentState.Loaded }     // calls Activity.reportFullyDrawn()
    …
}
// Or ReportDrawnAfter { suspend until data ready }, or FullyDrawnReporter in Views
```

Macrobenchmark's `StartupTimingMetric` measures both. Optimize **TTFD**, which is what users feel.

---

## 2. What happens during a cold start

```
Zygote fork → bindApplication → [ContentProviders init] → Application.onCreate()
 → Activity.onCreate() → setContent { } (first composition) → measure/layout/draw → first frame (TTID)
 → load data → content composed → reportFullyDrawn (TTFD)
```

Where time usually goes:
1. **Application.onCreate:**
   - SDK initializations (analytics, crash reporting, maps, payment, chat),
   - DI graph creation,
   - eager `@Singleton`s,
   - DataStore and DB reads,
   - **main-thread disk I/O**.
2. **ContentProviders:** many libraries auto-initialize through manifest ContentProviders, each
   with a cost.
3. **Class loading and JIT:** first-run code is interpreted or JIT-compiled. **Baseline profiles
   fix this** (section 4).
4. **First composition:** a big UI tree, heavy theme setup, synchronous image decoding, fonts.
5. **Data loading** before TTFD: network calls in sequence instead of parallel, no cache.

---

## 3. Startup optimization techniques

### Do less in `Application.onCreate`

```kotlin
class App : Application() {
    @Inject lateinit var crashReporting: CrashReporting
    @Inject lateinit var appScope: CoroutineScope                    // @ApplicationScope, Dispatchers.Default + SupervisorJob

    override fun onCreate() {
        super.onCreate()
        crashReporting.init()                                       // keep: needed to catch startup crashes
        appScope.launch { analytics.init(); remoteConfig.fetch() }  // defer: background, non-critical
        // Maps, chat, payment SDKs: init lazily when the feature is first opened
    }
}
```

- **Classify every initialization:**
  - needed before the first frame (crash reporting, DI, theme settings),
  - needed soon (analytics, remote config): background,
  - needed for one feature (maps, video SDK, payments): lazy, on first use.
- **Lazy dependencies:** inject `Lazy<HeavySdk>` / `Provider<T>` in Hilt so construction happens on
  first use.
- **No main-thread I/O:** read DataStore or the DB asynchronously. If the theme must be known
  before the first frame, use the **SplashScreen API** to hold the splash
  (`setKeepOnScreenCondition { !settingsLoaded }`) instead of `runBlocking`.

### App Startup library

```xml
<!-- Remove a library's auto-init ContentProvider and control it yourself -->
<provider android:name="androidx.startup.InitializationProvider" android:authorities="${applicationId}.androidx-startup" tools:node="merge">
    <meta-data android:name="com.example.SomeSdkInitializer" tools:node="remove" />
</provider>
```

```kotlin
class AnalyticsInitializer : Initializer<Analytics> {
    override fun create(context: Context): Analytics = Analytics.init(context)
    override fun dependencies(): List<Class<out Initializer<*>>> = emptyList()
}
// Lazy init later: AppInitializer.getInstance(context).initializeComponent(AnalyticsInitializer::class.java)
```

It merges many ContentProviders into one and lets you disable auto-init for lazy loading.

### SplashScreen API
Since Android 12, the system shows a splash automatically. Use `androidx.core:core-splashscreen`
for consistent behavior on older versions, and keep the splash **short** (don't add artificial
delays).

### First screen
- Show **cached data** immediately (offline-first, Phase 4, file 07) rather than waiting for the
  network.
- Start independent requests **in parallel** (`coroutineScope { async {…}; async {…} }`).
- Keep the first screen's composition light. Defer heavy, below-the-fold sections.

---

## 4. Baseline profiles and startup profiles

### The problem
Android apps ship as DEX bytecode. On first launch after install, ART **interprets** and
**JIT-compiles** code, which is slow. Over days, background `dex2opt` compiles hot code based on
usage profiles. New installs and updates start slow.

### The solution
A **baseline profile** is a list of classes and methods that are hot during critical user
journeys, shipped **inside your app**. At install time, ART **AOT-compiles** those methods
immediately, so users get fast code from the first launch.

- Typical gains: **~20–40% faster startup** and noticeably smoother first scrolls (Google reports
  ~30% faster code execution from the first launch).
- Libraries (Compose, AndroidX) ship their own profiles. Your app's profile covers **your** code
  and the library code you actually use.

### Generating one (Baseline Profile Gradle plugin)

```kotlin
// :baselineprofile module (template: New Module → Baseline Profile Generator)
@RunWith(AndroidJUnit4::class)
class BaselineProfileGenerator {
    @get:Rule val rule = BaselineProfileRule()

    @Test fun generate() = rule.collect(packageName = "com.medicaprof.pro", includeInStartupProfile = true) {
        pressHome()
        startActivityAndWait()                                     // startup journey
        device.findObject(By.res("doctor_list")).fling(Direction.DOWN)   // scroll journey
        device.findObject(By.text("Dr. Sara")).click()             // open details
        device.waitForIdle()
    }
}
```

```bash
./gradlew :app:generateBaselineProfile     # runs on a GMD or device; writes src/main/generated/baselineProfiles/baseline-prof.txt
```

The generated file looks like this:

```
HSPLcom/medicaprof/pro/MainActivity;->onCreate(Landroid/os/Bundle;)V
Lcom/medicaprof/pro/home/HomeViewModel;
```

(`H` = hot, `S` = startup, `P` = post-startup.)

- **Startup profiles** (`includeInStartupProfile = true`) also tell R8 to **lay out startup code
  together in the primary DEX file** (DEX layout optimization), which further reduces startup I/O.
- **Measure the impact** with Macrobenchmark: `CompilationMode.None()` vs
  `CompilationMode.Partial(BaselineProfileMode.Require)`.
- Regenerate profiles regularly (CI on release branches), because code changes make them stale.
- **ProfileInstaller** (`androidx.profileinstaller`) makes profiles work for sideloaded and
  non-Play installs and in benchmarks.
- **Cloud profiles:** Play also aggregates usage profiles from real users and delivers them over
  time. Baseline profiles cover the first days and new versions.

---

## 5. Jank: frames and rendering

### Frame budget
- 60 Hz → **16.6 ms** per frame. 90 Hz → 11.1 ms. 120 Hz → 8.3 ms.
- Each frame:
  - **main thread:** input, animation, composition, measure/layout, record draw commands,
  - **RenderThread:** sends commands to the GPU,
  - **GPU:** renders.
- Missing the deadline causes a **dropped or janky frame**. Frames over 700 ms count as **frozen**.

### Common causes of jank in Compose apps
1. **Unnecessary recompositions** on scroll or animation (unstable parameters, state read too
   high, Phase 3, file 03).
2. **Reading fast-changing state in composition** instead of layout/draw (`Modifier.offset { }`
   lambda, `graphicsLayer { }`).
3. **Heavy work in composition:** sorting, filtering, date formatting and regex per item per
   recomposition. Do it in the ViewModel or cache with `remember`.
4. **Lazy list issues:** missing `key`s (items re-created), missing `contentType` (no reuse),
   huge item composables, nested scrolling containers, items without fixed or estimated sizes
   causing re-measurement.
5. **Main-thread I/O or locks:** SharedPreferences, DB queries, JSON parsing, synchronous image
   decoding.
6. **GC from allocation churn** (file 02).
7. **Debug builds:** Compose in debug is much slower. Always judge jank on release or benchmark
   builds with baseline profiles.
8. **Expensive drawing:** large blurs, shadows on many items, complex paths per frame, layers
   (`graphicsLayer` with `compositingStrategy = Offscreen`) when not needed.

### JankStats (field measurement)

```kotlin
class MainActivity : ComponentActivity() {
    private lateinit var jankStats: JankStats

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        jankStats = JankStats.createAndTrack(window) { frame ->
            if (frame.isJank) analytics.logJank(durationMs = frame.frameDurationUiNanos / 1_000_000, states = frame.states)
        }
        setContent { … }
    }
    override fun onResume() { super.onResume(); jankStats.isTrackingEnabled = true }
    override fun onPause() { super.onPause(); jankStats.isTrackingEnabled = false }
}

// Annotate UI state so jank reports say WHERE it happened
@Composable fun DoctorsList(listState: LazyListState) {
    val metricsStateHolder = rememberMetricsStateHolder()
    LaunchedEffect(listState) {
        snapshotFlow { listState.isScrollInProgress }.collect { scrolling ->
            if (scrolling) metricsStateHolder.state?.putState("DoctorsList", "Scrolling")
            else metricsStateHolder.state?.removeState("DoctorsList")
        }
    }
}
```

Sample it in production (for example 1% of sessions) and aggregate jank by screen and state.

---

## 6. R8: shrinking, optimization, obfuscation

R8 replaces ProGuard. At release build time it:
1. **Shrinks code:** removes unused classes, methods and fields (tree shaking from entry points).
2. **Optimizes:** inlining, class merging, removing dead branches, devirtualization, enum
   unboxing.
3. **Obfuscates:** renames to short names (`a.b.c`). Smaller DEX, and harder (not impossible) to
   reverse (Phase 8).
4. **Shrinks resources** (with `isShrinkResources = true`): removes unused resources.

```kotlin
android {
    buildTypes {
        release {
            isMinifyEnabled = true
            isShrinkResources = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
        }
    }
}
```

- **Full mode** (the default since AGP 8.0) applies more aggressive optimizations. It assumes less
  about reflection, so code relying on reflection needs explicit keep rules.
- **Keep rules** tell R8 not to remove or rename things accessed by reflection or JNI, or
  referenced by name (serialization of class names, Gson models, `Class.forName`, enum
  `valueOf` by name, custom Views in XML, JNI methods):

```proguard
# Keep a model used by Gson reflection (better: migrate to kotlinx.serialization or Moshi codegen)
-keep class com.medicaprof.data.legacy.dto.** { *; }
# Keep names of enums deserialized by name
-keepclassmembers enum com.medicaprof.** { public static **[] values(); public static ** valueOf(java.lang.String); }
```

- **Keep rules have a cost:** `-keep class com.example.** { *; }` disables shrinking and
  optimization for whole packages. Be precise. Libraries should ship **consumer rules**
  (`consumerProguardFiles`) so apps don't need to guess.
- **Test release builds** (QA on release-like builds, UI tests on minified builds), because R8
  breakages only appear when minified: `ClassNotFoundException`, `NoSuchMethodError`, broken JSON
  parsing.
- **Mapping file** (`build/outputs/mapping/release/mapping.txt`): upload it to Play Console and
  Crashlytics for readable stack traces (Phase 9). `retrace` deobfuscates stacks locally.
- R8 also gives **startup gains** through optimization and DEX layout with startup profiles.

---

## 7. APK/AAB size

Size affects install conversion (especially on slow networks and storage-constrained devices),
update time and storage complaints.

- **Analyze:** Build → Analyze APK (DEX, resources, native libs, assets). Also the Play Console
  size reports and `bundletool`.
- **App Bundles (AAB):** Play generates **split APKs** per ABI, density and language, so users
  download only what their device needs. Required for new Play apps.
- **Reduce:**
  - R8 + resource shrinking,
  - **WebP/AVIF** for raster images, vectors for icons,
  - remove unused libraries (one analytics SDK, not three),
  - native libs only for needed ABIs (AAB handles splits),
  - avoid bundling big assets (download on demand),
  - `resourceConfigurations` / `localeFilters` to keep only supported languages (EN, AR, FR) and
    drop the dozens of translations from libraries.
- **Dynamic feature modules / Play Feature Delivery:** download rarely used features (video
  consultation SDK?) on demand.

---

## Pitfalls

1. SDK initialization storms in `Application.onCreate`.
2. `runBlocking` on main to read settings at startup.
3. Optimizing TTID while TTFD (real usability) stays slow.
4. Judging performance on debug builds.
5. No baseline profile (losing easy 20–40% gains), or a stale one.
6. Broad `-keep` rules disabling R8 for whole packages.
7. Never testing minified release builds before shipping.
8. Not uploading mapping files.
9. Shipping every library's 80 languages when you support 3.

---

## Interview questions

1. Cold vs warm vs hot start? TTID vs TTFD?
2. What would you look at to speed up cold start?
3. How do baseline profiles work? How much do they help?
4. What's the App Startup library for?
5. What causes jank in Compose apps? How do you find it?
6. What does R8 do? What are keep rules, and what do they cost?
7. How do you reduce APK/AAB size?
8. How do you measure jank in production?

---

## Exercises

1. **Startup before/after.** Measure MedicaProf cold start (TTID + TTFD) with Macrobenchmark. Add a
   baseline profile (startup + doctors scroll + details journeys) and measure again. Write down
   the numbers.
2. **Application.onCreate audit.** List every initialization in both apps' `Application` and
   ContentProviders (merged manifest). Classify each as critical, deferrable or lazy, and defer
   two.
3. **ReportDrawn.** Add `ReportDrawnWhen` to the home screens so TTFD is real.
4. **JankStats.** Add JankStats with UI state annotations to a scroll-heavy screen and log jank in
   debug.
5. **R8 full mode.** On a branch, verify that full mode is enabled and remove broad keep rules.
   Run release-build QA and fix the breakage.
6. **Size.** Analyze the release AAB. Add `localeFilters` for en/ar/fr and convert large PNGs to
   WebP. Report the size change.

---

## Resources (with what you'll learn there)

### Official documentation
- **App startup time**: https://developer.android.com/topic/performance/vitals/launch-time
  - Cold, warm and hot definitions, TTID/TTFD, `reportFullyDrawn`, common startup problems, and
    Play thresholds.
- **App Startup library**: https://developer.android.com/topic/libraries/app-startup
  - Initializers, dependencies, disabling auto-init, and lazy initialization.
- **SplashScreen API**: https://developer.android.com/develop/ui/views/launch/splash-screen
  - Behavior on Android 12+, the compat library, and keeping the splash while loading.
- **Baseline Profiles overview**: https://developer.android.com/topic/performance/baselineprofiles/overview
  - How they work (AOT at install), measured benefits, and library vs app profiles.
- **Create Baseline Profiles**: https://developer.android.com/topic/performance/baselineprofiles/create-baselineprofile
  - The Gradle plugin, generator module, GMD integration, and CI generation.
- **Startup profiles / DEX layout optimization**: https://developer.android.com/topic/performance/baselineprofiles/dex-layout-optimizations
  - How startup profiles improve DEX layout.
- **Measure Baseline Profile impact with Macrobenchmark**: https://developer.android.com/topic/performance/baselineprofiles/measure-baselineprofile
  - Comparing compilation modes correctly.
- **Slow rendering / jank**: https://developer.android.com/topic/performance/vitals/render
  - Frame budgets, identifying jank, and common fixes.
- **JankStats**: https://developer.android.com/topic/performance/jankstats
  - Setup, frame data, state annotations (PerformanceMetricsState), and aggregation.
- **Compose performance best practices**: https://developer.android.com/develop/ui/compose/performance/bestpractices
  - `remember` for expensive work, lazy list keys and content types, deferring state reads,
    `derivedStateOf`, and avoiding backwards writes.
- **Shrink, obfuscate, and optimize your app (R8)**: https://developer.android.com/build/shrink-code
  - R8 configuration, full mode, keep rules, troubleshooting, and resource shrinking.
- **Reduce your app size**: https://developer.android.com/topic/performance/reduce-apk-size
  - APK analysis, resource and code reduction, and app bundles.

### Articles and talks (search by exact title)
- **"Making apps blazing fast with Baseline Profiles"**, Google I/O 2022/2023 talks
  - Live generation and measurement of baseline profiles, with real numbers from Google apps.
- **"Improving app performance with Baseline Profiles"**, *Android Developers Blog*
  - Case studies with startup and frame-time improvements.
- **"Android Vitals: Diving into cold start waters"** series, Pierre-Yves Ricau (blog.p-y.wtf)
  - Exactly what happens during cold start, and how to measure it in production precisely.
- **"R8 optimization: Enum unboxing / Class merging / …"** series, Jake Wharton (jakewharton.com)
  - Deep dives into what R8 actually does to your bytecode, with before/after DEX.
- **"Jetpack Compose: Debugging recomposition"** and **"Compose performance"**, Ben Trengrove,
  *Android Developers* (Medium)
  - Finding and fixing recomposition-driven jank with Layout Inspector and compiler reports.
- **"How we reduced our startup time by 40%"**, various engineering blogs (Lyft, Airbnb, Turo)
  - Real-world startup optimization stories: what worked and what didn't.

---

## Checklist

- [ ] I measured startup before and after a baseline profile
- [ ] I audited and deferred startup initializations
- [ ] I can find and fix Compose jank, and track it with JankStats
- [ ] I can configure R8 with precise keep rules
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
