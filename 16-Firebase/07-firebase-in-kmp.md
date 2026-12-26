# Firebase in Kotlin Multiplatform

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 14 file 01 (KMP), files 01–06 of this phase; a Mac for the iOS parts

## Why it matters

If MedicaLab's data layer is shared through KMP (Phase 14), and that data layer uses Firebase
(Auth, Firestore, Realtime Database, Remote Config, Storage, Functions), then **Firebase must be
reachable from `commonMain`**. Google's official Firebase SDKs are separate **Android (Kotlin/Java)**
and **iOS (Swift/Objective-C)** SDKs, so you need a strategy:
1. use the community **GitLive Firebase Kotlin SDK**,
2. **wrap** the native SDKs behind your own interfaces,
3. or **mix** the two.

Crash reporting from shared Kotlin code on iOS also needs special handling.

(As of this writing there's **no official Google Firebase SDK for KMP**. Check the Firebase
roadmap and release notes, because this may change.)

---

## 1. Option A: the GitLive Firebase Kotlin SDK

**`dev.gitlive:firebase-*`** (open source, by GitLive) exposes a **Kotlin-first, coroutine-based
API in common code**. Underneath, it calls the official Android SDK on Android and the official
iOS SDK on iOS (and the JS SDK on web).

Supported modules (check the README for each module's completeness):
- auth,
- firestore,
- database,
- functions,
- storage,
- config (Remote Config),
- messaging (limited),
- crashlytics,
- analytics,
- installations,
- perf,
- app check.

```kotlin
// shared/build.gradle.kts
kotlin {
    sourceSets {
        commonMain.dependencies {
            implementation("dev.gitlive:firebase-auth:2.x.x")
            implementation("dev.gitlive:firebase-firestore:2.x.x")
            implementation("dev.gitlive:firebase-database:2.x.x")
            implementation("dev.gitlive:firebase-config:2.x.x")
            implementation("dev.gitlive:firebase-functions:2.x.x")
        }
    }
}
// Android app: still applies google-services plugin + google-services.json
// iOS app: adds the official Firebase iOS SDK (SPM/CocoaPods) + GoogleService-Info.plist, and calls FirebaseApp.configure()
```

```kotlin
// commonMain — one implementation for both platforms
import dev.gitlive.firebase.Firebase
import dev.gitlive.firebase.firestore.*
import dev.gitlive.firebase.auth.auth

@Serializable                                              // GitLive uses kotlinx.serialization for (de)serialization
data class ThreadDto(
    val clinicId: String = "",
    val participants: List<String> = emptyList(),
    val lastMessage: String = "",
    val updatedAt: Timestamp? = null,
)

class FirestoreThreadRepository(
    private val db: FirebaseFirestore = Firebase.firestore,
) : ThreadRepository {

    override fun observeThreads(uid: String): Flow<List<Thread>> =
        db.collection("threads")
            .where { "participants" contains uid }
            .orderBy("updatedAt", Direction.DESCENDING)
            .limit(30)
            .snapshots                                     // Flow<QuerySnapshot> in common code
            .map { snap -> snap.documents.map { it.data<ThreadDto>().toDomain(it.id) } }

    override suspend fun sendMessage(threadId: String, text: String) {
        val uid = Firebase.auth.currentUser?.uid ?: error("Not signed in")
        db.collection("threads").document(threadId).collection("messages").add(
            MessageDto(senderId = uid, text = text, createdAt = Timestamp.ServerTimestamp)   // server timestamp sentinel
        )
    }
}
```

```kotlin
// Remote Config in common code
val rc = Firebase.remoteConfig
rc.settings { minimumFetchInterval = 1.hours }
rc.setDefaults("chat_enabled" to false, "max_upload_mb" to 10)
rc.fetchAndActivate()
val chatEnabled: Boolean = rc["chat_enabled"]
```

**Pros:**
- **one shared implementation**, tested once,
- idiomatic coroutines and Flow,
- kotlinx.serialization models shared with your Ktor API layer.

**Cons and risks:**
- **a community project.** The API follows the official SDKs with a delay, and some features are
  missing per module or platform,
- **two native SDK versions to keep aligned** (the Android BoM and the iOS SPM version) with the
  GitLive version,
- debugging goes through a wrapper layer,
- iOS linking issues (static/dynamic frameworks, the CocoaPods vs SPM setup) take time to get
  right.
- **Mitigation:** depend on it **behind your own interfaces** (repositories), pin versions, and
  watch its release notes and issues.

---

## 2. Option B: wrap the native SDKs behind interfaces

Put **your own interfaces in `commonMain`** and implement them per platform with the official
SDKs:

```kotlin
// commonMain
interface RemoteFlagsSource {
    suspend fun refresh()
    fun getBoolean(key: String): Boolean
    fun getLong(key: String): Long
    val updates: Flow<Unit>
}
interface CrashReporter { fun log(msg: String); fun record(t: Throwable); fun setKey(k: String, v: String) }
interface AnalyticsTracker { fun event(name: String, params: Map<String, Any> = emptyMap()) }

// androidMain — official Android SDK
class AndroidRemoteFlags(private val rc: FirebaseRemoteConfig) : RemoteFlagsSource {
    override suspend fun refresh() { rc.fetchAndActivate().await() }
    override fun getBoolean(key: String) = rc.getBoolean(key)
    override fun getLong(key: String) = rc.getLong(key)
    override val updates: Flow<Unit> = callbackFlow {
        val reg = rc.addOnConfigUpdateListener(object : ConfigUpdateListener {
            override fun onUpdate(u: ConfigUpdate) { rc.activate().addOnCompleteListener { trySend(Unit) } }
            override fun onError(e: FirebaseRemoteConfigException) {}
        })
        awaitClose { reg.remove() }
    }
}
```

```swift
// iOS — official Firebase iOS SDK, implementing the Kotlin interface in Swift
import FirebaseRemoteConfig
import Shared

final class IosRemoteFlags: RemoteFlagsSource {
    private let rc = RemoteConfig.remoteConfig()
    func refresh() async throws { _ = try await rc.fetchAndActivate() }   // Kotlin suspend fun → Swift async (SKIE)
    func getBoolean(key: String) -> Bool { rc.configValue(forKey: key).boolValue }
    func getLong(key: String) -> Int64 { rc.configValue(forKey: key).numberValue.int64Value }
    // `updates`: expose a Kotlin-side MutableSharedFlow and have Swift call a `notifyUpdated()` method from addOnConfigUpdateListener
}
// At startup: pass IosRemoteFlags() into Koin (Phase 14 file 01, section on Swift-implemented interfaces)
```

**Pros:**
- **official SDKs**, with every feature available immediately,
- no extra dependency risk,
- the iOS team owns iOS integration in Swift.

**Cons:** two implementations to write and test for every capability.

**Good fit:**
- **thin, stable APIs** (analytics events, crash reporting, Remote Config reads, FCM token
  access),
- **platform-specific products** (FCM/APNs, In-App Messaging, App Check providers, Performance
  Monitoring auto-instrumentation) that you don't really share anyway.

---

## 3. Option C: a mix (the usual production answer)

| Capability | Recommended approach |
|---|---|
| Firestore / RTDB repositories (complex, shared logic) | GitLive in `commonMain` (or B, if you need features GitLive lacks) |
| Auth state and ID tokens for your Ktor API | GitLive auth, or a thin interface |
| Remote Config / feature flags | a thin interface (B) or GitLive. Expose a typed `FeatureFlags` in common code (file 04) |
| Analytics events | **interface (B)** with a shared tracking-plan object in common code |
| Crashlytics | **interface (B)** + **CrashKiOS** for iOS Kotlin crashes (section 4) |
| FCM / APNs / notifications UI | platform code (Android service, iOS AppDelegate), forwarding tokens and data to shared code |
| App Check, Performance, App Distribution, In-App Messaging | platform only |

In every case, **feature code depends on your interfaces** (`ThreadRepository`, `FeatureFlags`,
`CrashReporter`), never on Firebase types directly. Then you can switch between GitLive and native
implementations, or move a feature to your own backend, without touching ViewModels.

---

## 4. Crash reporting from shared Kotlin code on iOS

**The problem:** when Kotlin code throws on iOS and nothing catches it, Kotlin/Native terminates
the app. Crashlytics then sees a **generic crash in the Kotlin runtime** with a poor stack trace,
and the original Kotlin exception and its stack are lost.

**Solutions:**
- **CrashKiOS** (Touchlab) hooks Kotlin's unhandled exception handler on iOS and reports the
  **Kotlin exception with a proper, symbolicated Kotlin stack trace** to Crashlytics (or Bugsnag).
  It also lets you send non-fatal Kotlin exceptions.
- **Symbolication:** upload the **dSYM** of the shared framework (`Shared.framework.dSYM`) along
  with the app's dSYMs (Crashlytics' upload script/Run Script phase in Xcode, or the
  `upload-symbols` tool in CI).
- **Kermit** (Touchlab's KMP logger) has a Crashlytics writer, so shared-code logs become
  Crashlytics breadcrumbs on both platforms.
- **Suspend functions called from Swift:** without `@Throws` or SKIE, exceptions crossing into
  Swift crash the app. SKIE (Phase 14, file 01) turns suspend functions into Swift `async throws`.
  Otherwise, annotate public APIs with `@Throws(Exception::class)`, and catch errors in Swift.

```kotlin
// iosMain — install at startup (CrashKiOS API names: check its README for the current version)
fun initCrashReporting() {
    enableCrashlytics()                       // CrashKiOS: route unhandled Kotlin exceptions to Crashlytics
    setCrashlyticsUnhandledExceptionHook()
}
```

---

## 5. Project setup and practical tips

- **Two config files, one project per environment:** `google-services.json` (Android) and
  `GoogleService-Info.plist` (iOS) for each of dev/staging/prod (file 01). On iOS, select the plist
  per Xcode configuration (a build phase copies the right one).
- **Initialize Firebase on each platform** before shared code uses it: `Firebase.initialize(context)`
  (Android, usually automatic via a content provider) and `FirebaseApp.configure()` in the iOS
  `AppDelegate`/`App.init`.
- **Emulators from common code:** with GitLive, call `Firebase.firestore.useEmulator(host, port)`
  in common setup code, where the host comes from a platform `expect val emulatorHost: String`
  (`10.0.2.2` on the Android emulator, `localhost` on the iOS simulator).
- **Tests:**
  - `commonTest` with **fakes** for your interfaces (fast and deterministic),
  - a small set of **integration tests against the Emulator Suite** on JVM/Android (and on the iOS
    simulator in CI if you use GitLive),
  - security rules tests stay in Node (file 06).
- **Serialization:** GitLive uses kotlinx.serialization. Use explicit field names
  (`@SerialName`), default values for missing fields, and **`encodeDefaults` awareness** (default
  values may not be written to the document).
- **Timestamps:** use Firebase `Timestamp` in DTOs, and map to `kotlinx.datetime.Instant` in your
  domain models.
- **Versions:** pin the GitLive version, the Android BoM and the iOS SDK together. Note the
  combination in an ADR, and test upgrades on both platforms before merging.

---

## Pitfalls

1. Firebase types leaking into ViewModels and domain code (hard to test and replace).
2. Assuming GitLive covers every feature of every product on every platform.
3. Mismatched GitLive / Android BoM / iOS SDK versions.
4. Uncaught Kotlin exceptions on iOS without CrashKiOS (useless crash reports).
5. Missing the shared framework's dSYM upload.
6. Swift calling Kotlin suspend functions without `@Throws`/SKIE (crashes on errors).
7. A different Firebase project per platform by mistake (an Android dev build talking to the iOS
   prod project).
8. Trying to share FCM/APNs handling instead of forwarding tokens and data from platform code.

---

## Interview questions

1. How do you use Firebase from KMP shared code? Compare GitLive with native wrappers.
2. Which Firebase capabilities would you share, and which would you keep platform-specific?
3. How do you get useful crash reports for Kotlin exceptions on iOS?
4. How do you structure interfaces so you could move from Firestore to your own backend later?
5. How do you test shared Firebase-backed repositories?

---

## Exercises

1. **Shared chat repository.** Move the Firestore chat repository (file 02) into `commonMain` with
   GitLive behind a `ThreadRepository` interface. Run it from the Android app and the iOS app
   (SwiftUI via SKIE, Phase 14).
2. **Native wrappers.** Implement `RemoteFlagsSource`, `AnalyticsTracker` and `CrashReporter` with
   official SDKs on Android (Kotlin) and iOS (Swift implementing the Kotlin interfaces), and
   inject them via Koin.
3. **iOS crash reporting.** Integrate CrashKiOS and Kermit's Crashlytics writer. Throw an exception
   from shared code on iOS, and verify a readable Kotlin stack trace in Crashlytics (with the dSYM
   uploaded).
4. **Emulator integration tests.** Write `commonTest` tests with fakes, plus JVM/Android
   integration tests of the shared repository against the Firestore and Auth emulators.
5. **Decision ADR.** Write an ADR "Firebase access strategy in KMP": options A/B/C, your choice per
   capability, version pinning, and exit strategy.

---

## Resources (with what you'll learn there)

### Libraries and official docs
- **GitLive Firebase Kotlin SDK**: https://github.com/GitLiveApp/firebase-kotlin-sdk
  - Supported modules and their API coverage per platform, setup for Android/iOS/JS, and
    serialization details. **Read the README's coverage tables before committing to it.**
- **Firebase Apple platforms setup**: https://firebase.google.com/docs/ios/setup
  - Adding the iOS SDK with Swift Package Manager, `GoogleService-Info.plist`, and
    `FirebaseApp.configure()`.
- **Crashlytics for Apple: upload dSYMs**: https://firebase.google.com/docs/crashlytics/ios/get-deobfuscated-reports
  - Getting readable stack traces, including for frameworks.
- **CrashKiOS**: https://github.com/touchlab/CrashKiOS and **Kermit**: https://kermit.touchlab.co/
  - Kotlin crash reporting on iOS (Crashlytics/Bugsnag), and multiplatform logging with a
    Crashlytics writer.
- **SKIE**: https://skie.touchlab.co/
  - Swift-friendly suspend functions (async throws) and Flows for your Firebase-backed shared
    APIs.
- **Kotlin docs: Objective-C/Swift interop, exceptions and `@Throws`**: https://kotlinlang.org/docs/native-objc-interop.html#errors-and-exceptions
  - How Kotlin exceptions cross into Swift, and why unannotated exceptions crash.

### Articles and talks (search by exact title)
- **"Firebase in Kotlin Multiplatform"** / **"Using Firebase with KMP"** (Touchlab blog, GitLive blog, droidcon talks)
  - Real setups, linking pitfalls, and when to wrap native SDKs.
- **"Crash reporting in Kotlin Multiplatform"**, Touchlab blog
  - Why iOS Kotlin crashes need special handling, and how CrashKiOS works.
- **Firebase GitHub issues/roadmap for "Kotlin Multiplatform"** (firebase-android-sdk and firebase-ios-sdk repos)
  - The current official status of KMP support. Check before starting new projects.

---

## Checklist

- [ ] I can compare GitLive, native wrappers, and a mixed strategy
- [ ] A shared Firestore repository runs on Android and iOS
- [ ] Analytics, Crashlytics and flags are behind interfaces, with native implementations
- [ ] Kotlin crashes on iOS are readable in Crashlytics
- [ ] Shared repositories have fake-based tests and emulator integration tests

## My notes

_Write your 5-line summary here after finishing the file._
