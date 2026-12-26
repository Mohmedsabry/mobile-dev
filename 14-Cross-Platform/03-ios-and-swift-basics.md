# iOS and Swift Basics for Android Developers

> **Status:** ✅ Written in full · **Time:** ~8 hours · **Prerequisites:** Phase 1 (Kotlin), Phase 3 (Compose); a Mac with Xcode for practice

## Why it matters

Even as an Android specialist, you'll:
- review iOS code in KMP projects,
- design features for both platforms,
- debug cross-platform issues,
- work with iOS colleagues daily.

Senior mobile engineers are expected to understand **both platforms' constraints**. Swift and
SwiftUI are close relatives of Kotlin and Compose. This file maps what you know onto iOS, so you
learn the differences, not everything from zero.

---

## 1. Swift for Kotlin developers

### Syntax map
| Kotlin | Swift |
|---|---|
| `val x = 1` / `var y = 2` | `let x = 1` / `var y = 2` |
| `fun greet(name: String): String` | `func greet(name: String) -> String` |
| `greet("Sara")` | `greet(name: "Sara")` (**argument labels** by default; `_` to omit: `func greet(_ name: String)`) |
| `String?`, `?.`, `?:`, `!!` | `String?`, `?.`, `??`, `!` |
| `x?.let { … }` | `if let x { … }` / `guard let x else { return }` |
| `when (x) { … }` | `switch x { case …: }` (exhaustive, no fallthrough, pattern matching) |
| `data class` | `struct` (value type, auto memberwise init) + `Equatable`/`Hashable`/`Codable` conformances |
| `sealed interface` / `sealed class` | `enum` with **associated values** |
| `interface` | `protocol` |
| extension functions | `extension` (can add methods, computed properties, **protocol conformances**) |
| lambdas `{ x -> x * 2 }` | closures `{ x in x * 2 }` / `{ $0 * 2 }` |
| `suspend fun` + coroutines | `async func` + `await` (Swift Concurrency) |
| `CoroutineScope` / structured concurrency | `Task`, `TaskGroup`, `async let` (also structured) |
| `Flow<T>` | `AsyncSequence` / `AsyncStream<T>`. Combine `Publisher` (older) |
| `Mutex` / confinement | **`actor`** (built-in isolation) / `@MainActor` |
| `object` (singleton) | `static let shared = …` |
| `companion object` | `static` members |
| `typealias` | `typealias` |
| generics `<T : Comparable<T>>` | generics `<T: Comparable>` + `where` clauses, `some`/`any` for opaque/existential types |
| `Result<T>` / exceptions | `throws` / `try` / `do-catch` (typed throws in Swift 6), `Result<Success, Failure>` |

### Optionals

```swift
var nickname: String? = nil
let display = nickname ?? "Guest"                       // Elvis
if let nickname { print("Hi \(nickname)") }             // shorthand unwrap (Swift 5.7+)
guard let user = session.user else { return }           // early exit; `user` is non-optional afterwards
let count = user.appointments?.count ?? 0               // optional chaining
let forced = nickname!                                  // crash if nil (like !!) — avoid
```

### Structs vs classes (the big conceptual difference)
- **`struct`** is a **value type**, **copied** on assignment (copy-on-write for collections). It's
  immutable when declared with `let`, and mutating methods need the `mutating` keyword. **Swift
  prefers structs** (models, SwiftUI views, state).
- **`class`** is a **reference type** (shared, identity `===`), with inheritance. It's needed for
  shared mutable state, ObjC interop, and `ObservableObject`.
- **Memory:** classes use **ARC (Automatic Reference Counting)**, not a tracing GC. Objects are
  freed when the count reaches zero. **Reference cycles leak**: break them with `weak` (optional,
  auto-nil) or `unowned`.

```swift
final class AppointmentsViewModel {
    var onUpdate: (() -> Void)?
    func start() {
        api.load { [weak self] result in          // capture list: avoid self ↔ closure cycle
            guard let self else { return }
            self.items = result
            self.onUpdate?()
        }
    }
}
```

### Protocols and extensions (protocol-oriented programming)

```swift
protocol AppointmentRepository {
    func upcoming() async throws -> [Appointment]
    func cancel(id: String) async throws
}

extension Appointment {                                    // add behavior to existing types
    var isToday: Bool { Calendar.current.isDateInToday(startsAt) }
}

extension AppointmentRepository {                          // default implementations (like interface default methods)
    func hasUpcoming() async -> Bool { (try? await upcoming().isEmpty == false) ?? false }
}
```

### Enums with associated values (sealed classes)

```swift
enum UiState<T> {
    case loading
    case content(T)
    case error(message: String)
}

switch state {
case .loading: ProgressView()
case .content(let items): AppointmentList(items: items)
case .error(let message): ErrorView(message: message)
}
```

### Codable (kotlinx.serialization equivalent)

```swift
struct Appointment: Codable, Identifiable, Hashable {
    let id: String
    let doctorName: String
    let startsAt: Date
    enum CodingKeys: String, CodingKey { case id, doctorName = "doctor_name", startsAt = "starts_at" }
}
let decoder = JSONDecoder(); decoder.dateDecodingStrategy = .iso8601
let items = try decoder.decode([Appointment].self, from: data)
```

### Swift Concurrency: async/await and actors

```swift
func loadDashboard() async throws -> Dashboard {
    async let appts = repo.upcoming()                        // run concurrently (structured)
    async let doctors = repo.favoriteDoctors()
    return try await Dashboard(appointments: appts, doctors: doctors)
}

actor TokenStore {                                           // serialized access — like a Mutex-protected class
    private var token: String?
    func set(_ t: String) { token = t }
    func get() -> String? { token }
}

@MainActor final class ProfileModel: ObservableObject {     // all members run on the main thread (like Dispatchers.Main)
    @Published var name = ""
}

let task = Task { try await loadDashboard() }                // like launch; task.cancel() → cooperative cancellation
```

- **Swift 6 strict concurrency:** compile-time data-race checking (`Sendable`, actor isolation).
  It's like having the compiler enforce the rules from Phase 10, file 04. Migration warnings are
  common in existing code.

---

## 2. SwiftUI mapped to Compose

| Compose | SwiftUI |
|---|---|
| `@Composable fun Greeting(name: String)` | `struct Greeting: View { let name: String; var body: some View { … } }` |
| `Column` / `Row` / `Box` | `VStack` / `HStack` / `ZStack` |
| `LazyColumn` | `List` / `ScrollView { LazyVStack }` |
| `Modifier.padding(16.dp).background(…)` | `.padding(16).background(…)` (**order matters**, like Compose) |
| `Text`, `Image`, `Button`, `TextField` | `Text`, `Image`, `Button`, `TextField` |
| `remember { mutableStateOf(0) }` | `@State private var count = 0` |
| state hoisting (`value` + `onValueChange`) | `@Binding var value: String` (two-way reference to parent state) |
| ViewModel + `StateFlow` + `collectAsStateWithLifecycle` | `@Observable` class (iOS 17+) or `ObservableObject` + `@Published`, held by `@State` / `@StateObject` |
| `CompositionLocal` | `@Environment` / `.environment(…)` |
| `LaunchedEffect(key)` | `.task(id: key) { … }` (auto-cancelled when the view disappears) |
| `DisposableEffect` | `.onAppear` / `.onDisappear` |
| `NavHost` / navigation | `NavigationStack` + `.navigationDestination(for:)` with a path |
| `MaterialTheme` | system styling + custom `ViewModifier`s / `ButtonStyle`s |
| `@Preview` | `#Preview { … }` |
| recomposition | view `body` re-evaluation when observed state changes (views are cheap structs) |
| `Modifier.semantics { contentDescription }` | `.accessibilityLabel("…")` |

```swift
import SwiftUI
import Observation

@Observable final class AppointmentsModel {                      // iOS 17 Observation framework
    var state: UiState<[Appointment]> = .loading
    private let repo: AppointmentRepository
    init(repo: AppointmentRepository) { self.repo = repo }

    func load() async {
        do { state = .content(try await repo.upcoming()) }
        catch { state = .error(message: error.localizedDescription) }
    }
    func cancel(_ a: Appointment) async { try? await repo.cancel(id: a.id); await load() }
}

struct AppointmentsView: View {
    @State private var model: AppointmentsModel
    init(repo: AppointmentRepository) { _model = State(initialValue: AppointmentsModel(repo: repo)) }

    var body: some View {
        NavigationStack {
            Group {
                switch model.state {
                case .loading: ProgressView()
                case .error(let message): ContentUnavailableView("Couldn't load", systemImage: "wifi.slash", description: Text(message))
                case .content(let items) where items.isEmpty:
                    ContentUnavailableView("No appointments", systemImage: "calendar")
                case .content(let items):
                    List(items) { appt in
                        NavigationLink(value: appt) {
                            VStack(alignment: .leading, spacing: 4) {
                                Text(appt.doctorName).font(.headline)
                                Text(appt.startsAt, style: .date).font(.subheadline).foregroundStyle(.secondary)
                            }
                        }
                        .swipeActions { Button("Cancel", role: .destructive) { Task { await model.cancel(appt) } } }
                    }
                    .refreshable { await model.load() }                  // pull-to-refresh built in
                }
            }
            .navigationTitle("Appointments")
            .navigationDestination(for: Appointment.self) { AppointmentDetailView(appointment: $0) }
        }
        .task { await model.load() }
    }
}

#Preview { AppointmentsView(repo: FakeAppointmentRepository()) }
```

**Key differences:**
- SwiftUI gives you **more platform behavior for free** (navigation bars, swipe actions,
  pull-to-refresh, sheets, Dynamic Type, Dark Mode, accessibility) but **less low-level control**
  than Compose (custom layouts use the `Layout` protocol in iOS 16+).
- **UIKit** is still important: many apps are UIKit or hybrid. `UIViewController`, Auto Layout,
  `UITableView`. Interop: `UIHostingController` (SwiftUI in UIKit) and
  `UIViewRepresentable`/`UIViewControllerRepresentable` (UIKit in SwiftUI).

---

## 3. App lifecycle, scenes and background modes

### Lifecycle
```swift
@main
struct MedicaLabApp: App {
    @UIApplicationDelegateAdaptor(AppDelegate.self) var appDelegate     // for push registration, SDK setup
    @Environment(\.scenePhase) private var phase
    var body: some Scene {
        WindowGroup { RootView() }
            .onChange(of: phase) { _, newPhase in
                switch newPhase {
                case .active: break          // foreground, interactive (≈ onResume)
                case .inactive: break        // transitioning (app switcher, incoming call)
                case .background: break      // ≈ onStop; save state, a few seconds of execution
                @unknown default: break
                }
            }
    }
}
```

| Android | iOS |
|---|---|
| `Application.onCreate` | `App.init` / `application(_:didFinishLaunchingWithOptions:)` |
| Activity | Scene (a window. iPad supports **multiple scenes**) |
| onResume / onPause / onStop | scenePhase: active / inactive / background |
| process death + `SavedStateHandle` | the app is **suspended**, then may be **terminated** silently. Use **`@SceneStorage`** / state restoration to restore UI state |
| Services, WorkManager | **no general background execution.** Only specific **background modes** |

### Background execution (much stricter than Android)
- **The app is suspended shortly after backgrounding.** `beginBackgroundTask` gives about 30 s to
  finish work.
- **BackgroundTasks framework:**
  - `BGAppRefreshTask` (short refresh, scheduled by the system based on usage),
  - `BGProcessingTask` (longer, often while charging/idle),
  - **`BGContinuedProcessingTask`** (iOS 26: user-initiated long tasks with progress UI).
  - **There's no exact timing:** the system decides.
- **Background modes** (declared in capabilities):
  - audio, location updates, VoIP (with CallKit + PushKit),
  - Bluetooth, background fetch, remote notifications (silent pushes, throttled),
  - background URLSession transfers (uploads and downloads continue while the app is suspended:
    **the iOS answer to resumable uploads**).
- **Implications for MedicaLab:**
  - reminders should be **local notifications scheduled in advance** (`UNUserNotificationCenter`)
    or server push, not background timers,
  - sync on foreground + silent push + BGAppRefresh as best effort,
  - uploads via background `URLSession`.

---

## 4. Xcode, dependencies, signing and provisioning

### Xcode essentials
- **Project / targets / schemes:**
  - a target = a product (app, extension, tests),
  - a scheme = what to build/run/test with which configuration (Debug/Release).
  - It's like Gradle modules + build variants.
- **Build settings and `.xcconfig` files** (like `buildConfigField` / flavors). Use multiple
  configurations or schemes for dev/staging/prod.
- **Info.plist:** the app configuration, including **permission usage strings**
  (`NSCameraUsageDescription`, `NSLocationWhenInUseUsageDescription`). Missing strings mean a
  crash or a rejection.
- **Simulator** vs device. **Instruments** (Time Profiler, Allocations, Leaks, Energy, Network)
  is the Android Profiler equivalent. The **debug memory graph** finds retain cycles.
- **Testing:** XCTest + **Swift Testing** (`@Test`, `#expect`, the modern framework). XCUITest for
  UI tests. Snapshot testing (pointfree's swift-snapshot-testing) is like Paparazzi.

### Dependencies
| Tool | Status |
|---|---|
| **Swift Package Manager (SPM)** | **the standard**, integrated in Xcode. `Package.swift` manifests (like Gradle) |
| CocoaPods | legacy and widely present in older projects. **The CocoaPods trunk becomes read-only in December 2026**, so migrate to SPM |
| Carthage | rare now |

### Signing and provisioning (the part Android devs find confusing)
- **Apple Developer Program** membership ($99/year), required to distribute (and for some
  capabilities).
- **Certificates:** development and distribution identities (private key in your Keychain).
- **App ID / bundle identifier** (`dev.medicalab.app`) with **capabilities** (push, Sign in with
  Apple, HealthKit, App Groups).
- **Provisioning profiles** tie together: certificate + App ID + (for development/ad hoc) device
  UDIDs + entitlements. Xcode's **automatic signing** handles most of this.
- **Distribution paths:**
  - **TestFlight** (internal testers instantly, external testers after a light beta review),
  - App Store,
  - Ad Hoc (registered devices),
  - Enterprise (internal companies only).
- **CI:**
  - **fastlane** (`match` stores certificates and profiles encrypted in git/storage, `gym`
    builds, `pilot` uploads to TestFlight),
  - Xcode Cloud,
  - GitHub Actions macOS runners,
  - Bitrise.
  - The equivalent of Phase 9's Play pipeline.

---

## 5. App Store review vs Google Play

| Topic | Google Play | Apple App Store |
|---|---|---|
| Review | automated + human, usually hours to days | **human review for every build and update**, typically about 24–48 h. Rejections are common for guideline issues |
| Staged rollout | percentage rollouts, halt anytime | **phased release** over 7 days (1→2→5→10→20→50→100%), can pause. Expedited reviews for critical fixes |
| Beta | internal / closed / open testing tracks | TestFlight (90-day builds, up to 10k external testers) |
| Payments | Play Billing for digital goods (alternative billing in some regions) | In-App Purchase for digital goods (rules vary by region: EU DMA, US court changes). **Physical services (doctor appointments) can use your own payments** |
| Privacy | Data safety form, permissions | **Privacy Nutrition Labels**, **App Tracking Transparency** prompts for tracking, **privacy manifests** (`PrivacyInfo.xcprivacy`) with required-reason APIs |
| Login | — | if you offer third-party social login, you must also offer **Sign in with Apple** or an equivalent privacy-focused option (guideline 4.8) |
| Account deletion | required (in-app + web) | **required in-app** if accounts can be created there |
| Medical apps | health policies, declarations | stricter scrutiny: medical claims, regulatory clearance where relevant, data handling, and the developer must often be a legal entity for health apps (guideline 1.4, 5.1) |
| Common rejection reasons | policy violations, metadata | crashes or bugs found in review, incomplete info (demo account missing!), placeholder content, guideline 4.2 minimum functionality, misleading metadata, privacy string issues |

**Tips:**
- Provide a **demo account** and review notes for logged-in apps.
- Test on the latest iOS release.
- Follow the Human Interface Guidelines for a native feel.

---

## 6. Push notifications (APNs) and permissions on iOS

```swift
// AppDelegate
func application(_ app: UIApplication, didFinishLaunchingWithOptions _: [UIApplication.LaunchOptionsKey: Any]?) -> Bool {
    UNUserNotificationCenter.current().delegate = self
    return true
}
// Ask at a meaningful moment (e.g., after booking: "Get reminders?"), not at first launch
func requestPushPermission() async {
    let granted = (try? await UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .sound, .badge])) ?? false
    if granted { await MainActor.run { UIApplication.shared.registerForRemoteNotifications() } }
}
func application(_ app: UIApplication, didRegisterForRemoteNotificationsWithDeviceToken token: Data) {
    // With FCM: Messaging.messaging().apnsToken = token  → FCM token from Messaging delegate
    // Direct APNs: send token hex to your backend
}
// Foreground presentation
func userNotificationCenter(_ c: UNUserNotificationCenter, willPresent n: UNNotification) async -> UNNotificationPresentationOptions { [.banner, .sound] }
```

- **APNs** is Apple's push service. **FCM on iOS sits on top of APNs** (you upload an APNs auth
  key, a `.p8`, to Firebase).
- **Permission model:**
  - **notifications require an explicit prompt** (Android 13+ also has `POST_NOTIFICATIONS`, so
    it's similar now),
  - **you get one shot**: if the user denies, only Settings can re-enable it,
  - use a **pre-prompt** explaining the value,
  - **provisional authorization** (`.provisional`) delivers quietly to the Notification Center
    without a prompt.
- **Notification types:**
  - alert pushes,
  - **silent pushes** (`content-available: 1`, throttled, not guaranteed),
  - **Notification Service Extension** (modify content before display: decrypt payloads, which is
    good for medical privacy!, or add images),
  - **communication notifications**, **time-sensitive** interruption level (for appointment
    reminders: requires an entitlement and appropriate use),
  - **Live Activities** (live status on the Lock Screen / Dynamic Island: e.g., "Your turn in
    3 patients").
- **Other permissions:**
  - location (When In Use / Always, with precise vs approximate),
  - camera, photos (limited library access), contacts, health data (**HealthKit** has granular
    per-type read/write permissions and strict review rules),
  - tracking (ATT).
  - Each needs an `Info.plist` usage string. Request in context.

---

## Pitfalls (for Android developers moving to iOS)

1. Expecting background work like WorkManager (iOS gives best-effort windows only).
2. Retain cycles from closures capturing `self` strongly (no tracing GC to save you).
3. Using classes everywhere instead of structs. Mutating shared references unexpectedly.
4. Requesting permissions at launch (and getting one irreversible "no").
5. Forgetting `Info.plist` usage strings or privacy manifests (crashes or rejections).
6. Fighting the platform's navigation and design conventions.
7. Underestimating signing, provisioning and review time in release planning.
8. Forcing Android patterns onto Swift code (KMP-generated APIs need Swift-friendly facades).

---

## Interview questions

1. Structs vs classes in Swift? When do you use each?
2. How does ARC differ from garbage collection? How do you avoid retain cycles?
3. Map Compose state, effects and navigation concepts to SwiftUI.
4. What do actors and `@MainActor` provide?
5. How does background execution differ between iOS and Android?
6. Explain certificates, provisioning profiles and TestFlight.
7. What are the main App Store review differences from Google Play?
8. How do push notifications work on iOS with FCM? What's a Notification Service Extension
   useful for?

---

## Exercises

1. **Line-by-line comparison.** Rewrite a small Compose screen (e.g., the appointments list with
   empty, loading and error states and pull-to-refresh) in SwiftUI. Write a side-by-side table of
   the equivalent constructs, and note where SwiftUI gives you behavior for free and where Compose
   gives you more control.
2. **Tiny iOS app on the shared module.** Build an iOS app that consumes your KMP `shared` module
   (file 01): list appointments via the shared ViewModel (SKIE), cancel one, and handle errors.
   Run it on the simulator.
3. **Android → iOS concept map.** Write a one-page map: Activity/Fragment → Scene/UIViewController;
   Compose → SwiftUI; ViewModel → Observable; WorkManager → BGTasks / background URLSession;
   FCM → APNs; Play Console → App Store Connect; Gradle → SPM/Xcode; Hilt → (manual DI / Factory /
   swift-dependencies); Room → SwiftData/Core Data/GRDB; DataStore → UserDefaults/Keychain;
   Paparazzi → swift-snapshot-testing; Macrobenchmark → XCTest metrics/Instruments.
4. **Push on iOS** (with a paid developer account): configure the APNs key in Firebase and receive
   a reminder notification on a device. Add a Notification Service Extension that replaces a
   generic body with fetched details.

---

## Resources (with what you'll learn there)

### Official documentation
- **The Swift Programming Language**: https://docs.swift.org/swift-book/
  - The complete language guide: optionals, structs/classes, protocols, generics, concurrency, and
    memory safety. Start with "A Swift Tour".
- **Swift Concurrency** (in the book) and **Migrating to Swift 6**: https://www.swift.org/migration/documentation/migrationguide/
  - async/await, actors, Sendable, and strict concurrency checking.
- **SwiftUI tutorials (Apple)**: https://developer.apple.com/tutorials/swiftui and **Develop in Swift**: https://developer.apple.com/tutorials/develop-in-swift
  - The official step-by-step introduction to building SwiftUI apps.
- **Human Interface Guidelines**: https://developer.apple.com/design/human-interface-guidelines/
  - iOS design conventions: navigation, controls, typography, accessibility.
- **App Store Review Guidelines**: https://developer.apple.com/app-store/review/guidelines/
  - The rules. Read sections 1.4 (physical harm / medical), 4.8 (login services), 5.1 (privacy).
- **Background Tasks**: https://developer.apple.com/documentation/backgroundtasks and **User Notifications**: https://developer.apple.com/documentation/usernotifications
  - BGAppRefresh/Processing tasks, notification authorization, service extensions, and
    interruption levels.
- **Firebase Cloud Messaging on Apple platforms**: https://firebase.google.com/docs/cloud-messaging/ios/client
  - APNs key setup, token mapping, and notification extensions with FCM.
- **Swift Package Manager**: https://www.swift.org/documentation/package-manager/
  - Package manifests, dependencies, and binary targets (for KMP XCFrameworks).

### Courses and books
- **Stanford CS193p: Developing Apps for iOS** (free on YouTube / cs193p.sites.stanford.edu)
  - A full SwiftUI course: MVVM, state, animation, persistence, and concurrency. **The best free
    course.**
- **Hacking with Swift** (Paul Hudson): https://www.hackingwithswift.com/ ("100 Days of SwiftUI")
  - Practical daily lessons and many free articles on every SwiftUI and Swift topic.
- **Swift for Kotlin developers** / **"Swift is like Kotlin"**: http://nilhcem.com/swift-is-like-kotlin/
  - A side-by-side syntax comparison: the quickest orientation.
- **Point-Free** (Brandon Williams, Stephen Celis): https://www.pointfree.co/
  - Advanced Swift: architecture (TCA), testing, dependencies, and concurrency.

### Articles and talks (search by exact title)
- **"Discover Observation in SwiftUI"** (WWDC23), **"Meet async/await in Swift"** (WWDC21), **"Protect mutable state with Swift actors"** (WWDC21)
  - The official introductions to the modern state and concurrency models.
- **"Demystify SwiftUI"** (WWDC21)
  - Identity, lifetime and dependencies: how SwiftUI decides what to update (like recomposition
    internals).
- **"What's new in privacy"** (recent WWDC sessions) and **"Privacy manifest files"** (Apple docs)
  - Required-reason APIs, tracking domains, and SDK signatures.
- **"CocoaPods Trunk Read-only Plan"**, CocoaPods blog (2024–2025)
  - The timeline for CocoaPods becoming read-only, and why to migrate to SPM.

---

## Checklist

- [ ] I can read and write basic Swift (optionals, structs, protocols, async/await, actors)
- [ ] I rewrote a Compose screen in SwiftUI and compared them
- [ ] I built an iOS app using my KMP module
- [ ] I understand iOS lifecycle, background limits, signing and review
- [ ] I can explain APNs/FCM push and iOS permissions

## My notes

_Write your 5-line summary here after finishing the file._
