# Remote Config, A/B Testing, FCM and In-App Messaging

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** file 01, Phase 9 file 03 (feature flags, staged rollouts), Phase 5 file 06 (push basics)

## Why it matters

These products let you **change app behavior without a release**:
- turn features on and off,
- roll out gradually,
- run experiments,
- reach users with push and in-app messages.

In a medical app this is powerful **and risky**: a bad flag can disable booking for everyone in
seconds. Seniors treat remote configuration as **production code**, with typed access, safe
defaults, rollout plans, and monitoring.

---

## 1. Remote Config fundamentals

### Concepts
- **Parameters:** key → value (string, number, boolean, JSON).
- **Default values in the app:** used before the first fetch, and when there's no network. **The
  app must work with defaults alone.**
- **Conditions:** serve different values by:
  - app version or build number,
  - platform,
  - country/language,
  - **user in random percentile** (gradual rollouts),
  - user properties / Analytics audiences,
  - Firebase Installation ID,
  - first-open date,
  - custom signals (set from the app, for example `clinicTier`).
- **Fetch → activate:** fetched values are stored but only take effect when **activated**.
  Decide *when* new values apply (immediately, or at the next app start for UI consistency).
- **Fetch throttling:** the default **minimum fetch interval is 12 hours**. Use a short interval
  only in debug builds. Too many fetches get throttled (`FirebaseRemoteConfigFetchThrottledException`).
- **Real-time Remote Config:** the client keeps a connection and gets notified when the template
  changes. That's great for **kill switches**.

### A typed, testable wrapper

```kotlin
// Never scatter getString("…") calls across the app — one typed facade
interface FeatureFlags {
    val chatEnabled: StateFlow<Boolean>
    val maxUploadMb: StateFlow<Int>
    val bookingKillSwitch: StateFlow<Boolean>
}

class RemoteConfigFeatureFlags(
    private val rc: FirebaseRemoteConfig,
    scope: CoroutineScope,
) : FeatureFlags {
    private val _values = MutableStateFlow(snapshot())

    override val chatEnabled = _values.map { it.chatEnabled }.stateIn(scope, SharingStarted.Eagerly, false)
    override val maxUploadMb = _values.map { it.maxUploadMb }.stateIn(scope, SharingStarted.Eagerly, 10)
    override val bookingKillSwitch = _values.map { it.bookingKillSwitch }.stateIn(scope, SharingStarted.Eagerly, false)

    init {
        rc.setConfigSettingsAsync(remoteConfigSettings {
            minimumFetchIntervalInSeconds = if (BuildConfig.DEBUG) 0 else 3600
        })
        rc.setDefaultsAsync(R.xml.remote_config_defaults)           // the same safe defaults as code

        scope.launch {
            runCatching { rc.fetchAndActivate().await() }           // at startup (non-blocking for UI)
            _values.value = snapshot()
        }
        // Real-time updates: activate immediately for kill switches
        rc.addOnConfigUpdateListener(object : ConfigUpdateListener {
            override fun onUpdate(update: ConfigUpdate) {
                rc.activate().addOnCompleteListener { _values.value = snapshot() }
            }
            override fun onError(error: FirebaseRemoteConfigException) { /* log non-fatal; keep current values */ }
        })
    }

    private fun snapshot() = Flags(
        chatEnabled = rc.getBoolean("chat_enabled"),
        maxUploadMb = rc.getLong("max_upload_mb").toInt().coerceIn(1, 50),   // validate! never trust remote values blindly
        bookingKillSwitch = rc.getBoolean("booking_kill_switch"),
    )
    private data class Flags(val chatEnabled: Boolean, val maxUploadMb: Int, val bookingKillSwitch: Boolean)
}
```

- **Test with a `FakeFeatureFlags`.** Screens shouldn't know Remote Config exists (Phase 4).
- **JSON parameters:** parse them with kotlinx.serialization, and fall back to defaults on parse
  errors.
- **Activation strategy:**
  - UI-shaping flags (a home layout): activate at the next cold start to avoid the UI changing
    under the user,
  - kill switches: activate immediately (real-time),
  - prices/limits: also enforce them **server side**.

### What not to put in Remote Config
- **Secrets** (any client can read every parameter it receives).
- **Security decisions** ("is this user allowed to read records?"). The server decides.
- **Large data** (template limits; use Firestore or files).
- PHI or per-user personal data.

### Server-side Remote Config
The Admin SDKs (Node.js, plus Python and others) can evaluate **server templates**, so your
backend reads the same flags (for example the booking kill switch also enforced in the API).

---

## 2. Rollouts and A/B Testing

### Remote Config rollouts
- Gradually increase the percentage of users who receive a new value (1% → 5% → 25% → 100%).
- **Integration with Crashlytics:** rollouts can annotate crash reports with the active rollout
  variant, so you can see whether crashes come from users who have the new flag. **Pause or roll
  back** if crash-free users drop.
- **This is a feature-flag rollout, separate from the Play staged rollout.** Use both: ship the
  code dark (flag off) with the Play staged rollout, then turn the flag on gradually.

### Firebase A/B Testing
- Experiments on **Remote Config parameters**, **FCM notification messages**, and **In-App
  Messaging campaigns**.
- **Setup:**
  - a target audience (app version, country, audience),
  - variants (control + 1..n),
  - **a primary goal metric** (an Analytics conversion event such as `appointment_booked`, or
    crash-free users, retention, revenue),
  - secondary metrics.
- **Statistics:** Firebase uses **Bayesian** inference and reports the probability of each
  variant beating the baseline. **Don't stop early** because one day looks good. Run at least a
  full week (weekday and weekend patterns) and until enough users are exposed.
- **Activation events:** count users in the experiment only when they reach the relevant screen
  (for example "opened the booking flow"). Otherwise many unexposed users dilute the result.
- **Good experiments:**
  - one clear hypothesis ("Showing the doctor's next available slot on the card increases
    bookings by 5%"),
  - one primary metric,
  - guardrail metrics (crashes, cancellations),
  - **ethical limits**: no experiments that change medical information or safety-related behavior.
- **Roll out the winner** from the console, then **clean up the flag in code** later (flag debt
  is real tech debt).

---

## 3. Firebase Cloud Messaging on the client

(The server side, at scale, was in Phase 11, file 06. Here is the app side.)

```kotlin
class MedicaMessagingService : FirebaseMessagingService() {

    override fun onNewToken(token: String) {
        // Token can change: reinstall, restore, data clear, token rotation. Upload it (WorkManager for reliability).
        TokenUploadWorker.enqueue(applicationContext, token)
    }

    override fun onMessageReceived(message: RemoteMessage) {
        // Called for: data messages (foreground/background) and notification messages ONLY when app is in foreground.
        val type = message.data["type"] ?: return
        when (type) {
            "appointment_changed" -> {
                // Don't put medical details in the payload; fetch with auth instead (keep it short: ~10–20 s budget)
                SyncWorker.enqueueExpedited(applicationContext, appointmentId = message.data["appointmentId"])
                showNotification(
                    title = getString(R.string.notif_appointment_updated),     // localized on the device (EN/AR/FR)
                    deepLink = "medicalab://appointments/${message.data["appointmentId"]}",
                )
            }
            "queue_turn_soon" -> showQueueNotification(message.data)
        }
    }
}
```

```xml
<service android:name=".push.MedicaMessagingService" android:exported="false">
    <intent-filter><action android:name="com.google.firebase.MESSAGING_EVENT" /></intent-filter>
</service>
<meta-data android:name="com.google.firebase.messaging.default_notification_channel_id" android:value="appointments" />
<meta-data android:name="com.google.firebase.messaging.default_notification_icon" android:resource="@drawable/ic_stat_medicalab" />
```

### Message types and delivery
| | Notification message | Data message |
|---|---|---|
| App in background/killed | **the system displays it** (your code isn't called). Tapping opens the launcher activity with extras | `onMessageReceived` is called |
| App in foreground | `onMessageReceived` | `onMessageReceived` |
| Control | low (title/body/image/channel from the server) | full (you build the notification: localized, grouped, actions) |

- **Recommendation:** use **data messages** (or both, carefully) when you need localization,
  grouping, actions, or privacy-preserving content fetched after receipt.
- **Priority:** `high` only for time-sensitive, user-visible messages. Android may **deprioritize**
  high-priority messages from apps that don't show notifications for them.
- **Doze and App Standby buckets** delay normal-priority messages. **Background restrictions**
  (user-restricted apps, some OEM battery savers) can block delivery. Always **sync on app open**
  as a safety net.
- **Android 13+:** the `POST_NOTIFICATIONS` runtime permission. Ask in context ("Get a reminder
  before your appointment?"), and handle denial gracefully. Use **notification channels** per
  category (appointments, chat, marketing) so users can mute marketing but keep reminders.
- **Topics:** `Firebase.messaging.subscribeToTopic("clinic_c_12_news")` is fine for broadcast
  content. **Never use topics for private data** (anyone can subscribe to a topic name).
- **Tokens:**
  - get one with `Firebase.messaging.token.await()`,
  - upload it on change, and periodically (for example monthly) to keep it fresh,
  - delete it on logout (`deleteToken()`), and unlink it server side, so the next user of a shared
    device doesn't get the previous user's notifications.
- **Testing:** send test messages from the console's Messaging composer to a token, and test
  background/killed/Doze states (`adb shell dumpsys deviceidle force-idle`).

---

## 4. Firebase In-App Messaging (FIAM)

- **Campaigns shown inside the app** (modal, banner, card, image-only), designed in the console,
  **triggered by Analytics events** (`app_open`, `appointment_booked`, custom events), targeted by
  audience, app version or user property.
- Use cases: announcing features ("Video consultations are here"), onboarding nudges, surveys.
- **Control it in code:**
  - `Firebase.inAppMessaging.setMessagesSuppressed(true)` during sensitive flows (booking,
    payment, viewing results),
  - trigger contextually with `triggerEvent("viewed_results")`,
  - listen to clicks and impressions,
  - or provide a **custom display** that uses your design system (newdesign) so messages look
    native.
- **A/B test campaigns** (which message increases feature adoption).
- **Respect users:** limit frequency, never interrupt clinical flows, and make messages
  dismissible and accessible (TalkBack, font scaling). The default UI may not follow your
  accessibility standards, which is another reason for a custom display.
- **Status note:** In-App Messaging has seen little new development. Check its current status, and
  consider a Remote Config + custom UI approach for full control.

---

## Pitfalls

1. The app breaks when Remote Config hasn't fetched yet (missing or unsafe defaults).
2. `getString("key")` scattered everywhere, with typos and no validation.
3. A minimum fetch interval of 0 in release builds (throttling, wasted battery).
4. Secrets or authorization decisions in Remote Config.
5. Flipping a risky flag to 100% without a staged rollout and crash monitoring.
6. Stopping A/B tests early. No activation event. No guardrail metrics.
7. Medical details in push payloads. Private data on topics.
8. Not deleting FCM tokens on logout (wrong user notified).
9. Expecting `onMessageReceived` for notification messages in the background.
10. Flags that are never removed (flag debt).

---

## Interview questions

1. How does Remote Config fetch/activate work? How do you decide when values apply?
2. How do you design a safe kill switch for booking?
3. What must never go into Remote Config?
4. Feature-flag rollouts vs Play staged rollouts: how do they work together?
5. How do you run a valid A/B test (metrics, duration, activation events)?
6. Notification vs data messages: behavior in foreground and background?
7. Why might push messages be delayed or not delivered, and how do you compensate?
8. How do you handle FCM tokens across logout and multiple users?

---

## Exercises

1. **Typed flags.** Implement `FeatureFlags` with defaults XML, validation, real-time updates for
   `booking_kill_switch`, and a fake for tests. Show a friendly "Booking is temporarily
   unavailable" state when the kill switch is on, and enforce the same flag in the Ktor API.
2. **Rollout drill.** Put the chat feature behind `chat_enabled`, roll it out to 5% → 25% →
   100% with Crashlytics rollout annotations, and practice a rollback.
3. **A/B test.** Design (and run on a test project) an experiment on the doctor card layout with
   primary metric `appointment_booked`, the activation event `doctor_list_viewed`, and a
   guardrail of crash-free users. Write the hypothesis and the decision rule up front.
4. **FCM client.** Implement the messaging service with data messages, localized notifications,
   channels, deep links, token upload with WorkManager, and token deletion on logout. Test the
   foreground, background, killed and Doze states.

---

## Resources (with what you'll learn there)

### Official documentation
- **Remote Config (Android)**: https://firebase.google.com/docs/remote-config/get-started?platform=android
  - Defaults, fetch/activate, throttling, real-time listeners, and conditions.
- **Remote Config loading strategies**: https://firebase.google.com/docs/remote-config/loading
  - Activate on next load vs immediately vs loading screen, with the trade-offs of each.
- **Real-time Remote Config**: https://firebase.google.com/docs/remote-config/android/real-time
  - How updates are pushed, and handling `ConfigUpdate`.
- **Remote Config rollouts**: https://firebase.google.com/docs/remote-config/rollouts and **Crashlytics integration**
  - Gradual rollouts and seeing rollout variants in crash reports.
- **Server-side Remote Config**: https://firebase.google.com/docs/remote-config/server
  - Evaluating templates in your backend with the Admin SDK.
- **Firebase A/B Testing**: https://firebase.google.com/docs/ab-testing
  - Creating experiments for Remote Config, FCM and In-App Messaging, plus activation events and
    result interpretation (Bayesian).
- **FCM: Receive messages in an Android app**: https://firebase.google.com/docs/cloud-messaging/android/receive and **message types**: https://firebase.google.com/docs/cloud-messaging/customize-messages/set-message-type
  - Notification vs data messages, priority, TTL, and collapsible messages.
- **Best practices for FCM registration token management**: https://firebase.google.com/docs/cloud-messaging/manage-tokens
  - Freshness, stale token pruning, and deleting tokens.
- **Android: Notification runtime permission**: https://developer.android.com/develop/ui/views/notifications/notification-permission
  - When and how to ask for `POST_NOTIFICATIONS`.
- **Firebase In-App Messaging**: https://firebase.google.com/docs/in-app-messaging
  - Campaigns, triggers, suppression, and custom display.

### Articles and talks (search by exact title)
- **"Firebase Remote Config: best practices"** / **"Remote Config loading strategies"** (Firebase blog / Todd Kerpelman videos)
  - Why "activate on next load" avoids janky UI changes, and how to structure parameters.
- **"Trustworthy Online Controlled Experiments"** (Kohavi, Tang, Xu), book
  - The definitive guide to A/B testing: metrics, pitfalls (peeking, sample ratio mismatch), and
    guardrails.
- **"Making push notifications more reliable"** / **"FCM delivery data and Doze"** (Firebase blog, Android Developers)
  - Delivery insights, priority guidelines, and debugging undelivered messages.
- **"Feature Toggles (aka Feature Flags)"**, Pete Hodgson (martinfowler.com)
  - Types of toggles (release, experiment, ops, permission) and managing their lifecycle.

---

## Checklist

- [ ] My flags are typed, validated, have safe defaults, and are tested with fakes
- [ ] I have a real-time kill switch, also enforced server side
- [ ] I practiced a gradual rollout with crash monitoring and a rollback
- [ ] I can design a valid A/B test
- [ ] My FCM client handles message types, permissions, channels and tokens correctly

## My notes

_Write your 5-line summary here after finishing the file._
