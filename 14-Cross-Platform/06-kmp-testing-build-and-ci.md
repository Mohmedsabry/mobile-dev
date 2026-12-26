# KMP Testing, Build Performance and CI

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01 and 05, Phase 6 (testing), Phase 9 files 01 (Gradle) and 02 (CI/CD)

## Why it matters

The promise of KMP is "write and **test** once". That only works if:
- your tests live in `commonTest` and run on **every** target (the JVM, Android **and** iOS behave
  differently in subtle ways: threading, dates, number formatting, memory),
- builds stay fast enough that the team doesn't hate them (Kotlin/Native compilation is slow),
- CI handles macOS runners, Xcode versions and caching without costing a fortune.

Teams that skip this end up with "shared" code that's only tested on the JVM and breaks on iOS, and
20-minute builds. This file shows the setup that avoids both.

---

## 1. Test source sets

```
shared/src/
  commonMain/      production code
  commonTest/      most tests: run on every target
  androidMain/     Android actuals           androidUnitTest/ (or androidHostTest)   JVM tests with Android specifics
  iosMain/         iOS actuals               iosTest/                                 tests needing Apple APIs
  jvmMain/ (optional desktop/server target)  jvmTest/
```

```kotlin
// shared/build.gradle.kts
kotlin {
    androidTarget()          // or the newer AGP KMP library plugin's androidLibrary { } block
    iosArm64(); iosSimulatorArm64()
    jvm()                    // optional, but jvmTest is the FASTEST way to run commonTest locally

    sourceSets {
        commonTest.dependencies {
            implementation(kotlin("test"))
            implementation(libs.kotlinx.coroutines.test)
            implementation(libs.turbine)
            implementation(libs.ktor.client.mock)
        }
    }
}
```

**Running tests:**

```bash
./gradlew :shared:jvmTest                      # fastest feedback loop for common logic
./gradlew :shared:testDebugUnitTest            # Android host tests
./gradlew :shared:iosSimulatorArm64Test        # runs commonTest + iosTest on an iOS simulator (macOS only)
./gradlew :shared:allTests                     # everything available on this machine, with an aggregated report
```

- Adding a `jvm()` target just for fast tests is a common trick, if your dependencies support JVM.
- **iOS tests matter:** run them in CI at least on every PR to `main`. Differences you'll catch:
  - date and time zone handling,
  - string formatting and number parsing,
  - regular expressions,
  - code paths that use `expect`/`actual`,
  - concurrency (Kotlin/Native GC, `Dispatchers.Main` availability).

---

## 2. Writing common tests

### Test framework and assertions
- **`kotlin.test`** (`@Test`, `assertEquals`, `assertFailsWith`) works everywhere.
- **Kotest** (assertions or the full framework) supports KMP if you prefer its style.
- **JUnit-only tools** (JUnit 5 extensions, MockK, Robolectric) work only in Android/JVM tests.

### Coroutines and Flows

```kotlin
class AppointmentRepositoryTest {
    private val clock = FakeClock(Instant.parse("2026-12-21T08:00:00Z"))
    private val dao = FakeAppointmentDao()
    private val api = AppointmentsApi(mockClient(
        "/clinics/c1/appointments" to """[{"id":"a1","starts_at":"2026-12-21T09:00:00Z","status":"booked",
            "patient":{"id":"p1","name":"Test"}}]"""
    ))
    private val repo = AppointmentRepository(api, dao, FakeOutboxDao(), clock)

    @Test
    fun refresh_storesRemoteAppointments_andEmitsThem() = runTest {
        repo.observeToday("c1").test {                       // Turbine (multiplatform)
            assertEquals(emptyList(), awaitItem())
            assertTrue(repo.refresh("c1").isSuccess)
            assertEquals(listOf("a1"), awaitItem().map { it.id })
            cancelAndIgnoreRemainingEvents()
        }
    }

    @Test
    fun unknownStatus_fromServer_doesNotCrash() = runTest { /* status "no_show_v2" → UNKNOWN */ }
}

// Ktor MockEngine helper in commonTest
fun mockClient(vararg routes: Pair<String, String>) = HttpClient(MockEngine { request ->
    val body = routes.toMap()[request.url.encodedPath] ?: return@MockEngine respondError(HttpStatusCode.NotFound)
    respond(body, HttpStatusCode.OK, headersOf(HttpHeaders.ContentType, "application/json"))
}) { install(ContentNegotiation) { json(Json { ignoreUnknownKeys = true }) } }
```

- Use `runTest` with injected dispatchers and `StandardTestDispatcher` / `advanceUntilIdle()` (Phase 6
  file 03).
- `Dispatchers.Main` in common tests: set it with `Dispatchers.setMain(testDispatcher)` (works on
  JVM/Android and Native with kotlinx-coroutines-test), and reset it after each test.

### Fakes over mocks
- MockK is JVM-only. In common code, **hand-written fakes** (`FakeAppointmentDao` backed by a
  `MutableStateFlow`) are simple, fast and work on every target. This is the same advice as Phase 6
  file 02.
- **Mokkery** (a compiler-plugin-based KMP mocking library) exists if you really need mocks.
- **Room KMP in tests:** use an in-memory database with the bundled driver in platform test source
  sets (or behind an `expect fun testDatabase()`) for DAO and migration tests.

### Contract tests for `expect`/`actual`
For platform implementations (`SecureStore`, `SyncScheduler`, formatting), write **one abstract test
class in `commonTest`**, and run it against each platform's implementation:

```kotlin
// commonTest
abstract class SecureStoreContract {
    abstract fun createStore(): SecureStore
    @Test fun putThenGet_returnsValue() = runTest { val s = createStore(); s.put("k", "v"); assertEquals("v", s.get("k")) }
    @Test fun remove_deletesValue() = runTest { val s = createStore(); s.put("k", "v"); s.remove("k"); assertNull(s.get("k")) }
}
// iosTest:          class IosSecureStoreTest : SecureStoreContract() { override fun createStore() = KeychainSecureStore("test") }
// androidUnitTest / androidInstrumentedTest: class AndroidSecureStoreTest : SecureStoreContract() { … }
```

### UI tests (Compose Multiplatform)
- The Compose UI testing APIs have multiplatform versions (`runComposeUiTest { }`) that run on the
  JVM/desktop, and with growing support on other targets.
- **Screenshot tests:** **Roborazzi** supports Compose Multiplatform (desktop and, experimentally,
  iOS) in addition to Android. Paparazzi is Android-only. Keep the Android screenshot tests from
  Phase 6 file 05, and add desktop/iOS snapshots for shared UI if you use CMP.
- The **iOS native UI** (SwiftUI) is tested with XCTest / XCUITest by the iOS team, consuming the
  shared framework.

---

## 3. Build setup that scales

- **Default hierarchy template:** with the standard targets, Kotlin creates intermediate source sets
  (`iosMain`, `appleMain`, `nativeMain`) automatically. Don't hand-wire `dependsOn` unless you need a
  custom hierarchy.
- **Convention plugins** (Phase 9 file 01) for KMP modules: targets, compiler options, test
  dependencies and the Android config in one place, applied with
  `plugins { id("medica.kmp.library") }`.
- **Targets:** drop `iosX64` (Intel simulators) unless someone on the team still uses an Intel Mac.
  Each target is a full extra compilation.
- **The AGP KMP library plugin** (`com.android.kotlin.multiplatform.library`) is the newer, leaner way
  to add an Android target to a KMP module (single variant, faster configuration). Check its status
  and migration notes for your AGP version.
- **Module structure:** several focused shared modules (`:shared:network`, `:shared:data`,
  `:shared:feature-booking`) plus **one umbrella module** that the iOS app consumes as **a single
  framework**. Several separate frameworks in one iOS app duplicate the Kotlin runtime and break
  type sharing.
- **Kotlin version alignment:** KMP libraries are compiled against specific Kotlin versions. A KLib
  built by a newer compiler may not work with an older one. Upgrade Kotlin, Compose, Ktor,
  coroutines and serialization together (a version catalog + Renovate, Phase 8 file 08).

---

## 4. Build performance (especially Kotlin/Native)

Kotlin/Native compilation and linking are the slowest parts of a KMP build.

| Technique | Effect |
|---|---|
| Run **`jvmTest`** locally for logic; run iOS tests in CI or before pushing | fast feedback loop |
| Xcode builds use `embedAndSignAppleFrameworkForXcode`, which builds **only the current architecture and configuration** | avoids building all targets |
| Use **debug** frameworks during development; release (optimized) frameworks only for release builds | release linking is much slower |
| Gradle **configuration cache** and **build cache** (local + remote) | skips unchanged work (Phase 9 file 01) |
| Keep **`~/.konan`** (Kotlin/Native toolchain and caches) between CI runs | avoids re-downloading and re-building native dependencies |
| Native compiler caches (the default for debug builds) and incremental native compilation (where supported) | faster rebuilds |
| Fewer, coarser modules exported to iOS; fewer Objective-C headers (mark internal APIs `internal`, use `@HiddenFromObjC`) | faster linking and smaller headers |
| Enough RAM for the Gradle daemon and Kotlin daemon (`org.gradle.jvmargs`, `kotlin.daemon.jvmargs`) | avoids GC thrashing in builds |

- Measure with **Gradle build scans** (`--scan`) and look at the native link tasks.
- Binary size: the Kotlin/Native runtime adds a few MB to the iOS app. Check the release framework
  size, and strip unused code (dead code elimination is on for release builds).

---

## 5. CI for KMP

```yaml
# .github/workflows/kmp.yml (simplified)
jobs:
  common-and-android:                       # cheap Linux runner
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@<sha>
      - uses: actions/setup-java@<sha>
        with: { distribution: temurin, java-version: 21 }
      - uses: gradle/actions/setup-gradle@<sha>      # Gradle caching + configuration cache support
      - run: ./gradlew :shared:jvmTest :shared:testDebugUnitTest :androidApp:assembleDebug lint detekt

  ios:                                       # expensive macOS runner: only what needs macOS
    runs-on: macos-15
    needs: common-and-android
    steps:
      - uses: actions/checkout@<sha>
      - uses: actions/setup-java@<sha>
        with: { distribution: temurin, java-version: 21 }
      - uses: maxim-lobanov/setup-xcode@<sha>
        with: { xcode-version: '16.4' }      # pin Xcode: a new default Xcode can break builds
      - uses: actions/cache@<sha>
        with: { path: ~/.konan, key: konan-${{ runner.os }}-${{ hashFiles('gradle/libs.versions.toml') }} }
      - uses: gradle/actions/setup-gradle@<sha>
      - run: ./gradlew :shared:iosSimulatorArm64Test
      - run: xcodebuild -project iosApp/iosApp.xcodeproj -scheme iosApp -sdk iphonesimulator \
               -destination 'platform=iOS Simulator,name=iPhone 16' build
```

- **macOS runners cost much more** than Linux on hosted CI (on GitHub-hosted runners for private
  repositories, macOS minutes count about 10× Linux minutes). Run everything you can on Linux, and use
  macOS only for iOS tests, framework builds and the Xcode build.
- **Pin Xcode and the Kotlin version** together. Each Kotlin release supports specific Xcode
  versions. Check the compatibility table before upgrading Xcode.
- **Path filters:** skip the iOS job when only Android-only files changed. Run it nightly on `main` anyway.
- **Release pipeline:** build the release XCFramework (or SPM package) on tags, upload dSYMs, and
  publish (file 04, Phase 9 file 05).

---

## 6. Code quality and tooling

- **ktlint / detekt** work on KMP source sets. Run them on Linux CI.
- **Coverage:** **Kover** covers JVM and Android targets. Native coverage tooling is limited, so
  measure common code coverage through the JVM/Android test runs.
- **IDE:**
  - Android Studio / IntelliJ with the **Kotlin Multiplatform plugin** can run iOS apps, debug
    shared code, and navigate between Swift and Kotlin (check the current feature set).
  - In Xcode, Touchlab's **xcode-kotlin** plugin adds Kotlin debugging and syntax highlighting.
- **Crash reporting:** CrashKiOS + Crashlytics/Bugsnag for readable Kotlin stack traces on iOS (Phase
  16 file 07).
- **API surface for Swift:** use SKIE, review the generated Swift API in PRs (the iOS team owns
  that review), and hide internals with `internal` / `@HiddenFromObjC`.

---

## Pitfalls

- Shared code tested only on the JVM, never on iOS.
- MockK and JUnit-only tools in `commonTest` (they don't compile there).
- Not resetting `Dispatchers.Main` between tests.
- Exporting several frameworks to one iOS app.
- Building `iosX64` and release frameworks on every local build.
- Running everything on macOS CI runners (slow and expensive), or not caching `~/.konan`.
- Unpinned Xcode versions breaking CI overnight.
- Upgrading Kotlin without checking library and Xcode compatibility.

---

## Interview questions

1. How are KMP test source sets organized, and where do most tests live?
2. Why run tests on iOS when they already pass on the JVM?
3. How do you test `expect`/`actual` implementations consistently?
4. Why prefer fakes over mocks in common code?
5. How do you speed up Kotlin/Native builds locally and in CI?
6. Why should the iOS app consume a single umbrella framework?
7. How would you design a cost-effective CI pipeline for a KMP project?

---

## Exercises

1. **Common tests.** Move the repository and use case tests for one feature into `commonTest`, with
   fakes, `runTest`, Turbine and Ktor `MockEngine`. Run them on JVM, Android and the iOS simulator.
2. **Contract test.** Write `SecureStoreContract` and run it against the Android and iOS
   implementations.
3. **Build speed.** Record build scans of an iOS debug build before and after: dropping `iosX64`,
   enabling the configuration cache, and caching. Write down the times.
4. **CI pipeline.** Implement the two-job workflow (Linux + macOS) with Xcode pinning, a `~/.konan`
   cache and path filters. Measure the cost per PR.
5. **Convention plugin.** Create `medica.kmp.library` that configures targets, test dependencies and
   compiler options for all shared modules.

---

## Resources (with what you'll learn there)

### Official documentation
- **Kotlin Multiplatform: Test your multiplatform app**: https://kotlinlang.org/docs/multiplatform/multiplatform-run-tests.html
  - Test source sets, running tests per target, and `kotlin.test`.
- **Hierarchical project structure / default hierarchy template**: https://kotlinlang.org/docs/multiplatform/multiplatform-hierarchy.html
  - How intermediate source sets are created and when to customize them.
- **Kotlin/Native: Improving compilation time**: https://kotlinlang.org/docs/native-improving-compilation-time.html
  - Official tips: caches, daemons, targets, and Gradle settings.
- **Kotlin Multiplatform compatibility guide (Kotlin, Xcode and Gradle versions)**: https://kotlinlang.org/docs/multiplatform/multiplatform-compatibility-guide.html
  - Which tool versions work together.
- **Set up an Android target with the AGP KMP library plugin**: https://developer.android.com/kotlin/multiplatform/plugin
  - The newer Android plugin for KMP modules and how to migrate.
- **kotlinx-coroutines-test**: https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/
  - `runTest`, test dispatchers, and `setMain` on all platforms.
- **Ktor client testing (MockEngine)**: https://ktor.io/docs/client-testing.html
  - Mocking HTTP responses in common tests.
- **Turbine**: https://github.com/cashapp/turbine
  - Testing Flows on every KMP target.
- **Compose Multiplatform UI testing**: https://kotlinlang.org/docs/multiplatform/compose-test.html
  - `runComposeUiTest` and multiplatform UI tests.
- **Roborazzi (multiplatform support)**: https://github.com/takahirom/roborazzi
  - Screenshot testing for Android, desktop and iOS Compose.
- **GitHub Actions: macOS runners and billing multipliers**: https://docs.github.com/en/billing/managing-billing-for-your-products/managing-billing-for-github-actions/about-billing-for-github-actions
  - Why macOS minutes cost more, and how to budget.

### Articles and tools (search by exact title)
- **"Mokkery"**: https://mokkery.dev/
  - Mocking for Kotlin Multiplatform via a compiler plugin.
- **"Kover"**: https://github.com/Kotlin/kotlinx-kover
  - Code coverage for Kotlin (JVM/Android targets).
- **"xcode-kotlin"** (Touchlab): https://github.com/touchlab/xcode-kotlin
  - Debugging Kotlin code in Xcode.
- **"KMP build performance"** / **"Speeding up Kotlin/Native builds"** (Touchlab blog and KotlinConf talks; search by title)
  - Real-world measurements and fixes for slow KMP builds.
- **"Now in Android"–style KMP convention plugins** (look at Kotlin's `kotlinconf-app` and community templates' `build-logic`)
  - Examples of convention plugins for multiplatform modules.

---

## Checklist

- [ ] Most of my tests live in `commonTest` and run on JVM, Android and iOS
- [ ] I use fakes, `runTest`, Turbine and MockEngine in common tests, and contract tests for actuals
- [ ] My build uses the default hierarchy, convention plugins, one umbrella framework, and only needed targets
- [ ] My builds are measured and optimized (caches, debug frameworks, `~/.konan`)
- [ ] My CI splits Linux and macOS work, pins Xcode, and caches effectively

## My notes

_Write your 5-line summary here after finishing the file._
