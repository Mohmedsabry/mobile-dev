# In-App Updates, In-App Review and Other Play Core Features

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** Phase 9 file 03 (staged rollouts, feature flags), Phase 16 file 04 (Remote Config)

## Why it matters

After you ship a fix, many users stay on old versions for weeks. In a medical app an old version
might show wrong data, use a deprecated API, or have a security bug. The **Play In-App Updates**
API asks users to update without leaving the app. **In-App Review** collects ratings at the right
moment, without sending users to the Play Store. Other Play features (per-app language, feature
delivery, install referrer) solve problems that teams often solve badly by hand.

Seniors also know the **limits**: Play decides whether and when an update is available, and it
decides whether the review dialog appears at all. Your own "minimum supported version" flag
on the server is still needed.

---

## 1. In-app updates: flexible vs immediate

| | Flexible | Immediate |
|---|---|---|
| UX | download in the background, the user keeps using the app, then "restart to update" | full-screen update; the app can't be used until it's done |
| Use for | normal releases | critical fixes (security, data correctness) |
| User can skip? | yes | they can cancel, and you decide what to do then (ask again, or block if the version is unsupported) |

**How the app decides:**
- `updateAvailability() == UPDATE_AVAILABLE`.
- `updatePriority()` (0–5): you set it **per release** with the Play Developer API (it can't be set
  in the Play Console UI). For example, 4–5 = immediate, 2–3 = flexible.
- `clientVersionStalenessDays()`: how many days ago Play learned about the update. For example:
  flexible after 3 days, immediate after 30 days.

```kotlin
class InAppUpdater(private val activity: ComponentActivity) {
    private val manager = AppUpdateManagerFactory.create(activity)

    private val launcher = activity.registerForActivityResult(
        ActivityResultContracts.StartIntentSenderForResult(),
    ) { result ->
        if (result.resultCode != Activity.RESULT_OK) {
            // user cancelled or the update failed; for immediate updates decide whether to ask again
        }
    }

    private val listener = InstallStateUpdatedListener { state ->
        if (state.installStatus() == InstallStatus.DOWNLOADED) {
            onDownloaded()  // show a snackbar: "Update ready" [Restart]
        }
    }

    var onDownloaded: () -> Unit = {}

    fun check() {
        manager.appUpdateInfo.addOnSuccessListener { info ->
            if (info.updateAvailability() != UpdateAvailability.UPDATE_AVAILABLE) return@addOnSuccessListener
            val priority = info.updatePriority()
            val staleDays = info.clientVersionStalenessDays() ?: 0
            when {
                (priority >= 4 || staleDays >= 30) && info.isUpdateTypeAllowed(AppUpdateType.IMMEDIATE) ->
                    start(info, AppUpdateType.IMMEDIATE)
                (priority >= 2 || staleDays >= 3) && info.isUpdateTypeAllowed(AppUpdateType.FLEXIBLE) -> {
                    manager.registerListener(listener)
                    start(info, AppUpdateType.FLEXIBLE)
                }
            }
        }
    }

    private fun start(info: AppUpdateInfo, type: Int) {
        manager.startUpdateFlowForResult(info, launcher, AppUpdateOptions.newBuilder(type).build())
    }

    fun completeFlexibleUpdate() = manager.completeUpdate()   // restarts the app

    // Call from onResume:
    fun resume() {
        manager.appUpdateInfo.addOnSuccessListener { info ->
            if (info.installStatus() == InstallStatus.DOWNLOADED) onDownloaded()   // flexible finished while in background
            if (info.updateAvailability() == UpdateAvailability.DEVELOPER_TRIGGERED_UPDATE_IN_PROGRESS) {
                start(info, AppUpdateType.IMMEDIATE)   // resume an immediate update the user left
            }
        }
    }

    fun dispose() = manager.unregisterListener(listener)
}
```

- There's also a Kotlin extension library (`app-update-ktx`) with `requestUpdateFlow()` that
  returns a Flow of `AppUpdateResult`. It's nicer in coroutines code.
- **Restart at a safe moment:** don't call `completeUpdate()` while the doctor is writing a
  prescription. Show the snackbar and let the user choose, or complete it when the app goes to
  the background.

### Forced updates: use your own flag too
In-app updates only work for **Play-installed** apps, with Play services, when Play has already
discovered the update (which can take hours). For a **hard minimum version** (for example, an
API change), also use:
- a `min_supported_version_code` value from Remote Config or your API (Phase 16 file 04),
- the API returning `426 Upgrade Required` (or a typed error) for too-old clients,
- a blocking "Please update" screen that opens the Play Store listing as a fallback.

Keep the backend **backward compatible** for a defined support window (for example, the last 3
months of versions), so forced updates are rare.

---

## 2. Testing in-app updates

- In-app updates only work for apps **installed from Play**. Use **internal app sharing**:
  1. upload version N and install it from the internal sharing link,
  2. upload version N+1 (higher `versionCode`),
  3. open the N+1 link but **don't** install. Open the app (version N): the update becomes available.
- **`FakeAppUpdateManager`** for unit and UI tests: simulate update available, user accepted,
  download progress, downloaded, failed.

```kotlin
val fake = FakeAppUpdateManager(context).apply {
    setUpdateAvailable(42, AppUpdateType.FLEXIBLE)
    setUpdatePriority(3)
}
// trigger check(), then:
fake.userAcceptsUpdate(); fake.downloadStarts(); fake.downloadCompletes()
assertTrue(fake.isConfirmationDialogVisible.not())
```

- Release process: set `inAppUpdatePriority` in the Play Developer API `edits.tracks` release
  (Gradle Play Publisher or fastlane `supply` can set it, Phase 9 file 02).

---

## 3. In-app review

The Play In-App Review API shows the Play rating card **inside** your app.

```kotlin
suspend fun maybeAskForReview(activity: Activity, manager: ReviewManager) {
    val reviewInfo = try { manager.requestReview() } catch (e: Exception) { return } // review-ktx
    manager.launchReview(activity, reviewInfo)
    // The flow finished. You CAN'T know if the user rated, or even if the dialog was shown.
}
```

**Rules (from the guidelines):**
- **Play has a quota.** The dialog may not show at all, even when you call it. Don't call it
  from a button ("Rate us"). The button would do nothing sometimes. For a button, open the Play
  Store listing instead.
- **Ask at a good moment**, after a success: the patient finished a booking, the doctor
  completed 10 appointments. Never during a task, never after an error, never on first launch.
- **Don't ask questions before it** like "Do you like the app? Yes → review, No → feedback".
  Policy forbids review gating (filtering users before asking).
- **Don't change behavior** based on whether you think the user rated.
- **Testing:** `FakeReviewManager` in tests. On real devices, the dialog doesn't show again for
  the same account when it was already shown. Use internal app sharing or internal test tracks
  (the dialog shows every time there, but submitting is disabled).

---

## 4. Other Play features worth knowing

### Per-app language preferences (important for EN/AR/FR apps)
- Android 13+ has a system setting for **each app's language**. AppCompat gives backward
  support:

```kotlin
// Switch to Arabic
AppCompatDelegate.setApplicationLocales(LocaleListCompat.forLanguageTags("ar-EG"))
// Read the current app locale
val current = AppCompatDelegate.getApplicationLocales()
```

- Declare the languages in `res/xml/locales_config.xml`, or let AGP generate it
  (`androidResources { generateLocaleConfig = true }` with `resources.properties`). Then the app
  appears in the system's per-app language settings.
- With Play App Bundles, language resources are split by device language. A user who picks
  Arabic in the app may need the Arabic split. Either keep all languages in the base
  (`bundle { language { enableSplit = false } }`) or download languages on demand with Play
  Feature Delivery.

### Play Feature Delivery (dynamic feature modules)
- Deliver big, rarely used features **on demand** (for example, a video consultation module with
  a large SDK) with `SplitInstallManager`.
- Delivery modes: install-time, conditional (by country, API level, device feature), on-demand.
- This adds complexity: navigation into a module that may not be installed, testing with bundletool
  / internal app sharing. Use it only when size really matters.

### Play Asset Delivery
- Large assets (ML models, offline maps, videos) delivered as asset packs: install-time,
  fast-follow, or on-demand. File 07 covers **Play for On-device AI** packs for models.

### Install Referrer
- `InstallReferrerClient` tells you which campaign link the user installed from
  (`utm_source=clinic_poster_qr`). Use it to measure marketing without personal data.

### Play Integrity API
- Covered in Phase 8 and Phase 16 file 01 (App Check). It confirms the request comes from your
  genuine app on a genuine device.

### Play Console tools seniors use
- **Pre-launch reports:** automatic crawls on real devices: crashes, accessibility, security
  warnings.
- **Android vitals:** crash rate, ANR rate, excessive wake-ups, with **bad behavior thresholds**
  that affect your visibility in Play.
- **Staged rollouts** and **halting** releases (Phase 9 file 03).
- **Release notes per language** (EN/AR/FR).

---

## Pitfalls

- Using in-app updates as the only forced-update mechanism.
- Calling `completeUpdate()` without warning, which loses the user's work.
- Forgetting to resume an immediate update in `onResume`.
- Not unregistering `InstallStateUpdatedListener`, which leaks the activity.
- Testing in-app updates with a debug APK from Android Studio (it never works; use internal app sharing).
- Calling in-app review from a "Rate us" button, or gating the review with a question first.
- Asking for a review after an error or on first launch.
- Language splits that make in-app language switching show missing strings.

---

## Interview questions

1. Flexible vs immediate updates: when do you use each one?
2. How do you decide the update type for a given release?
3. Why do you still need your own minimum-version check?
4. How do you test in-app updates?
5. What are the rules for in-app review, and why can't you know if the user rated?
6. How do per-app languages work, and how do App Bundle language splits affect them?
7. When would you use Play Feature Delivery, and what does it cost?

---

## Exercises

1. **Updater.** Implement `InAppUpdater` in a sample app (or Pro behind a flag), with a priority
   + staleness policy, a "Restart to update" snackbar, and resume handling in `onResume`.
2. **Test it for real.** Use internal app sharing with two version codes. Test flexible and
   immediate flows, cancel, and background completion.
3. **Forced update.** Add `min_supported_version_code` in Remote Config and a typed `426` from
   your Ktor API. Show a blocking update screen that opens the Play listing.
4. **Review moment.** Call in-app review after the 3rd completed booking (stored in DataStore),
   never twice in 30 days. Unit-test the rule with `FakeReviewManager`.
5. **Per-app language.** Add an in-app language picker (EN/AR/FR) with
   `AppCompatDelegate.setApplicationLocales`, generate the locale config, and check the system
   per-app language settings page. Verify RTL switches correctly.

---

## Resources (with what you'll learn there)

### Official documentation
- **Support in-app updates (Kotlin or Java)**: https://developer.android.com/guide/playcore/in-app-updates/kotlin-java
  - Checking availability, starting flexible and immediate flows, listening for state, and
    resuming updates.
- **In-app updates overview and priority**: https://developer.android.com/guide/playcore/in-app-updates
  - When each flow is appropriate, update priority, staleness, and device requirements.
- **Test in-app updates**: https://developer.android.com/guide/playcore/in-app-updates/test
  - Internal app sharing steps and `FakeAppUpdateManager`.
- **Google Play In-App Review API**: https://developer.android.com/guide/playcore/in-app-review
  - Quotas, design guidelines, and when to ask.
- **Integrate in-app reviews (Kotlin or Java)** and **Test in-app reviews**: https://developer.android.com/guide/playcore/in-app-review/kotlin-java and https://developer.android.com/guide/playcore/in-app-review/test
  - The API calls, and how to test with internal test tracks and `FakeReviewManager`.
- **Per-app language preferences**: https://developer.android.com/guide/topics/resources/app-languages
  - `setApplicationLocales`, the locale config, automatic generation in AGP, and App Bundle
    language splits.
- **Play Feature Delivery**: https://developer.android.com/guide/playcore/feature-delivery
  - Dynamic feature modules, delivery options, and on-demand installs.
- **Play Asset Delivery**: https://developer.android.com/guide/playcore/asset-delivery
  - Asset pack delivery modes for large files.
- **Play Install Referrer Library**: https://developer.android.com/google/play/installreferrer/library
  - Reading campaign data at first launch.
- **Android vitals**: https://developer.android.com/topic/performance/vitals
  - Core vitals, bad behavior thresholds, and how they affect Play visibility.
- **Google Play Developer API: Edits.tracks (inAppUpdatePriority)**: https://developers.google.com/android-publisher/api-ref/rest/v3/edits.tracks
  - Setting update priority per release from CI.
- **Play Console: User Ratings, Reviews and Installs policy**: https://support.google.com/googleplay/android-developer/answer/9898684
  - Why review gating and incentivized ratings are forbidden.

### Articles and talks (search by exact title)
- **"In-app updates: best practices"** (Android Developers Medium / Google I/O)
  - When to use each flow, how to choose priorities, and real-world adoption results.
- **"Ratings and reviews: the in-app review API"** (Android Developers blog)
  - The quota, and timing the request after positive moments.
- **"Per-app language preferences"** (Android Developers blog, Android 13 launch)
  - The motivation for per-app languages and the migration from custom locale code.

---

## Checklist

- [ ] I can choose flexible vs immediate per release, and resume updates correctly
- [ ] I have my own minimum-version check as a fallback
- [ ] I tested updates with internal app sharing
- [ ] My review prompt follows the guidelines and is triggered after a success
- [ ] My app supports per-app languages for EN/AR/FR

## My notes

_Write your 5-line summary here after finishing the file._
