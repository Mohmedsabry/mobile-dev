# Releases, Monitoring and Feature Flags

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01–02, Phase 7

## Why it matters

Mobile releases are **hard to undo**. You can't redeploy a server and fix everyone in a minute,
because users update on their own schedule, and some never do. So mobile teams rely on:
- **staged rollouts** to limit blast radius,
- **monitoring** to detect problems fast,
- **feature flags and kill switches** to turn off broken features without a new release,
- **in-app updates** to move users off bad versions,
- **a practiced hotfix process**.

---

## 1. Staged rollouts and halting

On Google Play's production track:
1. Release to a **percentage** of users: 1% → 5% → 20% → 50% → 100% over days.
2. **Watch the metrics** at each stage:
   - crash-free users, ANR rate (Play vitals and Crashlytics),
   - key business metrics (booking completion, login success),
   - reviews and support tickets.
3. **Increase** the percentage if healthy, or **halt** the rollout if not. Halting stops new users
   from getting the update. Those who already updated keep it.
4. **Fix and release a new version** (higher `versionCode`) to replace the bad one. You can't
   "roll back" to an older versionCode on Play. You ship a new build (possibly the old code with a
   new versionCode).

The Play Console API (and GPP/fastlane) can automate rollout increases. Some teams build
**automatic halting** based on crash thresholds.

### In-app updates (Play Core)

```kotlin
val appUpdateManager = AppUpdateManagerFactory.create(context)
val info = appUpdateManager.appUpdateInfo.await()

if (info.updateAvailability() == UpdateAvailability.UPDATE_AVAILABLE) {
    val isCritical = info.updatePriority() >= 4 || remoteConfig.minSupportedVersion > BuildConfig.VERSION_CODE
    val type = if (isCritical) AppUpdateType.IMMEDIATE else AppUpdateType.FLEXIBLE
    if (info.isUpdateTypeAllowed(type)) {
        appUpdateManager.startUpdateFlowForResult(info, updateLauncher, AppUpdateOptions.newBuilder(type).build())
    }
}
```

- **Flexible:** downloads in the background while the user keeps using the app. Prompt to restart
  when it's done.
- **Immediate:** a full-screen blocking update. Use it for critical fixes and security issues.
- **Update priority** (0–5) is set per release through the Play Developer API.
- **Minimum supported version:** a remote config value or backend response. If the app is below it,
  force an update. This is essential when the backend makes breaking changes, or after a security
  fix.

---

## 2. Crash reporting

### Tools
- **Firebase Crashlytics:** free, integrated with Firebase and Play, with velocity alerts and
  breadcrumbs from Analytics.
- **Sentry:** open source/SaaS, richer context (breadcrumbs, performance traces, release health,
  session replay for mobile), self-hostable (relevant for health data sovereignty).
- Alternatives: Bugsnag, Embrace (mobile observability), Datadog/New Relic RUM.

### Symbolication and mapping files
R8 obfuscates stack traces:

```
java.lang.NullPointerException
    at a.b.c.d(SourceFile:3)
```

That's useless until you **upload the R8 mapping file** for that exact build. For native crashes,
upload **native debug symbols**.

```kotlin
// Crashlytics: automatic mapping upload in release builds
plugins { id("com.google.firebase.crashlytics") }
android { buildTypes { release { configure<CrashlyticsExtension> { mappingFileUploadEnabled = true; nativeSymbolUploadEnabled = true } } } }

// Sentry Gradle plugin
sentry { autoUploadProguardMapping = true; uploadNativeSymbols = true; includeSourceContext = true }
```

- Also upload the mapping file to **Play Console** (GPP and the bundle upload do this for AABs)
  so Play vitals stacks are readable.
- **Archive mapping files** per release (CI artifacts) forever. Without them, old crashes can't be
  deobfuscated.

### Triage process
1. **Prioritize by impact:**
   - crash-free users % and affected user count,
   - trend (new in this version? regression?),
   - affected flows (a login or booking crash beats a settings crash).
2. **Group and dedupe:** tools group by stack signature. Watch for the same root cause split
   across groups.
3. **Context:**
   - custom keys (screen, feature flag states, user tier, **not PII**),
   - breadcrumbs (last navigation events and network errors),
   - device, OS and app version distribution (one OEM? one Android version?).
4. **Reproduce → fix → add a regression test → verify** in the next release's crash-free metrics.
5. **Non-fatal errors:** log caught exceptions that matter (`recordException`), such as payment
   failures and parsing errors. Don't spam every handled `IOException`.

### Targets
- **Crash-free users** ≥ 99.5% (good), ≥ 99.9% (excellent). **Crash-free sessions** is a higher
  number.
- Stay below Play's bad-behavior thresholds (crash rate 1.09%, ANR 0.47%).

---

## 3. Analytics and product metrics without leaking PII

### Event design

```kotlin
// A typed analytics layer: no free-form strings scattered in code
sealed class AnalyticsEvent(val name: String, val params: Map<String, Any> = emptyMap()) {
    data object BookingStarted : AnalyticsEvent("booking_started")
    data class BookingCompleted(val paymentMethod: PaymentMethodType, val leadTimeBucket: String)
        : AnalyticsEvent("booking_completed", mapOf("payment_method" to paymentMethod.key, "lead_time" to leadTimeBucket))
    data class ScreenView(val screen: Screen) : AnalyticsEvent("screen_view", mapOf("screen_name" to screen.key))
}

interface Analytics { fun log(event: AnalyticsEvent) }
class FirebaseAnalyticsImpl(private val fa: FirebaseAnalytics) : Analytics { … }   // swap/fake in tests
```

- **Typed events** prevent typos and make reviews possible ("what are we collecting?").
- **No PII or PHI** (Phase 8, file 04): no names, phones, diagnoses, free text, or exact
  timestamps tied to identities. Use **buckets** (`lead_time: "1-3d"`), not raw values.
- **An event dictionary** (a doc or spreadsheet): event name, params, purpose, owner. It's also
  needed for the Play Data safety form.
- **Consent-aware:** an analytics implementation that respects the user's choice, and disables
  collection until consent where required.

### Metrics that matter
- **Funnels:** search → doctor profile → slot selected → booking confirmed → paid. Where do users
  drop off?
- **Retention:** D1/D7/D30.
- **Feature adoption:** % of users using the accessibility settings, chat, etc.
- **Technical health:** startup time, crash-free users, API error rates, sync failures.
- **Guardrail metrics** for experiments: crash rate and latency must not regress while optimizing
  conversion.

---

## 4. Feature flags and remote config

Feature flags decouple **deploy** (code shipped in the binary) from **release** (the feature
turned on for users).

### Uses
| Type | Example | Lifetime |
|---|---|---|
| **Release toggle** | hide the unfinished "video consultation" in main (trunk-based development) | days–weeks, then **remove** |
| **Kill switch** | turn off payments or chat if the backend or SDK is failing | permanent, for risky features |
| **Gradual rollout** | new booking flow for 5% → 50% → 100% of users | weeks |
| **Experiment (A/B)** | two onboarding variants, measure conversion | weeks, then remove the loser |
| **Ops / config** | API timeouts, polling intervals, minimum supported version, maintenance banner text | permanent |
| **Permission / entitlement** | premium features, per-clinic features | permanent (often backend-driven instead) |

### Implementation

```kotlin
enum class Flag(val key: String, val default: Boolean) {
    VideoConsultation("video_consultation_enabled", false),
    NewBookingFlow("new_booking_flow", false),
    PaymentsKillSwitch("payments_enabled", true),
}

interface FeatureFlags {
    fun isEnabled(flag: Flag): Boolean
    val updates: Flow<Unit>                      // for reactive UIs
}

class RemoteConfigFlags @Inject constructor(private val rc: FirebaseRemoteConfig) : FeatureFlags {
    override fun isEnabled(flag: Flag) = rc.getBoolean(flag.key)       // defaults set via setDefaultsAsync(Flag.entries…)
    override val updates = callbackFlow { val r = rc.addOnConfigUpdateListener(…); awaitClose { r.remove() } }
}

// Usage
if (flags.isEnabled(Flag.PaymentsKillSwitch)) PayButton(…) else PaymentsUnavailableNotice()
```

- **Providers:**
  - Firebase Remote Config (free, with conditions and percentiles, A/B Testing integration,
    real-time updates),
  - LaunchDarkly, Statsig, Unleash and Flagsmith (open source / self-hosted),
  - ConfigCat, GrowthBook,
  - or your own backend endpoint.
- **Defaults are critical:** the app must work offline and on first launch with **safe defaults**
  (kill switches default to "on" for working features, and new features default to "off").
- **Fetch strategy:** fetch at startup in the background and **activate on next launch** for
  consistency (don't flip UI mid-session). Use real-time updates only for kill switches.
- **Debug menu:** override flags locally in debug and QA builds (a "developer settings" screen).
- **Testing:** inject a `FakeFeatureFlags`. Test both states of every flag.

### Flag debt
Each flag doubles the code paths. Rules:
- Give each flag an **owner and an expiry date** at creation.
- **Remove release toggles** once the feature reaches 100% and is stable (a cleanup ticket is
  created along with the flag).
- Lint/Detekt or a script can list flags older than N days.
- Never reuse a flag key for a different meaning.

---

## 5. Versioning and release notes

### Semantic versioning for apps
- `versionName = MAJOR.MINOR.PATCH` (`3.2.1`): user-visible. MAJOR for big redesigns, MINOR for
  features, PATCH for fixes and hotfixes.
- `versionCode`: an integer that must **always increase** (Play rejects lower or equal values).
  Common schemes:
  - `MAJOR * 1_000_000 + MINOR * 1_000 + PATCH` (+ build number for multiple uploads),
  - the CI build number (simple and monotonic, but not human-meaningful),
  - with ABI or density splits (old APK days) you added offsets. AABs make that unnecessary.
- **newdesign** follows semver for API compatibility (Phase 3, file 06). The app's semver is about
  product changes.

### Release notes
- **Play "What's new"** per language (EN/AR/FR!), at most 500 characters, user-focused ("Book
  appointments faster with the new calendar"), not "Fixed NPE in BookingViewModel".
- **Internal changelog** generated from PR titles or Conventional Commits (`feat:`, `fix:`),
  linked to tickets. Your commit history already uses conventional prefixes
  (`feat: implement accessibility settings…`). Tools like release-please or git-cliff can
  automate changelogs.

---

## 6. On-call basics for mobile

### Release checklist (before production rollout)
- [ ] All CI checks green on the release commit, R8 release build tested by QA (smoke test on real
  devices: low-end + flagship, Android min + latest, EN/AR/FR).
- [ ] Database migrations tested from every supported version (Phase 5, file 03).
- [ ] Feature flags for new risky features default to off or limited, and kill switches are
  verified.
- [ ] Backend compatibility confirmed (the API deployed first, old app versions still supported).
- [ ] Mapping files and native symbols uploaded, and the release tagged in git.
- [ ] Release notes in all languages, Data safety form updated if data collection changed.
- [ ] Monitoring dashboards and alerts ready. Rollout plan and owner assigned.

### Incident response (mobile flavor)
1. **Detect:** alerts (crash velocity, ANR spike, error-rate spike, support tickets, reviews).
2. **Assess severity:**
   - SEV1: login, booking or payment broken for many users, data exposure,
   - SEV2: a major feature broken,
   - SEV3: minor.
3. **Mitigate first:**
   - **halt the staged rollout**,
   - flip the **kill switch** / remote config,
   - fix the **backend** if possible (often faster than an app release),
   - raise the **minimum supported version** to force updates off a broken build.
4. **Communicate:** internal status channel, support team script, in-app banner via remote config
   if needed.
5. **Fix:** a hotfix branch from the release tag → minimal fix + test → expedited review → staged
   rollout (faster but still staged).
6. **Postmortem (blameless):** timeline, root cause, what detection and mitigation worked, and
   action items (a test, an alert, a flag, a process change).

### Hotfix runbook (example)
1. `git checkout -b hotfix/3.2.2 v3.2.1`
2. Apply the minimal fix and add a regression test. Bump `versionName` 3.2.2 and `versionCode`.
3. CI green → tag `v3.2.2` → the release workflow uploads to internal → quick QA smoke test.
4. Promote to production at 10% → monitor for 2–4 hours → 100%.
5. Merge the hotfix back to `main`.
6. Raise the minimum supported version or in-app update priority if the bug is critical.

---

## Pitfalls

1. 100% rollouts on day one.
2. Missing mapping files (unreadable crashes).
3. Analytics events with PII or free text.
4. Flags without defaults, owners or expiry (flag debt).
5. Flipping flags mid-session and confusing the UI state.
6. No minimum-supported-version mechanism.
7. Release notes written for developers, or only in English.
8. No hotfix process until the first emergency.
9. Ignoring non-fatal errors in critical flows.

---

## Interview questions

1. How do staged rollouts work on Play? What do you do if a release is bad?
2. Flexible vs immediate in-app updates? How do you force users off a broken version?
3. Why are mapping files needed? How do you manage them?
4. How do you triage crashes?
5. How do you design analytics events without leaking PII?
6. What are the types of feature flags? What is flag debt?
7. How do you choose a versionCode scheme?
8. Walk through your incident response for "booking is crashing after the release".

---

## Exercises

1. **Crash reporting.** Set up Sentry or Crashlytics for MedicaLab with automatic mapping upload in
   CI. Trigger a test crash in a release build and confirm the stack is readable.
2. **Kill switch.** Add a remote kill switch (Remote Config or your own endpoint) for one feature,
   with safe defaults, a debug override menu, and tests for both states.
3. **Release checklist + hotfix runbook.** Write both documents for MedicaProf and keep them in the
   repo (`docs/release.md`).
4. **Event dictionary.** Write an event dictionary for the booking funnel with PII review notes.
5. **Minimum version.** Implement a minimum-supported-version check with an immediate in-app update
   flow in a sample app.

---

## Resources (with what you'll learn there)

### Official documentation
- **Release app updates with staged rollouts**: https://support.google.com/googleplay/android-developer/answer/6346149
  - Rollout percentages, halting, and how users receive staged updates.
- **Prepare and roll out a release**: https://support.google.com/googleplay/android-developer/answer/9859348
  - Tracks, release creation, review, and rollout.
- **In-app updates**: https://developer.android.com/guide/playcore/in-app-updates
  - Flexible vs immediate flows, update priority and staleness, and testing with internal app
    sharing.
- **Firebase Crashlytics**: https://firebase.google.com/docs/crashlytics
  - Setup, custom keys, logs, non-fatals, mapping and NDK symbol upload, and velocity alerts.
- **Sentry for Android**: https://docs.sentry.io/platforms/android/
  - SDK setup, the Gradle plugin (mapping upload, source context), breadcrumbs, performance, and
    data scrubbing (`beforeSend`).
- **Deobfuscate crash stack traces (Play Console)**: https://developer.android.com/studio/build/shrink-code#decode-stack-trace
  - Uploading mapping files and using retrace.
- **Firebase Remote Config**: https://firebase.google.com/docs/remote-config
  - Defaults, fetch and activate strategies, conditions, real-time updates, and loading
    strategies.
- **Firebase A/B Testing**: https://firebase.google.com/docs/ab-testing
  - Experiments with Remote Config, metrics, and statistical significance.
- **Version your app**: https://developer.android.com/studio/publish/versioning
  - versionCode and versionName rules and strategies.
- **Conventional Commits**: https://www.conventionalcommits.org/
  - The commit message convention that enables automated changelogs and semver bumps.
- **Firebase Analytics events and privacy**: https://firebase.google.com/docs/analytics/android/events and https://firebase.google.com/support/privacy
  - Event structure and limits, and privacy controls including disabling collection and consent
    mode.

### Articles and books (search by exact title)
- **"Feature Toggles (aka Feature Flags)"**, Pete Hodgson (martinfowler.com/articles/feature-toggles.html)
  - The definitive article: toggle categories, implementation techniques, testing, and managing
    toggle debt.
- **"Trunk Based Development: Feature Flags"**: https://trunkbaseddevelopment.com/feature-flags/
  - Using flags to keep main releasable.
- **"How we do mobile releases at Uber / Spotify / Slack"**, engineering blogs
  - Release trains, staged rollouts, automated halting, and mobile on-call.
- **Site Reliability Engineering** (Google, free online: https://sre.google/sre-book/table-of-contents/), chapters on incident management and postmortem culture
  - Incident roles, blameless postmortems, and alerting philosophy. They apply to mobile too.
- **"Mobile app crash-free rate benchmarks"**, Instabug/Embrace/Bugsnag reports
  - Industry benchmarks for crash-free sessions and users by category.
- **"Safe Mobile Releases: staged rollouts and automatic halting"**, *ProAndroidDev* (Medium)
  - Automating rollout progression and halts with the Play Developer API.

---

## Checklist

- [ ] I can plan a staged rollout and force updates when needed
- [ ] Crash reporting with mapping upload works in CI
- [ ] I built a kill switch with safe defaults and tests
- [ ] I wrote a release checklist and hotfix runbook
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
