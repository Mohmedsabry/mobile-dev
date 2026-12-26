# Kotlin Multiplatform (KMP)

> **Status:** ✅ Written in full · **Time:** ~8 hours · **Prerequisites:** Phases 1, 4, 5 (Kotlin, architecture, data layer); a Mac for iOS targets

## Why it matters

KMP lets you **share business logic** (domain, data, networking, persistence, even ViewModels)
between Android, iOS, desktop, web and server, **while keeping native UIs** (or sharing UI with
Compose Multiplatform, file 02). Google officially supports KMP for sharing business logic (2024),
and many Jetpack libraries are now multiplatform. Companies such as Netflix, McDonald's, Cash App,
Philips, Forbes, Duolingo and Google Docs use it in production. For an Android developer, it's the
**cheapest path to iOS impact**: you write Kotlin, and iOS gets tested, shared logic.

**Note:** iOS targets require **macOS with Xcode**. Without a Mac you can still learn KMP with
JVM, Android, desktop and JS/Wasm targets, and use CI (GitHub macOS runners) for iOS builds.

---

## 1. Project structure and the source set hierarchy

```
medicalab-kmp/
├── shared/                         ← the KMP module
│   ├── src/commonMain/kotlin/      ← pure Kotlin shared by all targets (domain, data, ViewModels)
│   ├── src/commonTest/kotlin/      ← tests run on every target
│   ├── src/androidMain/kotlin/     ← Android-specific actuals (Context-based things)
│   ├── src/iosMain/kotlin/         ← shared across iosArm64/iosSimulatorArm64/iosX64
│   ├── src/jvmMain/kotlin/         ← desktop/server
│   └── build.gradle.kts
├── androidApp/                     ← Android app (Compose) depends on :shared
├── iosApp/                         ← Xcode project (SwiftUI) consumes the shared framework
└── settings.gradle.kts
```

```kotlin
// shared/build.gradle.kts
plugins {
    alias(libs.plugins.kotlinMultiplatform)
    alias(libs.plugins.androidKotlinMultiplatformLibrary)     // the newer AGP KMP library plugin (com.android.kotlin.multiplatform.library)
    alias(libs.plugins.kotlinSerialization)
    alias(libs.plugins.ksp)
    alias(libs.plugins.room)
    alias(libs.plugins.skie)                                   // Swift-friendly API (section 4)
}

kotlin {
    androidLibrary {
        namespace = "dev.medicalab.shared"
        compileSdk = 36
        minSdk = 24
    }
    jvm()                                                      // desktop / server sharing
    listOf(iosArm64(), iosSimulatorArm64()).forEach {          // iosX64 only if you still support Intel simulators
        it.binaries.framework {
            baseName = "Shared"
            isStatic = true
        }
    }

    // Default hierarchy template (Kotlin 1.9.20+) creates intermediate source sets automatically:
    // commonMain → (appleMain → iosMain → iosArm64Main/iosSimulatorArm64Main), (jvmMain), (androidMain)

    sourceSets {
        commonMain.dependencies {
            implementation(libs.kotlinx.coroutines.core)
            implementation(libs.kotlinx.serialization.json)
            implementation(libs.kotlinx.datetime)
            implementation(libs.ktor.client.core)
            implementation(libs.ktor.client.content.negotiation)
            implementation(libs.ktor.serialization.kotlinx.json)
            implementation(libs.room.runtime)
            implementation(libs.sqlite.bundled)
            implementation(libs.datastore.preferences)
            implementation(libs.koin.core)
            implementation(libs.androidx.lifecycle.viewmodel)    // multiplatform ViewModel
        }
        commonTest.dependencies {
            implementation(kotlin("test"))
            implementation(libs.kotlinx.coroutines.test)
            implementation(libs.turbine)
            implementation(libs.ktor.client.mock)
        }
        androidMain.dependencies { implementation(libs.ktor.client.okhttp) }
        iosMain.dependencies { implementation(libs.ktor.client.darwin) }
        jvmMain.dependencies { implementation(libs.ktor.client.cio) }
    }
}

dependencies { add("kspAndroid", libs.room.compiler); add("kspIosArm64", libs.room.compiler); add("kspIosSimulatorArm64", libs.room.compiler); add("kspJvm", libs.room.compiler) }
room { schemaDirectory("$projectDir/schemas") }
```

- **Source sets** form a tree. Code in a parent is visible to its children. `iosMain` can use
  Apple APIs (`platform.Foundation.*`) shared by all iOS targets.
- **Targets compile differently:**
  - Android/JVM → JVM bytecode,
  - iOS → **Kotlin/Native** (LLVM → a native framework),
  - web → **Kotlin/JS** or **Kotlin/Wasm**.
- **Create projects** with the **KMP wizard** (kmp.jetbrains.com) or Android Studio's KMP module
  template. **IntelliJ IDEA / Android Studio + the Kotlin Multiplatform plugin** supports running
  iOS apps and debugging Kotlin on iOS (on macOS).

---

## 2. expect/actual vs interfaces

### expect/actual: platform-specific implementations resolved at compile time

```kotlin
// commonMain
expect fun platformName(): String
expect class UuidGenerator() { fun next(): String }

// androidMain
actual fun platformName(): String = "Android ${android.os.Build.VERSION.SDK_INT}"
actual class UuidGenerator actual constructor() { actual fun next(): String = java.util.UUID.randomUUID().toString() }

// iosMain
import platform.Foundation.NSUUID
import platform.UIKit.UIDevice
actual fun platformName(): String = UIDevice.currentDevice.systemName() + " " + UIDevice.currentDevice.systemVersion
actual class UuidGenerator actual constructor() { actual fun next(): String = NSUUID().UUIDString() }
```

(Kotlin has `kotlin.uuid.Uuid` in the standard library, stable since 2.4, and `kotlinx-datetime` for time. Check
the stdlib before writing actuals.)

### Prefer interfaces + DI for most platform services

```kotlin
// commonMain
interface SecureStorage { suspend fun put(key: String, value: String); suspend fun get(key: String): String? }
interface Analytics { fun log(event: String, params: Map<String, Any> = emptyMap()) }

// androidMain: EncryptedFile/Keystore-backed impl;  iosMain: Keychain-backed impl
// Wired by DI per platform:
val androidPlatformModule = module { single<SecureStorage> { AndroidSecureStorage(androidContext()) } }
// iOS: implement the interface in Kotlin (iosMain) OR even in Swift and pass it into Kotlin at startup
```

| Use expect/actual | Use interfaces + DI |
|---|---|
| small, stateless platform functions (`platformName`, a `Dispatchers.IO` equivalent) | services with state or dependencies (storage, analytics, location, biometrics) |
| type aliases to platform types (`expect class AtomicRef`) | anything you want to **fake in tests** |
| constructing platform objects that common code needs (the Room DB builder needs a `Context` on Android and a path on iOS) | implementations that may be written in **Swift** (SDKs only available on iOS) |

Rule: **expect/actual for language-level gaps, interfaces for services.** Kotlin is moving
`expect/actual classes` toward stability, but functions and interfaces remain the simplest tools.

---

## 3. Multiplatform libraries (the KMP stack)

| Concern | Library | Notes |
|---|---|---|
| Async | **kotlinx.coroutines** | Flow, StateFlow. `Dispatchers.IO` is available on Native too |
| Networking | **Ktor client** | engines: OkHttp (Android), Darwin (iOS, uses NSURLSession), CIO/Java (JVM), JS |
| Serialization | **kotlinx.serialization** | JSON, CBOR, protobuf |
| Date/time | **kotlinx-datetime** | `Instant`, `LocalDateTime`, `TimeZone` (time-zone-correct appointments everywhere) |
| Database | **Room KMP** (2.7+) or **SQLDelight** | Room: the familiar API on Android/iOS/JVM with the bundled SQLite driver. SQLDelight: SQL-first, generates type-safe Kotlin from `.sq` files, very mature on KMP |
| Key-value | **DataStore KMP** (Preferences/Typed), multiplatform-settings | |
| DI | **Koin** (most common in KMP), kotlin-inject, Metro, manual | Hilt/Dagger are JVM-only |
| ViewModel | **androidx.lifecycle ViewModel KMP** (2.8+), or KMP-ObservableViewModel / KMM-ViewModel | shared presentation logic |
| Navigation (shared UI) | Navigation Compose KMP, Voyager, Decompose | file 02 |
| Logging | Kermit (Touchlab), Napier | |
| Images (shared UI) | Coil 3 (multiplatform) | |
| Testing | kotlin.test, kotlinx-coroutines-test, Turbine, Ktor MockEngine, Mokkery (mocking) | MockK is JVM-only |
| Paging | AndroidX Paging common (multiplatform artifacts) | |
| Resources | Compose Multiplatform resources, moko-resources | file 02 |

**Room KMP setup (common DB builder):**

```kotlin
// commonMain
@Database(entities = [AppointmentEntity::class, DoctorEntity::class], version = 1)
@ConstructedBy(AppDatabaseConstructor::class)
abstract class AppDatabase : RoomDatabase() { abstract fun appointmentDao(): AppointmentDao }
@Suppress("NO_ACTUAL_FOR_EXPECT") expect object AppDatabaseConstructor : RoomDatabaseConstructor<AppDatabase>

fun createDatabase(builder: RoomDatabase.Builder<AppDatabase>): AppDatabase =
    builder.setDriver(BundledSQLiteDriver()).setQueryCoroutineContext(Dispatchers.IO).build()

// androidMain
fun androidDbBuilder(ctx: Context) = Room.databaseBuilder<AppDatabase>(ctx, ctx.getDatabasePath("medicalab.db").absolutePath)
// iosMain
fun iosDbBuilder(): RoomDatabase.Builder<AppDatabase> {
    val dir = NSFileManager.defaultManager.URLForDirectory(NSDocumentDirectory, NSUserDomainMask, null, true, null)!!.path
    return Room.databaseBuilder<AppDatabase>(name = "$dir/medicalab.db")
}
```

**What to share (typical order of adoption):**
1. Models + networking + serialization (lowest risk).
2. Domain logic and validation (slot rules, price calculation, time-zone handling).
3. Repositories + local DB + sync.
4. ViewModels / presenters.
5. (Optional) UI with Compose Multiplatform.

**Keep native:** platform integrations (notifications UI, widgets, App Intents, HealthKit/Health
Connect specifics) and the UI, if the team wants a fully native look.

---

## 4. Sharing ViewModels and state with iOS

### A shared ViewModel

```kotlin
// commonMain
class AppointmentsViewModel(private val repo: AppointmentRepository) : ViewModel() {
    private val _state = MutableStateFlow<AppointmentsUiState>(AppointmentsUiState.Loading)
    val state: StateFlow<AppointmentsUiState> = _state.asStateFlow()

    init { viewModelScope.launch { repo.observeUpcoming().collect { _state.value = AppointmentsUiState.Content(it) } } }
    fun cancel(id: String) = viewModelScope.launch { repo.cancel(id) }
}

sealed interface AppointmentsUiState {
    data object Loading : AppointmentsUiState
    data class Content(val items: List<Appointment>) : AppointmentsUiState
    data class Error(val message: String) : AppointmentsUiState
}
```

### The Swift interop problem
Kotlin/Native exports to **Objective-C headers**, which Swift then imports. Without help:
- `suspend fun` becomes a completion-handler callback (or a Swift `async` function, with
  limitations), with no cancellation propagation,
- `Flow<T>` becomes an opaque `Kotlinx_coroutines_coreFlow` with no easy iteration,
- **sealed classes become plain class hierarchies** (no exhaustive `switch`),
- generics are partially lost (ObjC generics only on classes, not functions),
- default arguments are lost (Swift must pass all parameters),
- enums become classes.

### Solutions
- **SKIE (Touchlab)**, a compiler plugin that generates Swift-friendly wrappers:
  - `Flow` → Swift `AsyncSequence` (`for await state in viewModel.state`),
  - `suspend` → Swift `async` with **two-way cancellation**,
  - sealed classes → Swift enums with exhaustive `switch` (`onEnum(of:)`),
  - Kotlin enums → Swift enums,
  - default arguments supported.
- **KMP-NativeCoroutines (Rick Clephas):** an alternative that exposes Flows and suspend functions
  as Combine publishers, RxSwift, or async/await via annotations (`@NativeCoroutines`).
- **Swift Export (JetBrains):** **direct Kotlin → Swift export** (no ObjC layer). Alpha in
  Kotlin 2.4 and **Beta since Kotlin 2.5** (December 2026). The long-term official solution.

```swift
// SwiftUI consuming the shared ViewModel with SKIE
import SwiftUI
import Shared

@MainActor
final class AppointmentsObservable: ObservableObject {
    private let vm: AppointmentsViewModel = KoinHelper.shared.appointmentsViewModel()
    @Published var state: AppointmentsUiState = AppointmentsUiStateLoading()

    func observe() async {
        for await s in vm.state { self.state = s }           // Flow → AsyncSequence (SKIE)
    }
    deinit { vm.clear() }                                     // ViewModel.onCleared → cancel viewModelScope (expose a clear() helper)
}

struct AppointmentsView: View {
    @StateObject private var model = AppointmentsObservable()
    var body: some View {
        Group {
            switch onEnum(of: model.state) {                  // exhaustive switch over sealed interface (SKIE)
            case .loading: ProgressView()
            case .content(let c): List(c.items, id: \.id) { Text($0.doctorName) }
            case .error(let e): Text(e.message)
            }
        }
        .task { await model.observe() }                        // cancelled automatically when view disappears
    }
}
```

**API design tips for Swift consumers:**
- Expose **small, Swift-friendly facades** from the shared module (not your whole internal API).
- Avoid deep generics in public APIs. Prefer concrete types.
- Use `@ObjCName`, `@HiddenFromObjC`, `@ShouldRefineInSwift` to shape the exported API.
- Provide factory or DI helpers so Swift doesn't call Koin directly.

---

## 5. The Kotlin/Native memory model and interop

### The new memory manager (default since Kotlin 1.7.20)
- The old "strict" model (frozen objects, `InvalidMutabilityException`) is **gone**. Objects can
  be shared across threads freely, just like on the JVM. **The usual concurrency rules apply** (use
  `Mutex`, atomics, confinement: Phase 10, file 04).
- **A tracing GC** (concurrent mark, with Swift/ObjC objects reference-counted at the boundary).
  Watch for:
  - **retain cycles across the boundary** (a Swift closure capturing `self`, held by a Kotlin
    object that is held by Swift): use `[weak self]` in Swift,
  - big temporary allocations in tight loops (GC pressure on iOS),
  - `autoreleasepool { }` when calling ObjC APIs in loops.
- `Dispatchers.Main` on iOS maps to the main queue. Make sure UI updates from Flow collection
  happen on the main actor in Swift (`@MainActor`).

### Interop with Apple frameworks
- Kotlin can call **Objective-C APIs** directly via cinterop (all of `platform.Foundation`,
  `platform.UIKit`, `platform.CoreLocation`…), plus C libraries via `.def` files.
- **Pure Swift APIs** (without `@objc`) **aren't callable** from Kotlin directly. Wrap them in an
  `@objc` Swift class, or define a Kotlin interface and implement it in Swift (pass the
  implementation in at startup):

```kotlin
// commonMain
interface BiometricAuthenticator { suspend fun authenticate(reason: String): Boolean }
// Swift implements it:
// class IosBiometricAuthenticator: BiometricAuthenticator { func authenticate(reason: String) async throws -> KotlinBoolean { … LAContext … } }
// and passes it into Koin at app start.
```

- **CocoaPods / SPM dependencies in Kotlin code:** the Kotlin CocoaPods Gradle plugin can import
  pods into `iosMain`. SPM import support for Kotlin is newer: check current docs.

---

## 6. Publishing and consuming shared modules

### Integration options for the iOS app
| Option | How | When |
|---|---|---|
| **Direct integration (embedAndSign)** | an Xcode build phase runs `./gradlew :shared:embedAndSignAppleFrameworkForXcode` | monorepo, the iOS dev can run Gradle. The default from the wizard |
| **CocoaPods plugin** | the Kotlin CocoaPods plugin generates a podspec. `pod install` | teams already on CocoaPods (CocoaPods is in maintenance mode; prefer SPM for new projects) |
| **XCFramework + Swift Package** | build an XCFramework (`assembleSharedXCFramework`), publish a zip + `Package.swift` (a binary target) to a git repo or artifact store. iOS devs add it via SPM | **separate repos/teams**: iOS devs don't need the Kotlin toolchain. Tools: **KMMBridge** (Touchlab) automates this |

### Android, JVM and other Kotlin consumers
- Publish to Maven (`maven-publish`): Gradle module metadata lets consumers resolve the right
  variant per platform automatically. You already know the mavenLocal flow from `newdesign`
  (Phase 9, file 01).

### Versioning and team workflow
- Semantic versioning of the shared module. A changelog.
- **Binary compatibility** for published Kotlin APIs (the Binary Compatibility Validator plugin).
  Remember the `newdesign` Material3 lesson.
- CI builds all targets (macOS runners for iOS) and runs `commonTest` on JVM + iOS simulator
  (`iosSimulatorArm64Test`).
- **Team adoption:** start with **one feature's** logic shared (e.g., slot computation + booking
  repository), measure, and **involve iOS engineers early** (API design, code review, debugging
  setup). KMP fails socially more often than technically.

---

## Pitfalls

1. Sharing too much too fast (UI + everything) without iOS team buy-in.
2. Leaking JVM-only libraries into `commonMain` (MockK, Hilt, java.time: use kotlinx-datetime).
3. Exposing raw Flows, suspend functions and sealed classes to Swift without SKIE or
   NativeCoroutines.
4. Not cancelling shared ViewModel scopes from iOS (leaks).
5. Retain cycles between Swift closures and Kotlin objects.
6. Assuming iOS builds work because Android builds do (CI must build iOS).
7. Huge exported APIs (slow builds, bloated headers). Export small facades.
8. Ignoring the debugging experience for iOS developers.

---

## Interview questions

1. What can and can't be shared with KMP? How does it differ from Flutter or React Native?
2. Explain the source set hierarchy and the default hierarchy template.
3. expect/actual vs interfaces + DI: when do you use each?
4. Which libraries form a typical KMP stack (network, DB, DI, serialization, time)?
5. How do you expose Flow and suspend functions nicely to Swift?
6. What changed with the new Kotlin/Native memory manager?
7. How do iOS developers consume a KMP module in separate-repo setups?
8. How would you introduce KMP into an existing Android + iOS team?

---

## Exercises

1. **Shared domain + data.** Move MedicaLab's domain models, slot computation (time-zone aware
   with kotlinx-datetime), Ktor API client, and Room KMP database + repository into `shared`. The
   Android app uses it via Koin.
2. **Common tests.** Write `commonTest` tests for slot computation (including DST cases) and the
   repository (Ktor `MockEngine` + an in-memory Room DB). Run them on JVM and the iOS simulator
   (`./gradlew :shared:allTests`), locally or on a macOS CI runner.
3. **Flow to Swift.** Add SKIE, expose `AppointmentsViewModel.state` to a minimal SwiftUI screen,
   use an exhaustive `switch` over the sealed state, and verify cancellation when the view
   disappears.
4. **Platform service.** Implement `SecureStorage` with Android Keystore + EncryptedFile and iOS
   Keychain (or a Swift implementation passed into Kotlin).

---

## Resources (with what you'll learn there)

### Official documentation
- **Kotlin Multiplatform docs**: https://kotlinlang.org/docs/multiplatform.html
  - Concepts, project structure, hierarchy template, expect/actual, and publishing.
- **Get started with KMP** (JetBrains): https://www.jetbrains.com/help/kotlin-multiplatform-dev/get-started.html
  - The wizard, IDE setup, the first shared app, and adding dependencies.
- **Android: Kotlin Multiplatform**: https://developer.android.com/kotlin/multiplatform
  - Google's KMP guidance, which Jetpack libraries support KMP, and the AGP KMP library plugin.
- **Room KMP setup**: https://developer.android.com/kotlin/multiplatform/room
  - Database construction per platform, bundled SQLite driver, and limitations.
- **Kotlin/Native: iOS integration and memory management**: https://kotlinlang.org/docs/native-memory-manager.html and https://kotlinlang.org/docs/native-objc-interop.html
  - The new memory manager, GC tuning, and Objective-C/Swift interop rules and mappings.
- **Swift export**: https://kotlinlang.org/docs/native-swift-export.html
  - Status and usage of direct Kotlin → Swift export.
- **SKIE**: https://skie.touchlab.co/ and **KMP-NativeCoroutines**: https://github.com/rickclephas/KMP-NativeCoroutines
  - Swift-friendly Flows, suspend functions, sealed classes and enums.
- **KMP samples and klibs**: https://github.com/Kotlin/kmp-production-sample, https://klibs.io/
  - Production-style samples, and a searchable catalog of multiplatform libraries.

### Books and courses
- **Kotlin Multiplatform by Tutorials, 2nd ed.** (Kodeco)
  - Building a shared app step by step: networking, persistence, DI, testing, and iOS/desktop
    integration.
- **Touchlab's KMP guides and "KMP for teams"**: https://touchlab.co/kmp-teams-intro
  - Adoption strategies, iOS developer experience, and repository structure decisions.
- **Philipp Lackner's KMP courses** (YouTube / pl-coding)
  - Practical shared ViewModels and Compose Multiplatform projects.

### Articles and talks (search by exact title)
- **"Kotlin Multiplatform is stable and production-ready"** (JetBrains blog, Nov 2023) and **"Android support for Kotlin Multiplatform"** (Google I/O 2024)
  - Stability guarantees and Google's official backing.
- **"Netflix Android and iOS Studio Apps — now powered by Kotlin Multiplatform"**, Netflix Tech Blog (2020)
  - Sharing logic for offline-first production apps.
- **"How Cash App shares code with KMP"** / talks by Jesse Wilson and Jake Wharton (Square)
  - Real large-scale KMP practice (and SQLDelight's origin).
- **"KotlinConf: Swift export"** and **"KMP in production"** talks (YouTube: Kotlin by JetBrains channel)
  - Current interop and production lessons.

---

## Checklist

- [ ] I understand source sets, targets and expect/actual vs interfaces
- [ ] MedicaLab's domain and data layers are shared and used by Android
- [ ] Common tests run on JVM and iOS
- [ ] A Flow is consumed idiomatically from Swift (SKIE)
- [ ] I can explain integration options for iOS teams

## My notes

_Write your 5-line summary here after finishing the file._
