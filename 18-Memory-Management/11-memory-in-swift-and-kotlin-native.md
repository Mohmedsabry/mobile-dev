# Memory in Swift (ARC) and Kotlin/Native

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** Phase 14 files 01 (KMP) and 03 (iOS and Swift basics), file 03 (GC)

## Why it matters

When MedicaLab shares code with iOS through Kotlin Multiplatform (Phase 14), two different memory
systems meet:
- **Swift and Objective-C use ARC** (Automatic Reference Counting), which frees objects immediately
  but **can't free reference cycles**.
- **Kotlin/Native uses a tracing GC**, which handles cycles but frees objects later.

Bugs happen at the boundary: Swift closures capturing Kotlin objects, Kotlin holding Swift
delegates, Flows collected from SwiftUI that never stop. Seniors know ARC (strong, weak, unowned,
capture lists), Kotlin/Native's memory manager, and the interop rules that prevent leaks.

---

## Part A: Swift and ARC

### 1. How ARC works
- Every class instance has a **reference count**. Each **strong** reference increments it. When
  it reaches 0, the object is freed **immediately** (`deinit` runs).
- The compiler inserts the retain/release calls. There's no GC thread and no pauses, but counting
  costs CPU (atomic operations).
- **Structs and enums are value types**: copied, not reference counted. Large ones use
  copy-on-write internally (`Array`, `Dictionary`, `String`).

### 2. Reference cycles and how to break them

```swift
final class AppointmentViewModel {
    var onUpdate: (() -> Void)?
    private let repository: AppointmentRepository

    init(repository: AppointmentRepository) {
        self.repository = repository
        // ❌ cycle: self → onUpdate closure → self
        // onUpdate = { self.render() }

        // ✅ capture weakly
        onUpdate = { [weak self] in self?.render() }
    }
    func render() { /* … */ }
    deinit { print("AppointmentViewModel freed") }   // a quick leak check in debug
}
```

| Reference | Count? | When the object dies | Use |
|---|---|---|---|
| `strong` (default) | yes | — | ownership |
| `weak` | no; becomes `nil` | reference is zeroed | delegates, parent pointers, closures capturing `self` that may outlive it |
| `unowned` | no; **not** zeroed | **crash** if accessed after free | only when the referenced object certainly outlives the reference |

**Common cycles:**
- a closure stored in a property that captures `self`,
- delegates declared `strong` (`weak var delegate: Delegate?` is the convention),
- timers (`Timer.scheduledTimer(target: self …)` retains the target),
- `NotificationCenter` block observers capturing `self`,
- Combine `sink` stored in `self.cancellables` with a closure that captures `self` strongly.

**SwiftUI:** views are structs, but `@StateObject` / `@Observable` models are classes. Async
`Task { }` blocks in models capture `self` until they finish. Cancel long-running tasks in `deinit`
or with `.task { }` modifiers, which are cancelled automatically when the view disappears.

### 3. Finding leaks on iOS
- **Xcode Memory Graph Debugger:** shows live objects and reference cycles (purple warnings).
- **Instruments → Leaks and Allocations:** finds leaked memory and growth ("generation" marks
  between repeated actions, like the "open/close 10 times" test on Android).
- `deinit` logs in debug builds are a cheap early warning.
- iOS has no zRAM-style swap for apps. It sends **memory warnings** and then **jetsam** kills the
  app. That's the iOS version of lmkd.

---

## Part B: Kotlin/Native memory

### 4. The Kotlin/Native memory manager
- Since Kotlin 1.7.20, Kotlin/Native uses the **new memory manager** (the default): a **tracing
  garbage collector**, with **no restrictions on sharing objects between threads**.
  (The old model with "frozen" objects and `InvalidMutabilityException` is gone. Old blog posts
  about `freeze()` are outdated.)
- The GC is a concurrent mark-and-sweep with stop-the-world phases. It runs based on allocation
  thresholds and timers. Its behavior can be tuned, and it reports to the logs and to Xcode
  Instruments signposts.
- **Kotlin objects are freed later**, when the GC runs. Swift objects are freed immediately when
  their count drops to zero.

### 5. The Swift ↔ Kotlin boundary
When a Kotlin object is passed to Swift, Swift holds it with a **strong reference** (ARC). The
Kotlin GC treats that reference as a **root** while Swift holds it. When Kotlin holds a Swift/ObjC
object, it keeps a strong reference until the Kotlin wrapper is collected.

**Cycles across the boundary are the main danger.** Neither ARC (which can't see Kotlin's
references) nor the Kotlin GC (which treats Swift references as roots) can collect a cycle that
crosses the boundary.

```kotlin
// shared/src/commonMain — a listener API that can create a cross-language cycle
class AppointmentStore {
    private var listener: ((List<Appointment>) -> Unit)? = null
    fun setListener(l: ((List<Appointment>) -> Unit)?) { listener = l }
}
```
```swift
// iOS: ❌ Swift VM holds the store; the store holds a closure; the closure holds the VM → leak
store.setListener { appointments in self.items = appointments }
// ✅
store.setListener { [weak self] appointments in self?.items = appointments }
// and clear it: store.setListener(nil) when the screen goes away
```

**Rules:**
- In Swift closures passed to Kotlin, use **`[weak self]`**.
- Give Kotlin APIs explicit **close/cancel** methods (`Closeable`, a returned cancel handle), and
  call them from Swift (`onDisappear`, `deinit`).

### 6. Flows and coroutines from Swift
Collecting a Kotlin `Flow` from Swift needs a bridge. Use **SKIE** or **KMP-NativeCoroutines**,
which turn Flows into `AsyncSequence` (or Combine) with **cancellation**.

```swift
// With SKIE: a Kotlin Flow becomes an AsyncSequence
.task {                                     // cancelled automatically when the view disappears
    for await state in viewModel.uiState {  // Kotlin StateFlow
        self.state = state
    }
}
```

- Without cancellation, the Kotlin coroutine keeps collecting forever and holds the Swift
  callback, and through it the screen.
- **Shared ViewModels** (for example the AndroidX `ViewModel` in KMP, or KMP-ObservableViewModel)
  need their scope cancelled when the iOS screen is gone. Tie it to the SwiftUI lifecycle.

### 7. Performance and memory tips for KMP on iOS
- Avoid creating many short-lived Kotlin objects in tight loops called from Swift. Each crossing
  wraps objects, and the GC must collect them.
- Large data (images, big byte arrays) crossing the boundary may be **copied**: for example,
  converting `ByteArray` ↔ `NSData`. Keep large buffers on one side, or use pinned memory
  (`usePinned`) carefully.
- Watch the Kotlin/Native GC in **Instruments** (signposts) and in the GC logs when you profile.
- Kotlin/Native has its own heap. On iOS, total app memory = Swift + Kotlin + native. Jetsam limits
  apply to the total.

---

## Pitfalls

- Swift closures capturing `self` strongly when stored by Kotlin objects (cross-language cycles).
- `unowned` references to objects that can die first (crash).
- Strong delegates in Swift.
- Collecting Kotlin Flows from Swift without cancellation.
- Following old Kotlin/Native advice about `freeze()` (the old memory model is gone).
- Copying big byte arrays across the boundary in loops.
- Assuming Kotlin objects are freed immediately like Swift objects.

---

## Interview questions

1. How does ARC work, and what can't it handle?
2. `weak` vs `unowned`: when do you use each one?
3. Give three common retain cycles in iOS code.
4. How does the Kotlin/Native memory manager work today, and what happened to `freeze()`?
5. Why can a cycle that crosses Swift and Kotlin leak, even though both sides manage memory?
6. How do you collect a Kotlin Flow from SwiftUI without leaking?
7. How do you find leaks on iOS?

---

## Exercises

1. **Swift cycles.** In a small iOS project, create a closure cycle, a strong delegate cycle, and
   a timer cycle. Find each one with the Memory Graph Debugger, and fix it.
2. **Cross-language leak.** Expose the `AppointmentStore` listener API from your KMP module. Create
   the leak from Swift, confirm it with the Memory Graph Debugger (the VM's `deinit` never runs),
   then fix it with `[weak self]` and an explicit `close()`.
3. **Flow bridge.** Add SKIE (or KMP-NativeCoroutines) and collect a `StateFlow` in SwiftUI with
   `.task { }`. Verify that the Kotlin collection stops when the view disappears (a log in
   `onCompletion`).
4. **Instruments.** Profile the iOS app's appointment list with the Allocations instrument, using
   generations between opening and closing the screen 10 times.

---

## Resources (with what you'll learn there)

### Official documentation
- **The Swift Programming Language: Automatic Reference Counting**: https://docs.swift.org/swift-book/documentation/the-swift-programming-language/automaticreferencecounting/
  - Strong, weak and unowned references, cycles between classes, and closure capture lists.
- **Kotlin/Native memory management**: https://kotlinlang.org/docs/native-memory-manager.html
  - The current GC, tuning, monitoring, and Swift/ObjC interop memory rules.
- **Kotlin/Native: Integration with Swift/Objective-C ARC**: https://kotlinlang.org/docs/native-arc-integration.html
  - How Kotlin and ARC references interact, deinitializers, and cycles across the boundary.
- **Migrating to the new Kotlin/Native memory manager**: https://kotlinlang.org/docs/native-migration-guide.html
  - Why freezing was removed, and what changed.
- **Xcode: Diagnosing memory, thread, and crash issues early / Memory Graph Debugger**: https://developer.apple.com/documentation/xcode/gathering-information-about-memory-use
  - Using the memory graph and Instruments to find leaks.
- **Apple: Reducing your app's memory use / responding to memory warnings**: https://developer.apple.com/documentation/xcode/reducing-your-app-s-memory-use
  - Memory limits, jetsam, and footprint reduction on iOS.
- **SKIE**: https://skie.touchlab.co/ and **KMP-NativeCoroutines**: https://github.com/rickclephas/KMP-NativeCoroutines
  - Bridging Flows and suspend functions to Swift with cancellation.

### Articles and talks (search by exact title)
- **"Swift memory management: weak, unowned and capture lists"** (Swift by Sundell / Hacking with Swift; search by title)
  - Clear examples of cycles and fixes in modern Swift.
- **"Kotlin/Native memory management: the new memory manager"** (Kotlin blog announcements)
  - The design of the new MM and its performance.
- **"Kotlin Multiplatform for iOS developers: memory and concurrency"** (Touchlab blog)
  - Practical interop advice from a team that builds KMP tools.
- **WWDC sessions: "Detect and diagnose memory issues"** (WWDC21) and **"iOS memory deep dive"** (WWDC18)
  - Apple's own explanations of footprint, dirty memory, and leak tools.

---

## Checklist

- [ ] I understand ARC, cycles, and weak vs unowned
- [ ] I know the current Kotlin/Native memory manager (no freezing)
- [ ] I prevent cross-language cycles with weak captures and explicit close APIs
- [ ] I collect Kotlin Flows from Swift with cancellation
- [ ] I can find leaks with Xcode's Memory Graph and Instruments

## My notes

_Write your 5-line summary here after finishing the file._
