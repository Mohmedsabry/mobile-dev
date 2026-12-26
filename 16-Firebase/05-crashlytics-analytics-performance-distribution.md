# Crashlytics, Analytics, Performance Monitoring and App Distribution

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** file 01, Phase 9 file 03 (release monitoring), Phase 12 file 04 (observability)

## Why it matters

These are the Firebase **quality and insight** tools:
- **Crashlytics** tells you what's breaking.
- **Analytics** tells you what users do.
- **Performance Monitoring** tells you what's slow.
- **App Distribution** gets builds to testers before they reach users.

Used well, they're your mobile observability stack (Phase 12, file 04). Used carelessly, they
**leak personal and medical data** into third-party systems. Seniors get both the insight and the
privacy right.

---

## 1. Crashlytics

### Setup essentials
- The `com.google.firebase.crashlytics` Gradle plugin **uploads R8 mapping files automatically**
  for release builds. Without them, stack traces are obfuscated and useless. Verify in CI that the
  upload task ran (`uploadCrashlyticsMappingFileRelease`).
- For native code (NDK): add `firebase-crashlytics-ndk` and enable native symbol upload.
- Crashlytics reports:
  - **fatal crashes**,
  - **ANRs** (Android 11+ uses `ApplicationExitInfo`),
  - **non-fatals** you record.

### Make crashes debuggable

```kotlin
object CrashReporter {
    private val crashlytics get() = Firebase.crashlytics

    fun setUser(userIdHash: String) = crashlytics.setUserId(userIdHash)      // pseudonymous ID — never email/phone/name
    fun setContext(screen: String, flags: Map<String, String>) {
        crashlytics.setCustomKeys {
            key("screen", screen)
            key("app_env", BuildConfig.FLAVOR)
            flags.forEach { (k, v) -> key("flag_$k", v) }                    // active feature flags help explain crashes
        }
    }
    fun breadcrumb(message: String) = crashlytics.log(message)               // last 64 KB of logs attached to the next report
    fun nonFatal(e: Throwable, requestId: String? = null) {
        requestId?.let { crashlytics.setCustomKey("last_request_id", it) }   // jump from crash to backend logs (Phase 12 file 04)
        crashlytics.recordException(e)
    }
}
```

- **Record non-fatals** for handled-but-important failures: a sync that failed permanently, a
  decode error from the API, an unexpected state. **Don't** record expected errors (no network) or
  you'll drown in noise.
- **Breadcrumbs:** Crashlytics can show Analytics events as breadcrumbs (automatic when both are
  present), plus your `log()` calls. Log **events and IDs, never content** ("opened record r_12",
  not the diagnosis).
- **Coroutines:** an uncaught exception in a `launch` crashes the app and is reported. Exceptions
  inside `catch` blocks need explicit `recordException`. A `CoroutineExceptionHandler` that only
  logs can hide crashes from Crashlytics.

### Triage like a senior
- Watch **crash-free users** (and sessions) **per version**. Typical targets: ≥ 99.5% users,
  ≥ 99.9% sessions for mature apps. Play's "bad behavior" thresholds are a 1.09% user-perceived
  crash rate and 0.47% ANR rate.
- Issue signals:
  - **velocity alerts** (an issue affecting many users quickly),
  - **regressed** (a fixed issue came back),
  - **fresh** (new in this version),
  - **early** (in the first seconds after launch: often startup bugs).
- **Prioritize by users affected × severity of the flow** (a booking crash beats a settings crash),
  not by raw count.
- Integrations:
  - **Remote Config rollouts** (file 04),
  - **BigQuery export** for custom analysis,
  - Jira/Slack alerts,
  - **Gemini in Crashlytics** (AI-generated insights about likely causes: treat them as hints,
    not answers).
- **Consent:** if you need user consent before collecting crash data (GDPR contexts), disable
  automatic collection in the manifest
  (`firebase_crashlytics_collection_enabled = false`) and enable it with
  `setCrashlyticsCollectionEnabled(true)` after consent.

---

## 2. Google Analytics for Firebase

### Events, parameters and user properties

```kotlin
class Analytics(private val fa: FirebaseAnalytics) {
    fun bookingStarted(specialty: String, source: String) = fa.logEvent("booking_started") {
        param("specialty", specialty)            // coarse category — OK
        param("source", source)                  // "search" | "favorites" | "deeplink"
    }
    fun bookingCompleted(leadTimeDays: Long) = fa.logEvent("appointment_booked") {
        param("lead_time_days", leadTimeDays)
    }
    fun screen(name: String) = fa.logEvent(FirebaseAnalytics.Event.SCREEN_VIEW) {
        param(FirebaseAnalytics.Param.SCREEN_NAME, name)   // Compose apps: log manually (no automatic screen tracking per destination)
    }
    fun setUserType(type: String) = fa.setUserProperty("user_type", type)   // "patient" | "doctor"
}
```

- **Use recommended events** where they fit (`login`, `sign_up`, `search`, `share`,
  `select_content`, `purchase`), because reports and integrations understand them.
- **Limits** (check the current docs):
  - **500 distinct event names** per app,
  - **25 parameters per event**,
  - event names ≤ 40 characters,
  - parameter values ≤ 100 characters,
  - **25 user properties**.
  - Register **custom definitions** (custom dimensions and metrics) to see your parameters in
    reports.
- **Design a tracking plan** before coding: event name, trigger, parameters, the owner, and which
  question it answers. Keep it in the repo. Unplanned events become an unusable mess.
- **Funnels:** search → doctor viewed → slot selected → booking confirmed. Use them to find
  drop-off (remember the process-death booking bug from Phase 15, file 03).
- **Audiences** feed Remote Config conditions, A/B tests, FCM targeting and In-App Messaging.
- **BigQuery export** (free daily export with limits, streaming on Blaze) for SQL analysis of raw
  events (Phase 10, file 06 window functions apply).

### Privacy and consent (critical for a medical app)
- **Never send PHI or direct identifiers:**
  - no names, phone numbers or emails,
  - no national IDs,
  - **no diagnoses, specialties tied to a specific user's condition, symptoms or results**.
  - "User viewed an HIV test result" is health data, even without a name.
  - **Google's policies forbid sending PII to Analytics**, and health data raises legal risk
    (GDPR special categories, HIPAA in the US).
- **Consent Mode v2:** for users in the EEA/UK (required since March 2024 for ads and
  personalization features), set the consent state:

```kotlin
Firebase.analytics.setConsent(mapOf(
    FirebaseAnalytics.ConsentType.ANALYTICS_STORAGE to if (consented) GRANTED else DENIED,
    FirebaseAnalytics.ConsentType.AD_STORAGE to DENIED,
    FirebaseAnalytics.ConsentType.AD_USER_DATA to DENIED,
    FirebaseAnalytics.ConsentType.AD_PERSONALIZATION to DENIED,
))
```

- **Collection controls:**
  - disable collection until consent (`firebase_analytics_collection_enabled = false` in the
    manifest, then `setAnalyticsCollectionEnabled(true)`),
  - disable **advertising ID** collection if you don't need it
    (`google_analytics_adid_collection_enabled = false`, and remove the `AD_ID` permission),
  - set data retention to the minimum you need,
  - document everything in the **Play Data safety** form (Phase 8, file 04).
- **Debugging:** `adb shell setprop debug.firebase.analytics.app <package>` turns on
  **DebugView** (events appear in real time). Turn it off with `.none.`.

---

## 3. Performance Monitoring

- **Automatic traces:**
  - **app start** (cold start to the first activity's `onResume`),
  - **app in foreground/background**,
  - **screen rendering** (slow and frozen frames per Activity: limited for single-Activity
    Compose apps),
  - **HTTP/S network requests** (via the `firebase-perf` Gradle plugin's bytecode
    instrumentation of OkHttp/HttpURLConnection): response time, payload size, success rate,
    grouped by URL pattern.
- **Custom traces and metrics:**

```kotlin
suspend fun loadDoctorDetails(id: String): Doctor = Firebase.performance.newTrace("doctor_details_load").run {
    start()
    try {
        val d = repo.doctor(id)
        putAttribute("source", if (d.fromCache) "cache" else "network")     // attributes: low-cardinality only
        incrementMetric("slots_count", d.slots.size.toLong())
        d
    } finally { stop() }
}
// Or: trace("doctor_details_load") { … }
```

- **URL patterns:** Firebase aggregates URLs into patterns automatically. Define **custom URL
  patterns** (`api.medicalab.dev/v1/doctors/*`) for better grouping, and **never put PHI in
  URLs** (they're collected).
- **Limitations:**
  - sampled data,
  - delays of minutes to hours,
  - less detailed than Macrobenchmark or Perfetto (Phase 7).
- Use it for **production trends and regressions per version/country/network type**, and use
  Phase 7 tools for deep diagnosis.
- Disable it per build type if it's not needed in debug (`firebasePerformanceInstrumentationEnabled`
  in Gradle).

---

## 4. App Distribution (and Test Lab)

### App Distribution
Distribute **pre-release builds** (APK or AAB) to testers: internal QA, doctors in a pilot
clinic, stakeholders.

```kotlin
// app/build.gradle.kts
plugins { id("com.google.firebase.appdistribution") }
android {
    buildTypes {
        create("staging") {
            initWith(getByName("release"))
            firebaseAppDistribution {
                artifactType = "APK"                                  // AAB requires linking the Play account
                groups = "qa, pilot-doctors"
                releaseNotesFile = "release-notes/staging.txt"
            }
        }
    }
}
// CI: ./gradlew assembleStaging appDistributionUploadStaging  (auth via service account / workload identity)
```

- Testers get an email or a link and install via the App Tester app or the web.
- **In-app feedback** (the App Distribution SDK `firebase-appdistribution`): testers take a
  screenshot and send feedback (debug/staging builds only, never in production).
- **New-build alerts** in the app for testers.
- **App Distribution vs Play internal testing:**
  - App Distribution = fast, any build, any device, no Play review, outside Play's update path,
  - **Play internal testing** = the real Play pipeline (App Bundle splits, Play Integrity,
    in-app updates).
  - Use both: App Distribution for daily QA builds, Play internal/closed tracks for release
    candidates.

### Firebase Test Lab (short)
- Run **instrumented tests** and **Robo tests** (automatic exploration) on real and virtual
  devices in Google's data centers, from CI (`gcloud firebase test android run`).
- Use it for device-matrix coverage (OEMs, API levels). Pairs with Gradle Managed Devices for
  cheaper emulator runs (Phase 6, Phase 9).

---

## Pitfalls

1. No mapping file upload (unreadable crashes). Broken NDK symbols.
2. Recording expected errors as non-fatals (noise hides real problems).
3. Emails, phones or medical content in `setUserId`, custom keys, logs, events or URLs.
4. Event names invented ad hoc with no tracking plan. Hitting the 500 event limit.
5. Ignoring consent requirements. Advertising ID collected for no reason.
6. Trusting Performance Monitoring alone for deep performance work.
7. Shipping App Distribution's feedback SDK in production builds.
8. Pointing staging builds at production Firebase projects.

---

## Interview questions

1. How do you make Crashlytics reports actionable?
2. How do you prioritize crashes?
3. What would you never send to Analytics in a medical app? How do you handle consent?
4. How do you design a tracking plan and a booking funnel?
5. What does Performance Monitoring measure automatically? What are its limits?
6. App Distribution vs Play internal testing: when do you use each?
7. How do Crashlytics and Remote Config rollouts work together?

---

## Exercises

1. **Crash hygiene.** Add `CrashReporter` with pseudonymous user IDs, flag keys, breadcrumbs and
   request IDs. Force a test crash in a release build, and verify the deobfuscated stack trace and
   custom keys in the console.
2. **Tracking plan.** Write a tracking plan (a markdown table) for the booking funnel: 6–10 events
   with parameters, the question each answers, and a PHI review. Implement it, and verify it in
   DebugView.
3. **Consent.** Implement a consent screen controlling Analytics and Crashlytics collection +
   Consent Mode. Prove with DebugView that nothing is sent before consent.
4. **Performance.** Add custom traces for doctor details and booking confirmation, and custom URL
   patterns. Compare the numbers with a Macrobenchmark run.
5. **Distribution pipeline.** Make CI upload the staging build to App Distribution for the
   `qa` group with release notes generated from commits.

---

## Resources (with what you'll learn there)

### Official documentation
- **Crashlytics (Android)**: https://firebase.google.com/docs/crashlytics/android/get-started
  - Setup, mapping file upload, NDK, ANRs, and verifying setup with a test crash.
- **Customize crash reports**: https://firebase.google.com/docs/crashlytics/android/customize-crash-reports
  - Custom keys, logs, user IDs, non-fatals, and opt-in reporting.
- **Crashlytics issue signals and velocity alerts**: https://firebase.google.com/docs/crashlytics/troubleshooting and the "Understand Crashlytics issues" pages
  - Regressed, fresh, early and repetitive signals, and alert configuration.
- **Google Analytics for Firebase (Android)**: https://firebase.google.com/docs/analytics/get-started?platform=android
  - Logging events, user properties, recommended events, and DebugView.
- **Analytics collection and consent**: https://firebase.google.com/docs/analytics/android/configure-data-collection and **Consent Mode**: https://developers.google.com/tag-platform/security/guides/app-consent
  - Disabling collection, advertising ID, and Consent Mode v2 types.
- **Analytics limits**: https://support.google.com/analytics/answer/9267744
  - Event, parameter and user property limits.
- **Google Analytics policies (no PII)**: https://support.google.com/analytics/answer/6366371
  - What counts as PII and why sending it violates the terms.
- **Performance Monitoring (Android)**: https://firebase.google.com/docs/perf-mon/get-started-android and **custom traces**: https://firebase.google.com/docs/perf-mon/custom-code-traces
  - Automatic traces, network monitoring, custom traces, URL patterns, and disabling the SDK.
- **App Distribution (Gradle)**: https://firebase.google.com/docs/app-distribution/android/distribute-gradle and **in-app feedback**: https://firebase.google.com/docs/app-distribution/collect-feedback-from-testers
  - Uploading from CI, tester groups, and feedback.
- **Firebase Test Lab**: https://firebase.google.com/docs/test-lab
  - Robo and instrumentation tests on device matrices.

### Articles and talks (search by exact title)
- **"Crash-free users vs crash-free sessions"** / **"Using Crashlytics to prioritize stability work"** (Firebase blog)
  - Choosing stability metrics and setting targets per release.
- **"Building a tracking plan"** (Amplitude / Segment / Avo guides)
  - How data teams design events: naming conventions, ownership, and validation.
- **"Android vitals: crash rate and ANR rate"**: https://developer.android.com/topic/performance/vitals
  - Play's bad-behavior thresholds, and how they affect store visibility.
- **"Health apps and privacy"** (FTC Health Breach Notification Rule guidance, and GoodRx/BetterHelp enforcement cases)
  - Real cases where sharing health-related analytics events with third parties led to penalties.
    It shows why PHI-free analytics matters.

---

## Checklist

- [ ] Crashes are deobfuscated, contextual, and free of personal data
- [ ] I have a tracking plan with a PHI review, implemented and verified in DebugView
- [ ] Consent controls collection for Analytics and Crashlytics
- [ ] I use custom traces for key flows and understand Performance Monitoring's limits
- [ ] CI distributes staging builds to testers

## My notes

_Write your 5-line summary here after finishing the file._
