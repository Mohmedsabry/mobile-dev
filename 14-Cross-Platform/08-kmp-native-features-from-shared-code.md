# Native Features from Shared Code: Push, Permissions, Location, Camera, Biometrics and Payments

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01, 02 and 05, Phase 2 files 04 (permissions) and 07 (notifications), Phase 17 (platform features)

## Why it matters

Shared business logic is easy. Real apps also need **device features**: push notifications,
runtime permissions, location, the camera, biometrics, payments and the file system. These APIs are
completely different on Android and iOS, and they're where KMP projects get messy.

The goal is to keep the **decisions** in shared code ("ask for location only when the doctor opens
the clinic map", "lock the app after 5 minutes") and put the **platform calls** behind small,
well-tested interfaces. This file shows the patterns and the libraries, plus where to stop sharing.

---

## 1. Three ways to reach a platform API

| Pattern | When to use | Example |
|---|---|---|
| **`expect`/`actual` functions or classes** | small, stateless, same shape on both platforms | `expect fun currentLocale(): String`, `expect fun randomUuid()` |
| **Interface in `commonMain`, implementations injected per platform** | anything with state, lifecycle, or that needs `Context` / `UIViewController` | `LocationProvider`, `BiometricAuthenticator`, `PushTokenSource` |
| **Implemented in Swift, passed into Kotlin** | the iOS SDK is Swift-only, or the iOS team prefers Swift | a Swift class conforming to a Kotlin interface, given to Koin at startup |

**Interfaces + DI win in most cases.** They're easy to fake in `commonTest`, they can be
implemented in Swift, and they avoid the "`actual` class needs a `Context`" problem.

```kotlin
// commonMain
interface LocationProvider {
    suspend fun current(): GeoPoint?                 // null = unavailable / denied
    fun updates(intervalMs: Long): Flow<GeoPoint>
}
```

```swift
// iOS: implement the Kotlin interface in Swift (exported as a protocol)
final class IosLocationProvider: NSObject, LocationProvider, CLLocationManagerDelegate {
    func current() async throws -> GeoPoint? { /* CLLocationManager.requestLocation() */ }
    func updates(intervalMs: Int64) -> Kotlinx_coroutines_coreFlow { /* SKIE makes this easier */ }
}
// startKoin { modules(sharedModules + module { single<LocationProvider> { IosLocationProvider() } }) }
```

- A Kotlin `suspend` interface function becomes `async throws` in Swift. Implementing **Flows** in
  Swift is awkward. Prefer callbacks or `suspend` functions in interfaces meant to be implemented in
  Swift, and build the Flow on the Kotlin side with `callbackFlow`.

---

## 2. Permissions

Android and iOS permissions differ in **names, timing and states**:
- Android has "denied" and "permanently denied" (`shouldShowRequestPermissionRationale`).
- iOS asks **only once** per permission. After that, the user must go to Settings. iOS also has
  states like "provisional" (notifications) and "approximate location".

```kotlin
// commonMain
enum class Permission { Camera, Location, Notifications, Bluetooth }
enum class PermissionState { Granted, Denied, DeniedForever, NotDetermined }

interface PermissionsController {
    suspend fun state(p: Permission): PermissionState
    suspend fun request(p: Permission): PermissionState   // needs an Activity / UIViewController
    fun openAppSettings()
}
```

- **Libraries:** `moko-permissions` (also works with Compose Multiplatform) and **Calf** (Compose
  Multiplatform permission and file pickers). Check that they're maintained for your Kotlin version
  before adopting.
- **The UI decides when to ask.** Shared code exposes state ("we need location to show nearby
  clinics"), and the screen shows the rationale before calling `request`. This is the same rule as
  Phase 2 file 04.
- **iOS needs usage strings** in `Info.plist` (`NSCameraUsageDescription`,
  `NSLocationWhenInUseUsageDescription`). A missing string **crashes the app** when the permission
  is requested, and App Review rejects vague texts (file 04).

---

## 3. Push notifications

| Part | Android | iOS | Shared? |
|---|---|---|---|
| Token | FCM token | APNs device token (or an FCM token via the Firebase iOS SDK) | **register the token with your backend in shared code** |
| Receiving | `FirebaseMessagingService` | `UNUserNotificationCenter` delegate, `application(_:didReceiveRemoteNotification:)` | **payload parsing and routing** |
| Display | `NotificationCompat`, channels | the system shows alert pushes; Notification Service Extension for rich pushes | no |
| Tap → screen | `PendingIntent` → deep link | `userNotificationCenter(_:didReceive:)` → deep link | **deep link parsing** |

```kotlin
// commonMain
@Serializable
data class PushPayload(val type: String, val appointmentId: String? = null, val clinicId: String? = null)

class PushRouter(private val tokens: PushTokenApi) {
    suspend fun onNewToken(token: String, platform: Platform) = tokens.register(token, platform)
    fun route(data: Map<String, String>): DeepLink? = when (data["type"]) {
        "appointment_cancelled" -> data["appointmentId"]?.let { DeepLink.Appointment(it) }
        "new_booking"           -> data["clinicId"]?.let { DeepLink.ClinicCalendar(it) }
        else -> null                                     // unknown types are ignored, never crash
    }
}
```

- **KMPNotifier** and similar libraries wrap FCM on both platforms. Firebase itself has no official
  KMP SDK. The GitLive Firebase SDK is a community wrapper (Phase 16 file 07).
- **Medical privacy:** don't put patient names or diagnoses in push payloads. Send an ID and
  fetch the details after the app opens (Phase 8, Phase 2 file 07).

---

## 4. Location and maps

- The **location logic** (distance to the clinic, "is the doctor near the clinic", geofence rules)
  is shared.
- **Getting** locations: `FusedLocationProviderClient` on Android, `CLLocationManager` on iOS,
  behind `LocationProvider`.
- **Maps UI** stays native. Google Maps on Android, MapKit (or the Google Maps iOS SDK) on iOS. With
  Compose Multiplatform, embed them through `UIKitView` / `AndroidView` (file 02, Phase 17 file 02).
- **Background location** is much stricter on iOS ("Always" permission, a blue status bar
  indicator, App Review questions). Avoid it unless the feature really needs it.

---

## 5. Camera, files and media

- **Pickers** (gallery, documents) are the easy part: each platform has a system picker
  (`PickVisualMedia`, `PHPickerViewController`), wrapped by libraries like Calf or FileKit.
- **Live camera** (scanning a prescription, a QR code for check-in): CameraX on Android and
  AVFoundation on iOS. Keep it native, and share only the result handling ("parse this QR content").
- **Files:** use **okio** or kotlinx-io paths in common code. Get the base directories (cache,
  documents) from each platform.
- **Images:** pass bytes (`ByteArray`) or file paths across the boundary, not `Bitmap` / `UIImage`.
  Downscale on the platform side before sending images to shared code (Phase 18 file 06).

---

## 6. Biometrics and secure actions

```kotlin
// commonMain
interface BiometricAuthenticator {
    suspend fun isAvailable(): Boolean
    suspend fun authenticate(reason: String): BiometricResult   // Success / Cancelled / Failed / Unavailable
}
// Android: BiometricPrompt (+ CryptoObject for real key protection) — Phase 17 file 09
// iOS:     LAContext.evaluatePolicy(.deviceOwnerAuthenticationWithBiometrics)
//          + Keychain items with SecAccessControl (.biometryCurrentSet) for real key protection
```

- **The shared rule** ("require biometrics before showing patient records after 5 minutes in the
  background") lives in common code with an injected clock.
- Checking only `authenticate() == Success` isn't secure on its own. For real protection, bind a
  key to biometrics (Android `CryptoObject`, iOS Keychain access control). That part is
  platform-specific.
- iOS requires `NSFaceIDUsageDescription` in `Info.plist`.

---

## 7. Payments and in-app purchases

- **Store rules differ:** Google Play Billing vs StoreKit 2. Both stores require their own billing
  for digital goods. Physical services (a doctor consultation) can usually use an external payment
  provider. Check the current rules for your category and region (Phase 17 file 03).
- **Share:** the product catalog from your backend, entitlement logic ("is the premium plan active"),
  and server verification calls.
- **Keep native:** the purchase flows themselves (`BillingClient`, `Product.purchase()`), or use a
  cross-platform SDK such as **RevenueCat**, which has a KMP SDK.
- **Payment provider SDKs** (Paymob, Stripe) usually have separate Android and iOS SDKs. Wrap them
  behind a `PaymentSheet` interface, and keep HMAC verification on your server (Phase 8 file 05).

---

## 8. Where to draw the line

| Keep in shared code | Keep native |
|---|---|
| decisions, rules, state machines | anything with UI from the OS (prompts, pickers, camera preview, maps) |
| payload parsing, deep link routing | OS service classes (`FirebaseMessagingService`, app delegates, extensions) |
| backend calls (token registration, verification) | SDKs with no KMP version, and SDKs that change often |
| timeouts, retries, privacy rules | platform-specific security (key binding, Keychain access control) |

If a wrapper interface needs **more than about 5 methods**, or mirrors a platform SDK one-to-one,
you're probably sharing too much. Share the result, not the SDK.

---

## Pitfalls

- `actual class` that needs a `Context` or `UIViewController` (use injected interfaces).
- Asking for iOS permissions too early (you only get one chance).
- Missing `Info.plist` usage strings (crash plus App Review rejection).
- Flow-returning interfaces implemented in Swift (painful; use callbacks or `suspend`).
- Patient data in push payloads.
- Passing `Bitmap` / `UIImage` or huge images through shared code.
- Treating a biometric "success" boolean as real security.
- Wrapping every method of a third-party SDK instead of the few results you need.

---

## Interview questions

1. `expect`/`actual` vs interfaces with DI: when do you use each?
2. How do you implement a Kotlin interface in Swift, and what are the limits?
3. How do Android and iOS permissions differ, and how do you model them in shared code?
4. Which parts of push notifications can be shared?
5. How would you share biometric lock logic while keeping it secure?
6. How do store payment rules affect a KMP payment design?
7. How do you decide when to stop wrapping a platform SDK?

---

## Exercises

1. **Location.** Define `LocationProvider` in common code, implement it in Kotlin on Android and
   in Swift on iOS, and write shared "nearest clinic" logic with fake locations in `commonTest`.
2. **Permissions.** Model `PermissionState` for camera and notifications, and build a shared
   rationale flow. Test the "denied forever → open settings" path on both platforms.
3. **Push routing.** Share `PushRouter` (token registration + deep link routing) between the apps.
   Send a test push with only an appointment ID and open the right screen on both.
4. **Biometric lock.** Implement the "lock after 5 minutes in background" rule in shared code with
   a fake clock, and the biometric prompt on each platform.
5. **Info.plist audit.** List every permission your iOS app uses and write clear usage strings in
   English and Arabic.

---

## Resources (with what you'll learn there)

### Official documentation
- **Kotlin Multiplatform: expected and actual declarations**: https://kotlinlang.org/docs/multiplatform/multiplatform-expect-actual.html
  - The rules of `expect`/`actual`, and the official advice to prefer interfaces in many cases.
- **Use platform-specific APIs (KMP)**: https://kotlinlang.org/docs/multiplatform/multiplatform-connect-to-apis.html
  - Patterns for calling platform APIs from shared code.
- **Apple: Requesting authorization for media capture / Core Location / User Notifications**: https://developer.apple.com/documentation/corelocation and https://developer.apple.com/documentation/usernotifications
  - The iOS permission models, states and delegate callbacks.
- **Apple: LocalAuthentication**: https://developer.apple.com/documentation/localauthentication
  - Face ID / Touch ID and binding Keychain items to biometrics.
- **Apple: StoreKit**: https://developer.apple.com/documentation/storekit
  - In-app purchases and subscriptions on iOS.
- **RevenueCat Kotlin Multiplatform SDK**: https://www.revenuecat.com/docs/getting-started/installation/kotlin-multiplatform
  - Cross-platform purchases and entitlements from shared code.

### Libraries and articles (search by exact title)
- **moko-permissions** (github.com/icerockdev/moko-permissions)
  - Shared permission requests, with Compose Multiplatform support.
- **Calf** (github.com/MohamedRejeb/Calf) and **FileKit** (github.com/vinceglb/FileKit)
  - Adaptive UI, permissions and file pickers for Compose Multiplatform.
- **KMPNotifier** (github.com/mirzemehdi/KMPNotifier)
  - FCM push notifications for Android and iOS from shared code.
- **GitLive Firebase Kotlin SDK** (github.com/GitLiveApp/firebase-kotlin-sdk)
  - A community KMP wrapper around the Firebase SDKs.
- **"Implementing Kotlin interfaces in Swift"** / **"Swift and Kotlin interop patterns"** (Touchlab blog)
  - Practical tips for Swift implementations injected into Kotlin.

---

## Checklist

- [ ] I prefer interfaces + DI for platform features, and know when `expect`/`actual` is enough
- [ ] I can implement a Kotlin interface in Swift and inject it
- [ ] I model permissions with all platform states and handle iOS's one-time prompt
- [ ] I share push parsing, routing and token registration, but keep OS services native
- [ ] My biometric and payment designs keep security and store rules platform-correct
- [ ] I know where to stop wrapping a platform SDK

## My notes

_Write your 5-line summary here after finishing the file._
