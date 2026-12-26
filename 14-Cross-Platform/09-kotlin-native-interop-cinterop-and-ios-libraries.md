# Kotlin/Native Interop: Calling iOS and C Libraries from Kotlin

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01, 03 and 08, Phase 18 file 11 (Swift ARC and Kotlin/Native memory)

## Why it matters

Kotlin/Native can call Apple frameworks (Foundation, UIKit, CoreLocation) **directly** from
`iosMain`, and it can call **C libraries** through cinterop. But it **can't call pure Swift code**,
and many modern iOS SDKs are Swift-only. Knowing how the interop layer works tells you:
- what you can write in Kotlin vs what must be written in Swift,
- how to use a third-party iOS SDK (Firebase, a payment SDK, a BLE library) from shared code,
- how Kotlin types appear in Swift, and why some APIs look ugly there,
- how memory and threads behave across the boundary.

---

## 1. How Kotlin/Native talks to the platform

```
Kotlin (iosMain) ──► Objective-C headers ──► Apple frameworks / ObjC libraries   (platform.* packages)
Kotlin (iosMain) ──► cinterop (.def file) ──► C libraries (SQLite, libsodium, your own C code)
Swift            ──► Objective-C header of your Kotlin framework ──► Kotlin code
Kotlin           ✗   pure Swift APIs (no @objc)  →  need a Swift/ObjC wrapper
```

- **Apple frameworks are pre-bound.** `import platform.Foundation.NSDate`,
  `import platform.UIKit.UIDevice`, and `import platform.CoreLocation.CLLocationManager` work out of
  the box in `iosMain`.
- **The bridge is Objective-C.** Kotlin sees the ObjC version of each API. Swift sees your Kotlin
  code through a generated ObjC header (this is why SKIE and Swift export exist, file 07).

```kotlin
// iosMain: calling Foundation directly
import platform.Foundation.NSUUID
import platform.Foundation.NSLocale
import platform.Foundation.currentLocale
import platform.Foundation.languageCode

actual fun randomUuid(): String = NSUUID().UUIDString()
actual fun deviceLanguage(): String = NSLocale.currentLocale.languageCode
```

---

## 2. Using third-party iOS libraries in `iosMain`

### Option A: SPM / CocoaPods dependency + cinterop (Objective-C compatible SDKs)
- **CocoaPods plugin** (`kotlin("native.cocoapods")`): declare `pod("FirebaseMessaging")`, and
  Kotlin generates bindings you can call from `iosMain`. It's mature, but CocoaPods itself is in
  maintenance mode, and its trunk is moving to read-only.
- **Swift Package Manager import** for KMP has been in development by JetBrains. Check the current
  status. Until it's stable, many teams use Option B.
- Works only for SDKs that **expose Objective-C** APIs (classes inheriting from `NSObject`, `@objc`
  methods).

### Option B: write the code in Swift and inject it (the most common in practice)
- Define an interface in `commonMain` (file 08), implement it in **Swift** inside the iOS app using
  the SDK directly, and inject it at startup.
- Works with **every** SDK, including pure Swift ones (many modern Apple and third-party APIs).
- The iOS team owns the Swift part, and there are no binding problems.

### Option C: an ObjC-compatible Swift wrapper
- Write a small Swift class marked `@objc` (an `NSObject` subclass) that wraps the Swift-only API,
  build it as a framework, and cinterop it. More setup than Option B. It's useful when the shared
  code must call the SDK itself (for example a shared library used by several apps).

**Rule of thumb:** for app code, Option B. For a reusable KMP library, Option A (if the SDK is ObjC
compatible) or C.

---

## 3. cinterop for C libraries

```
# src/nativeInterop/cinterop/sodium.def
headers = sodium.h
package = medica.crypto.sodium
staticLibraries = libsodium.a
libraryPaths.ios_arm64 = libs/ios-arm64
libraryPaths.ios_simulator_arm64 = libs/ios-simulator-arm64
```

```kotlin
// build.gradle.kts
iosArm64 { compilations.getByName("main").cinterops.create("sodium") }

// iosMain: C API with explicit memory management
import kotlinx.cinterop.*
import medica.crypto.sodium.*

@OptIn(ExperimentalForeignApi::class)
fun randomBytes(size: Int): ByteArray = ByteArray(size).apply {
    usePinned { pinned -> randombytes_buf(pinned.addressOf(0), size.convert()) }   // pin: GC must not move it
}
```

- `memScoped { alloc<...>() }` allocates native memory that's freed at the end of the block.
- `usePinned` stops the GC from moving a Kotlin array while C code uses its address.
- `CPointer`, `CValue`, `convert()` (size types differ by platform) and `@ExperimentalForeignApi`
  are the tools you'll see.
- **Use cases:** sharing a C/C++ library between Android (JNI/NDK) and iOS (cinterop). Examples: an
  image codec, a crypto library, a signal processing algorithm for medical device data (Phase 17
  file 08). For C++, you need a C wrapper (`extern "C"`).

---

## 4. How Kotlin looks from Swift (and how to make it nicer)

| Kotlin | Swift (through ObjC) | Fix |
|---|---|---|
| `suspend fun` | `async throws` function (or completion handler) | `@Throws`; SKIE for cancellation support |
| `Flow<T>` | an opaque `Kotlinx_coroutines_coreFlow` | SKIE (`AsyncSequence`), KMP-NativeCoroutines |
| `sealed class` / `sealed interface` | class hierarchy, no exhaustive `switch` | SKIE (Swift enums), or a `when`-like helper |
| `enum class` | a class with static instances | SKIE (real Swift enums) |
| generics on interfaces / functions | lost (ObjC supports generics on classes only) | concrete types at the API boundary |
| default arguments | not available | SKIE, or overloads / builder functions |
| top-level functions | `FileNameKt.function()` | put them in objects, or use SKIE |
| `Int`, `Long` | `Int32`, `Int64` (`KotlinInt` when boxed/nullable) | use non-null primitives at the boundary |
| `List<T>` | `[T]` (NSArray bridge) | fine; avoid huge lists in hot paths |

- `@ObjCName("Appointment", swiftName = "Appointment")` renames things for Swift.
- `@HiddenFromObjC` hides internal APIs, which also shrinks headers and speeds up builds (file 06).
- `@ShouldRefineInSwift` hides an API so you can write a nicer Swift wrapper with the same name.
- **Review the generated header** (`shared.framework/Headers/shared.h`) or the Swift interface in
  Xcode regularly. It's the real public API for the iOS team.

---

## 5. Memory and threads across the boundary

- **Kotlin/Native's GC** (tracing, the "new memory manager" since Kotlin 1.7.20) manages Kotlin
  objects. **Swift and ObjC use ARC** (reference counting). Objects that cross the boundary are
  tracked by both (Phase 18 file 11).
- **Retain cycles across the boundary** (a Swift closure capturing `self` stored in a Kotlin object,
  which references the Swift object back) may never be freed. Use `[weak self]` in Swift closures
  you pass to Kotlin.
- **Kotlin objects held by Swift** stay alive until Swift releases them **and** the Kotlin GC runs.
  Memory may be released later than Swift developers expect.
- **Threads:** Kotlin objects can be shared between threads freely since the new memory manager (the
  old "freezing" model is gone). But UIKit must still be used on the **main thread**. Use
  `Dispatchers.Main` (which is the main queue on iOS).
- **Callbacks from Swift** may come on any queue. Hop to the right dispatcher before touching shared
  state.
- Tools: Xcode **Memory Graph** and **Instruments** (Allocations, Leaks), plus Kotlin/Native GC
  logging and signposts (Phase 18 file 11, file 11 of this phase).

---

## 6. Debugging and crash reports

- **Debugging Kotlin on iOS:** run from Android Studio / IntelliJ with the KMP plugin, or use the
  `xcode-kotlin` plugin in Xcode for breakpoints in Kotlin files (file 06).
- **Crashes:** an unhandled Kotlin exception becomes a crash with a Kotlin stack trace that crash
  reporters don't understand by default. Use **CrashKiOS** with Crashlytics or Bugsnag, and upload
  dSYMs for the Kotlin framework.
- **Symbolication:** release frameworks need dSYMs. Make sure your build produces and uploads them
  (file 04).

---

## Pitfalls

- Trying to call a pure Swift SDK from `iosMain` (it can't work; use Option B).
- Building on CocoaPods without a plan for its maintenance-mode status.
- Forgetting `usePinned` / `memScoped` with C APIs (crashes or leaks).
- Generic and default-argument-heavy public APIs that become unusable in Swift.
- Never looking at the generated Swift interface.
- Swift closures capturing `self` strongly when stored in Kotlin objects.
- Touching UIKit off the main thread from a Kotlin callback.
- Shipping without dSYMs and CrashKiOS (unreadable crash reports).

---

## Interview questions

1. How does Kotlin/Native call Apple frameworks, and why can't it call pure Swift code?
2. What are your options for using a third-party iOS SDK from shared code?
3. What is cinterop, and when would you use it?
4. How do Kotlin `Flow`, sealed classes and generics appear in Swift, and how do you improve them?
5. How do the Kotlin/Native GC and Swift ARC interact?
6. How do you get readable Kotlin crash reports on iOS?

---

## Exercises

1. **Foundation calls.** Implement `actual` functions for UUID, device language and time zone using
   `platform.Foundation` in `iosMain`.
2. **Swift-injected SDK.** Use a Swift-only API (for example `CryptoKit` hashing) from shared code
   by implementing a Kotlin interface in Swift.
3. **cinterop.** Bind a tiny C library (write your own `checksum.c`) with a `.def` file, call it
   from `iosMain` with `usePinned`, and call the same C code from Android through JNI.
4. **Swift API review.** Open the generated header for your shared module. List 5 APIs that look
   bad in Swift, and fix them with SKIE, `@ObjCName` or `@HiddenFromObjC`.
5. **Memory.** Create a retain cycle between a Swift closure and a Kotlin object on purpose. Find it
   with the Xcode Memory Graph, then fix it with `[weak self]`.

---

## Resources (with what you'll learn there)

### Official documentation
- **Interoperability with Swift/Objective-C**: https://kotlinlang.org/docs/native-objc-interop.html
  - The complete type mapping, naming annotations, exceptions and the limits of the ObjC bridge.
- **Interoperability with C (cinterop)**: https://kotlinlang.org/docs/native-c-interop.html
  - `.def` files, pointers, `memScoped`, `usePinned`, and C types in Kotlin.
- **CocoaPods overview and setup (KMP)**: https://kotlinlang.org/docs/multiplatform/multiplatform-cocoapods-overview.html
  - Adding pods to `iosMain` and integrating the framework with CocoaPods.
- **Adding iOS dependencies / SPM integration (KMP)**: https://kotlinlang.org/docs/multiplatform/multiplatform-ios-dependencies.html
  - Current options for iOS libraries in shared code.
- **Kotlin/Native memory management**: https://kotlinlang.org/docs/native-memory-manager.html
  - The GC, ARC integration, threads, and performance tuning.
- **Swift export**: https://kotlinlang.org/docs/native-swift-export.html
  - The direct Kotlin → Swift API path and its status.

### Tools and articles (search by exact title)
- **SKIE** (skie.touchlab.co)
  - Better Swift APIs for Flows, sealed classes, enums, default arguments and suspend cancellation.
- **KMP-NativeCoroutines** (github.com/rickclephas/KMP-NativeCoroutines)
  - An alternative way to use Kotlin Flows and suspend functions from Swift (Combine, async/await, RxSwift).
- **CrashKiOS** (github.com/touchlab/CrashKiOS)
  - Readable Kotlin crash reports in Crashlytics and Bugsnag.
- **"Kotlin/Native and Swift interop: what you need to know"** (Touchlab blog / KotlinConf talks)
  - Practical guidance on API design for Swift consumers.

---

## Checklist

- [ ] I can call Apple frameworks from `iosMain` and explain the ObjC bridge
- [ ] I can choose between CocoaPods/SPM cinterop, Swift injection and an ObjC wrapper for an iOS SDK
- [ ] I can bind and call a C library with cinterop safely
- [ ] I review and improve how my Kotlin API looks in Swift
- [ ] I understand GC/ARC interaction, retain cycles and main-thread rules across the boundary
- [ ] My iOS builds produce readable Kotlin crash reports

## My notes

_Write your 5-line summary here after finishing the file._
