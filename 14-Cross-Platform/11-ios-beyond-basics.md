# iOS Beyond the Basics: SwiftUI in Depth, Swift Concurrency, Architecture and Instruments

> **Status:** ✅ Written in full · **Time:** ~7 hours · **Prerequisites:** file 03 (iOS and Swift basics), file 10, Phase 3 (Compose), Phase 7 (performance)

## Why it matters

File 03 taught enough Swift and SwiftUI to read iOS code. To **lead** a KMP project, review iOS PRs,
or build the iOS app yourself, you need more:
- how SwiftUI decides what to redraw (the iOS version of Compose stability),
- Swift concurrency in depth: actors, `Sendable`, and Swift 6 strict checking,
- how iOS apps are structured (MVVM, TCA, coordinators),
- how to find performance and memory problems with Instruments.

These are also the topics iOS engineers will judge you on. Speaking their language is what makes a
KMP adoption succeed (file 07).

---

## 1. SwiftUI in depth: identity, lifetime and updates

### Identity (like `key` in Compose)
- **Structural identity:** a view's position in the view tree. `if/else` branches create **different**
  views, so state is reset when the branch changes.
- **Explicit identity:** `.id(value)` and `ForEach(items, id: \.id)`. Changing the ID destroys and
  recreates the view and its `@State`.
- **Pitfall:** `ForEach(items.indices, id: \.self)` breaks animations and state when items move.
  Use stable model IDs (Phase 3 file 03).

### Property wrappers and observation

| Wrapper | Owns data? | Compose equivalent |
|---|---|---|
| `@State` | yes, value types, local to the view | `remember { mutableStateOf() }` |
| `@Binding` | no, a reference to someone else's state | state hoisting (value + onChange) |
| `@StateObject` / `@State` with an `@Observable` class | yes, the view owns the model's lifetime | `viewModel()` / `remember { }` for objects |
| `@ObservedObject` / passing an `@Observable` | no, someone else owns it | passing a state holder |
| `@Environment` / `@EnvironmentObject` | no, injected from above | `CompositionLocal` |

- **`@Observable` (iOS 17+, the Observation framework)** tracks **which properties a view reads**,
  and redraws only views that read changed properties. That's similar to Compose's snapshot reads.
  The older `ObservableObject` + `@Published` redraws **every** observing view on **any** change.
- **The `body` is called often.** Keep it cheap: no formatting of big lists, no object creation, no
  side effects. It's the same mindset as keeping composables cheap.
- `let _ = Self._printChanges()` inside `body` (debug only) prints why a view was redrawn. It's the
  SwiftUI version of Compose recomposition counts.

### Layout and lists
- The layout process: the parent proposes a size, the child chooses its size, and the parent places
  it. A custom `Layout` protocol exists for custom layouts (like Compose's `Layout`).
- `List` is backed by a recycling view (UICollectionView). `LazyVStack` inside a `ScrollView` is
  lazy but doesn't recycle, so it can use more memory for huge lists.
- `GeometryReader` is powerful but easy to overuse. Prefer `containerRelativeFrame`,
  `ViewThatFits`, or `Layout`.

### Navigation
- `NavigationStack(path:)` with a typed path (`[Route]`) gives data-driven navigation and deep
  links. Drive it from shared routes (file 10).
- Sheets, full-screen covers and alerts are state-driven (`.sheet(item:)`).

### Accessibility and RTL
- Dynamic Type (`.font(.body)` scales automatically), `accessibilityLabel`, `accessibilityHint`,
  `accessibilityElement(children: .combine)`, and VoiceOver testing (Phase 3 file 07).
- RTL: SwiftUI mirrors layouts automatically for Arabic. Use `leading`/`trailing`, never
  left/right, and check images that must be flipped (`.flipsForRightToLeftLayoutDirection(true)`).

---

## 2. Swift concurrency in depth

### Structured concurrency (very close to Kotlin coroutines)

| Swift | Kotlin |
|---|---|
| `async` function | `suspend fun` |
| `Task { }` | `scope.launch { }` (but unstructured: no parent scope!) |
| `async let` | `async { }` + `await()` |
| `withTaskGroup` | `coroutineScope { }` with several `launch`/`async` |
| `Task.cancel()`, `Task.checkCancellation()` | `job.cancel()`, `ensureActive()` |
| `AsyncSequence` / `AsyncStream` | `Flow` / `callbackFlow` |
| `@MainActor` | `Dispatchers.Main` |
| `.task { }` modifier in SwiftUI | `LaunchedEffect` |

- **`Task { }` is not tied to a parent.** It inherits the actor context but isn't cancelled when the
  view goes away. Prefer SwiftUI's `.task` modifier, or store and cancel the task yourself.
- **Cancellation is cooperative**, like Kotlin: long loops must check `Task.isCancelled`.

### Actors and data race safety
- An **`actor`** is a reference type that protects its state. Only one task at a time runs inside
  it. Calls from outside are `await`ed.
- **`@MainActor`** is the global actor for UI. Mark view models `@MainActor`.
- **Actor reentrancy:** at every `await` inside an actor, other calls can run. State you checked
  before the `await` may have changed after it. That's a classic bug in token refresh code:

```swift
actor TokenStore {
    private var refreshTask: Task<String, Error>?
    func validToken() async throws -> String {
        if let task = refreshTask { return try await task.value }      // join the refresh in progress
        let task = Task { try await api.refresh() }
        refreshTask = task
        defer { refreshTask = nil }
        return try await task.value                                   // only one refresh at a time
    }
}
```

### `Sendable` and Swift 6
- **`Sendable`** marks types that are safe to share between concurrent tasks (value types,
  immutable classes, actors).
- **Swift 6 language mode** turns data race checks into **compile errors**. Many existing apps
  migrate step by step (per module, with `@preconcurrency` imports and warnings first).
- **KMP impact:** Kotlin classes imported into Swift aren't marked `Sendable`. Passing them between
  actors produces warnings or errors in strict mode. Teams wrap them, use `@preconcurrency import
  shared`, or use SKIE's support. Plan this with the iOS team.

---

## 3. iOS app architecture

| Pattern | Idea | Notes |
|---|---|---|
| **MVVM with `@Observable` view models** | the most common SwiftUI architecture | fits shared Kotlin ViewModels well (file 10) |
| **TCA (The Composable Architecture)** | Redux-like: `State`, `Action`, `Reducer`, `Store`, `Effect`, strong testing tools | popular and powerful, but a big framework to learn; similar to MVI |
| **Coordinators / Router** | navigation logic outside views (from UIKit days) | `NavigationStack(path:)` + a router object in SwiftUI |
| **Clean Architecture / VIPER** | layered, very explicit | VIPER is mostly legacy UIKit; heavy for SwiftUI |

- **Dependency injection:** initializer injection, SwiftUI `@Environment` values, or libraries like
  `swift-dependencies` (from the TCA authors) or Factory.
- **Modularization:** local Swift packages for features (SPM), like Gradle modules (Phase 4 file
  06).
- **With KMP:** the shared Kotlin module is just another dependency. The iOS architecture wraps it
  (a thin Swift model per screen, file 10). TCA teams usually call shared use cases from TCA effects
  instead of using shared ViewModels.

---

## 4. Performance and memory with Instruments

**Instruments** (in Xcode: Product → Profile) is the iOS equivalent of Android Studio profilers +
Perfetto (Phase 7, Phase 18 file 09).

| Instrument | Finds | Android equivalent |
|---|---|---|
| **Time Profiler** | CPU hot spots (sampling call stacks) | CPU profiler / Perfetto sampling |
| **SwiftUI instrument** (newer Xcode) | view body updates, expensive views, update causes | recomposition counts / Layout Inspector |
| **Hangs / Animation Hitches** | main thread blocked; dropped frames | jank, ANRs, JankStats |
| **Allocations** | memory growth, allocation sources, generations (mark → do action → compare) | Memory profiler heap dumps |
| **Leaks** + Xcode **Memory Graph Debugger** | retain cycles and leaked objects | LeakCanary |
| **Network** / **Energy Log** | requests, battery use | Network Inspector / battery historian |
| **App Launch** | startup time breakdown | Macrobenchmark startup |

- **Retain cycles** are the #1 memory bug: closures capturing `self` strongly, delegates not marked
  `weak`, Combine subscriptions stored on the object they capture. Fix with `[weak self]`, `weak var
  delegate` (Phase 18 file 11).
- **Signposts** (`OSSignposter`) mark your own intervals in Instruments, like `Trace.beginSection`.
- **In production:** **MetricKit** delivers daily reports with hangs, crashes, launch times and memory
  from real users. Xcode Organizer shows aggregated metrics (Phase 16 file 05 for the Android side).
- **Always profile release builds on a real device.** Debug builds and the simulator give misleading
  numbers, like Android debug builds.

---

## 5. Testing on iOS

- **Swift Testing** (`import Testing`, `@Test`, `#expect`) is the modern framework, introduced in
  2024. **XCTest** is the older one and is still used everywhere, including UI tests.
- **XCUITest** for UI tests (like Espresso / Compose UI tests). Use accessibility identifiers.
- **Snapshot tests:** `swift-snapshot-testing` (Point-Free), like Paparazzi/Roborazzi.
- Test the **Swift wrapper** around shared Kotlin code (state mapping, lifecycle), while the logic
  itself is tested in `commonTest` (file 06).

---

## Pitfalls

- Using indices as `ForEach` IDs; `.id()` changes resetting state by accident.
- Doing work in `body`, or using `ObservableObject` for big models (redrawing everything).
- Unstructured `Task { }` in views that's never cancelled.
- Actor reentrancy bugs (assuming state didn't change across `await`).
- Ignoring Swift 6 `Sendable` errors for imported Kotlin types until the migration is forced.
- Strong `self` captures and non-weak delegates (leaks).
- Profiling debug builds on the simulator.

---

## Interview questions

1. How does SwiftUI decide which views to update? Compare `ObservableObject` and `@Observable`.
2. What's the difference between structural and explicit identity in SwiftUI?
3. Map Swift concurrency concepts to Kotlin coroutines. Where do they differ?
4. What is actor reentrancy, and how can it cause bugs?
5. What does Swift 6 strict concurrency change, and how does it affect KMP?
6. MVVM vs TCA: when would you choose each?
7. Which Instruments would you use for a slow scroll, a memory leak and a slow launch?

---

## Exercises

1. **Redraw debugging.** Build a SwiftUI list of appointments. Use `Self._printChanges()` and the
   SwiftUI instrument to find unnecessary redraws, then fix them with `@Observable` and stable IDs.
2. **Actor.** Implement the `TokenStore` actor with single-flight refresh. Write a Swift Testing test
   with 10 concurrent calls that proves only one refresh happens.
3. **Swift 6.** Turn on Swift 6 language mode in a small iOS app that uses your shared KMP framework.
   Fix or document every `Sendable` issue.
4. **Instruments.** Create a retain cycle and a main-thread hang on purpose. Find both with Leaks,
   the Memory Graph and the Hangs instrument, and fix them.
5. **TCA spike.** Rebuild the add-phone screen in TCA, calling the shared validation use case. Compare
   it with the MVVM version from file 10.

---

## Resources (with what you'll learn there)

### Official documentation and videos
- **Apple: SwiftUI documentation and tutorials**: https://developer.apple.com/documentation/swiftui and https://developer.apple.com/tutorials/swiftui
  - Views, state, layout, navigation and data flow.
- **WWDC: "Demystify SwiftUI"** (2021)
  - Identity, lifetime and dependencies: how SwiftUI decides what to update.
- **WWDC: "Discover Observation in SwiftUI"** (2023)
  - `@Observable` and fine-grained updates.
- **WWDC: "Demystify SwiftUI performance"** (2023)
  - Finding and fixing slow view updates.
- **The Swift Programming Language: Concurrency**: https://docs.swift.org/swift-book/documentation/the-swift-programming-language/concurrency/
  - async/await, tasks, task groups, actors and `Sendable`.
- **Swift 6 migration guide**: https://www.swift.org/migration/documentation/migrationguide/
  - Enabling strict concurrency step by step and fixing common errors.
- **WWDC: "Protect mutable state with Swift actors"** (2021) and **"Migrate your app to Swift 6"** (2024)
  - Actors, reentrancy and the Swift 6 migration in practice.
- **Apple: Instruments and Xcode performance tools**: https://developer.apple.com/documentation/xcode/improving-your-app-s-performance
  - Time Profiler, Allocations, Leaks, Hangs and MetricKit.
- **Swift Testing**: https://developer.apple.com/documentation/testing
  - The modern test framework for Swift.

### Books and articles (search by exact title)
- **"Thinking in SwiftUI"** (objc.io, book)
  - The mental model behind SwiftUI layout, state and identity.
- **"Practical Swift Concurrency"** (Donny Wals, book)
  - Tasks, actors, `Sendable` and migration with real examples.
- **"The Composable Architecture"** (Point-Free, github.com/pointfreeco/swift-composable-architecture)
  - TCA's documentation and examples.
- **"Swift by Sundell"** and **"Hacking with Swift"** (websites)
  - Short, practical articles on most iOS topics.
- **swift-snapshot-testing** (github.com/pointfreeco/swift-snapshot-testing)
  - Snapshot tests for SwiftUI and UIKit.

---

## Checklist

- [ ] I understand SwiftUI identity, observation and what triggers redraws
- [ ] I can map Swift concurrency to coroutines and avoid unstructured tasks and reentrancy bugs
- [ ] I know what Swift 6 strict concurrency means for an app using a KMP framework
- [ ] I can compare MVVM, TCA and coordinators and fit shared Kotlin code into each
- [ ] I can find CPU, hang, memory and launch problems with Instruments on a release build
- [ ] I can write Swift Testing, XCUITest and snapshot tests

## My notes

_Write your 5-line summary here after finishing the file._
