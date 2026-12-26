# Ads with AdMob, Consent (UMP) and Ad Policies

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** Phase 8 file 04 (privacy), Phase 7 file 03 (startup and jank), file 03 (monetization basics)

## Why it matters

Ads are the most common way to make money from free apps. They also bring the most **policy
risk**:
- consent laws (GDPR in Europe, US state privacy laws),
- Play's Data safety form,
- invalid-click bans that can close your AdMob account,
- special rules for health content.

Badly placed ads also hurt performance, ratings and trust. In a **medical** app the main senior
skill is judgment: **where ads must never appear**, and when not to use ads at all.

---

## 1. Should a medical app show ads at all?

| App / screen | Recommendation |
|---|---|
| Doctor app (MedicaProf / Pro) | **No ads.** Professional tool, paid plan (file 03) |
| Patient app: appointment, prescription, lab result, chat screens | **No ads.** Sensitive context, a risk of ads that look like medical advice, and a bad look |
| Patient app: general health articles, home feed, after a completed booking | Possible, with non-personalized or consented ads and blocked sensitive categories |
| Kids / family-directed content | Only Families-certified ad SDKs and child-directed settings |

- **Never** use health data (diagnosis, specialty visited, lab results) for ad targeting. Google's
  personalized advertising policy **forbids** targeting on health conditions, and in many
  countries it's illegal.
- A "remove ads" purchase (Play Billing, non-consumable) or ads only in the free tier are common
  hybrid models.

---

## 2. AdMob basics

- **Ad unit:** one placement (for example "home_feed_banner"). Each has an id like
  `ca-app-pub-XXXX/YYYY`. The **app id** goes in the manifest:

```xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-XXXXXXXXXXXXXXXX~YYYYYYYYYY"/>
```

- **Formats:**
  - **Banner (adaptive):** a strip, sized to the screen width.
  - **Interstitial:** full screen, at natural breaks only.
  - **Rewarded:** the user chooses to watch it to get something.
  - **App open:** shown when the app comes to the foreground.
  - **Native:** you design the layout to match your UI. Best UX, more work.
- **Mediation and bidding:** AdMob can ask other ad networks (AppLovin, Meta, Unity, …) to compete
  for each impression. This increases revenue, but every network is another SDK (APK size,
  privacy declarations, crashes).
- **app-ads.txt:** a file on your developer website that lists who may sell your ad inventory.
  Without it, many buyers won't bid.
- **Metrics:** eCPM (revenue per 1,000 impressions), fill rate, match rate, ARPDAU. Compare them
  with retention. Ads that make people leave cost more than they earn.

> **SDK versions:** Google released a "next-gen" Mobile Ads SDK with a different package and
> API. The code below uses the classic `com.google.android.gms:play-services-ads` API. Check
> which SDK Google currently recommends.

---

## 3. Consent first: UMP SDK

In the EEA, UK and Switzerland you need **consent** before showing personalized ads (Google
requires a certified CMP using **IAB TCF v2.2**). US states have their own opt-out rules. Google's
**User Messaging Platform (UMP)** SDK handles the forms for you. You configure the messages in
AdMob → Privacy & messaging.

**The order is important: consent → then initialize ads → then load ads.**

```kotlin
class AdsConsentManager(private val activity: Activity) {
    private val consentInfo = UserMessagingPlatform.getConsentInformation(activity)
    private val adsInitialized = AtomicBoolean(false)

    fun gatherConsent(onReady: () -> Unit) {
        val params = ConsentRequestParameters.Builder()
            // .setConsentDebugSettings(debugSettings) // test as if in the EEA, debug builds only
            .build()

        consentInfo.requestConsentInfoUpdate(activity, params, {
            UserMessagingPlatform.loadAndShowConsentFormIfRequired(activity) { formError ->
                // formError != null → log it; continue if allowed
                if (consentInfo.canRequestAds()) initializeAds(onReady)
            }
        }, { requestError -> /* log; canRequestAds() may still be true from last session */ })

        // Use consent from the previous session right away, without waiting
        if (consentInfo.canRequestAds()) initializeAds(onReady)
    }

    private fun initializeAds(onReady: () -> Unit) {
        if (!adsInitialized.compareAndSet(false, true)) return
        CoroutineScope(Dispatchers.IO).launch {
            MobileAds.initialize(activity) {}      // init off the main thread
            withContext(Dispatchers.Main) { onReady() }
        }
    }

    // Settings screen: users must be able to change their choice
    val isPrivacyOptionsRequired: Boolean
        get() = consentInfo.privacyOptionsRequirementStatus ==
            ConsentInformation.PrivacyOptionsRequirementStatus.REQUIRED

    fun showPrivacyOptions() = UserMessagingPlatform.showPrivacyOptionsForm(activity) { }
}
```

- Show a **"Privacy settings" / "Ad choices"** row in Settings when `isPrivacyOptionsRequired`
  is true. This is required.
- **Child-directed / under-age users:** set `tagForChildDirectedTreatment` /
  `tagForUnderAgeOfConsent` in `RequestConfiguration` when needed (COPPA, GDPR age rules).
- **Advertising ID:** apps that target Android 13+ and use the advertising ID must declare
  `com.google.android.gms.permission.AD_ID` (the ads SDK merges it in). Declare it in the
  **Data safety** form, along with what the ads SDK collects (device identifiers, approximate
  location, app interactions).
- **Restrict data processing / limited ads:** if users decline, AdMob can still serve
  non-personalized or limited ads. Revenue is lower, but it's legal.

---

## 4. Showing ads in Compose

### Adaptive banner

```kotlin
@Composable
fun AdaptiveBanner(adUnitId: String, modifier: Modifier = Modifier) {
    val context = LocalContext.current
    val widthDp = LocalConfiguration.current.screenWidthDp   // or measure the container width
    val adSize = remember(widthDp) {
        AdSize.getCurrentOrientationAnchoredAdaptiveBannerAdSize(context, widthDp)
    }
    // Reserve the height so content doesn't jump when the ad loads
    Box(modifier.fillMaxWidth().height(adSize.height.dp)) {
        AndroidView(
            factory = { ctx ->
                AdView(ctx).apply {
                    this.adUnitId = adUnitId
                    setAdSize(adSize)
                    loadAd(AdRequest.Builder().build())
                }
            },
            onRelease = { it.destroy() },     // free resources when leaving composition
        )
    }
}
```

- Banners must not cover content or sit right next to buttons (accidental clicks are
  "invalid traffic").
- With edge-to-edge (file 01), keep the banner above the navigation bar with `navigationBarsPadding()`.

### Interstitial at a natural break

```kotlin
class InterstitialController(private val context: Context, private val adUnitId: String) {
    private var ad: InterstitialAd? = null
    private var lastShown = 0L

    fun preload() {
        InterstitialAd.load(context, adUnitId, AdRequest.Builder().build(),
            object : InterstitialAdLoadCallback() {
                override fun onAdLoaded(loaded: InterstitialAd) { ad = loaded }
                override fun onAdFailedToLoad(error: LoadAdError) { ad = null }
            })
    }

    fun showIfReady(activity: Activity, onDone: () -> Unit) {
        val current = ad
        val capped = System.currentTimeMillis() - lastShown < 3 * 60_000  // frequency cap
        if (current == null || capped) { onDone(); return }
        current.fullScreenContentCallback = object : FullScreenContentCallback() {
            override fun onAdDismissedFullScreenContent() { ad = null; lastShown = System.currentTimeMillis(); preload(); onDone() }
            override fun onAdFailedToShowFullScreenContent(e: AdError) { ad = null; onDone() }
        }
        current.show(activity)
    }
}
```

- **Never** show an interstitial during a task (booking, payment, reading a result), on app
  launch without warning, or on back press. AdMob's policy lists "disallowed interstitial
  implementations". Breaking them leads to limited ad serving.
- **Rewarded ads:** grant the reward only in `OnUserEarnedRewardListener`. For valuable rewards,
  use **server-side verification (SSV)** callbacks, which are signed by Google.

---

## 5. Policies and account safety

- **Never click your own live ads.** Use **test ads** during development:
  - the official test ad unit ids (for example, banner `ca-app-pub-3940256099942544/9214589741`,
    interstitial `ca-app-pub-3940256099942544/1033173712`),
  - or register your devices as test devices.
  - Debug builds must use test ids (pick them with build types / `BuildConfig`).
- **Invalid traffic** (accidental clicks, encouraging clicks, bots) can lead to the AdMob account
  being disabled, often without appeal.
- **Blocking controls:** in AdMob, block sensitive categories (for example: dating, gambling,
  weight-loss, alcohol, and sometimes pharma) and specific advertisers. In a health app, also
  block ads that claim medical cures.
- **Content rating and Families:** if your audience includes children, use only
  Families-certified SDKs and follow the Families policy.
- **Data safety form:** must match **all** SDKs (AdMob and every mediation network).

---

## 6. Performance and UX

- **Don't block startup on ads.** Initialize in the background after consent. Never put
  `MobileAds.initialize` in `Application.onCreate` on the main thread (Phase 7 file 03).
- **Measure the cost:** APK size (each mediation adapter), memory (WebViews), and jank while
  banners refresh (Macrobenchmark, Phase 7).
- **Preload** full-screen ads before the natural break. Never show a loading spinner for an ad.
- **Reserve space** for banners to avoid layout shift.
- **Respect "remove ads":** check the entitlement (file 03) before loading anything. Don't even
  initialize the SDK for paying users.
- **A/B test** ad placements against retention with Firebase A/B Testing (Phase 16 file 04).
  AdMob and Firebase can be linked.

---

## Pitfalls

- Loading ads before consent in the EEA/UK.
- No "privacy options" entry point in Settings.
- Live ad units in debug builds, or clicking your own ads.
- Ads on sensitive medical screens, or targeting based on health data.
- Interstitials during tasks, at launch, or on back press.
- Banners right next to buttons (accidental clicks).
- Initializing the SDK on the main thread at startup.
- A Data safety form that doesn't match the ad and mediation SDKs.
- Not destroying `AdView`, which leaks memory.

---

## Interview questions

1. What is the correct order of consent, SDK initialization and ad loading?
2. What does the UMP SDK do, and what's TCF v2.2?
3. Why are interstitials risky in terms of policy and UX? Where are they allowed?
4. How do you avoid invalid traffic during development?
5. What must the Data safety form declare when you use AdMob with mediation?
6. Where would you never show ads in a medical app, and why?
7. How do you show a banner in Compose without leaks or layout shift?
8. How do you verify a rewarded ad's reward securely?

---

## Exercises

1. **Decision note.** Write a one-page note: ads or no ads for MedicaLab's patient app? List the
   allowed screens, the blocked categories, and the "remove ads" option. Get feedback from a
   teammate.
2. **Consent flow.** In a sample app, implement `AdsConsentManager` with UMP debug settings set
   to the EEA. Test the first launch, the reset of consent, and the privacy options row in
   Settings.
3. **Banner and interstitial.** Add an adaptive banner on an articles screen with reserved
   height, and an interstitial after finishing an article (frequency cap 3 minutes). Use test
   ids from `BuildConfig`.
4. **Performance check.** Measure cold start and memory with and without ads (Macrobenchmark,
   Phase 7). Move SDK initialization off the critical path.
5. **Data safety.** Fill in a draft Data safety form for the sample app, including the ad SDK's
   collection.

---

## Resources (with what you'll learn there)

### Official documentation
- **AdMob: Get started (Android)**: https://developers.google.com/admob/android/quick-start
  - App id setup, initialization, test devices, and the first ad request.
- **AdMob: Enable test ads**: https://developers.google.com/admob/android/test-ads
  - The official test ad unit ids for every format, and test-device registration.
- **AdMob: Adaptive banners**: https://developers.google.com/admob/android/banner/anchored-adaptive
  - Getting the adaptive size, reserving space, and refreshing.
- **AdMob: Interstitial ads** and **Rewarded ads**: https://developers.google.com/admob/android/interstitial and https://developers.google.com/admob/android/rewarded
  - Loading, showing, callbacks, and the server-side verification of rewards.
- **AdMob: Native ads**: https://developers.google.com/admob/android/native
  - Building `NativeAdView` layouts that match your design system.
- **User Messaging Platform (UMP) SDK**: https://developers.google.com/admob/android/privacy
  - Requesting consent info, showing forms, `canRequestAds()`, and the privacy options entry point.
- **AdMob policies: Disallowed interstitial implementations**: https://support.google.com/admob/answer/6201362
  - Examples of interstitial placements that break policy.
- **AdMob: Invalid traffic**: https://support.google.com/admob/answer/3342054
  - What counts as invalid activity and how to protect your account.
- **Google personalized advertising policies (sensitive categories, health)**: https://support.google.com/adspolicy/answer/143465
  - Why health conditions can't be used for ad targeting.
- **AdMob: Blocking controls**: https://support.google.com/admob/answer/2753860
  - Blocking sensitive categories and specific advertisers.
- **Play Console: Data safety section**: https://support.google.com/googleplay/android-developer/answer/10787469
  - How to declare SDK data collection, including ads.
- **Play: Families policies and Families Self-Certified Ads SDK program**: https://support.google.com/googleplay/android-developer/answer/9893335
  - Rules for apps whose audience includes children.

### Articles and specifications (search by exact title)
- **IAB Europe Transparency & Consent Framework v2.2**: https://iabeurope.eu/tcf-2-0/
  - The consent standard that CMPs (like UMP) implement in Europe.
- **"app-ads.txt: a guide for app developers"** (IAB Tech Lab / AdMob Help "Set up an app-ads.txt file")
  - Why app-ads.txt matters for revenue and how to publish it.
- **"Mobile ad monetization best practices"** (AdMob blog / Google AdMob YouTube channel)
  - Placement, frequency capping, and balancing revenue with retention.
- **"The hidden costs of ad SDKs"** / **"Measuring the impact of ads on app performance"** (Android Developers Medium and community articles)
  - How ad SDKs affect startup, memory and APK size, and how to measure it.

---

## Checklist

- [ ] I can decide where ads are allowed in a medical app, and where they are never shown
- [ ] My flow is consent → init (off the main thread) → load, with a privacy options entry
- [ ] I use test ads in debug builds and follow interstitial policies
- [ ] My banners don't leak or shift the layout
- [ ] My Data safety form matches every ad SDK

## My notes

_Write your 5-line summary here after finishing the file._
