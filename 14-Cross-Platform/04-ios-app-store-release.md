# Releasing on the iOS App Store

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01 (KMP) and 03 (iOS and Swift basics), Phase 9 files 02 (CI/CD) and 03 (releases)

## Why it matters

Once MedicaLab shares code with iOS (file 01), someone has to **ship** the iOS app. For Android
developers, Apple's process is the most confusing part:
- certificates and provisioning profiles,
- App Store Connect, TestFlight,
- App Review (stricter and more manual than Play),
- privacy labels and privacy manifests,
- Apple's rules on payments and sign-in.

Medical apps get **extra review attention** (Guideline 1.4.1). A senior on a KMP team doesn't need
to be an iOS expert, but they must understand the pipeline well enough to automate it, plan release
dates around review, and avoid rejections.

---

## 1. Accounts and identifiers

- **Apple Developer Program** membership (yearly fee). Enroll as an **organization** (needs a
  D-U-N-S number) for a company app, so that the company, not a person, is the seller.
- **App Store Connect:** the equivalent of Play Console (apps, builds, TestFlight, metadata,
  pricing, reviews, analytics).
- **Bundle ID** (`com.medicaprof.patient`): the iOS application id. **Capabilities** are enabled per
  bundle id: push notifications, HealthKit, associated domains (universal links), Sign in with
  Apple, Keychain sharing.
- **Versions:**
  - `CFBundleShortVersionString` (marketing version, for example `2.4.0`) is like `versionName`,
  - `CFBundleVersion` (build number) is like `versionCode`, and it must increase for each upload of
    the same version.

---

## 2. Code signing: certificates and provisioning profiles

| Piece | What it is | Android equivalent |
|---|---|---|
| **Signing certificate** (Apple Development / Apple Distribution) | your identity, with a private key in your Keychain | the upload key |
| **App ID** | the bundle id plus its capabilities | `applicationId` + manifest features |
| **Provisioning profile** | ties the certificate + app ID + (for development) device list + entitlements | no direct equivalent |
| **Entitlements** | capabilities the app is allowed to use (push, HealthKit, associated domains…) | permissions / features |

- **Automatic signing** in Xcode works for individuals and small teams.
- For CI and teams, use **fastlane match** (it stores certificates and profiles encrypted in a git
  repository or cloud bucket and installs them on CI), or **Xcode Cloud**, which manages signing
  for you.
- Use **App Store Connect API keys** (`.p8`) for CI uploads and automation, not a personal Apple ID
  with 2FA prompts.
- Certificates **expire** (distribution certificates after about a year). Put renewal dates on the
  team calendar. Expiring push certificates were a classic outage; prefer **APNs auth keys** (`.p8`
  tokens), which don't expire yearly.

---

## 3. Building and uploading (with KMP)

1. **The shared Kotlin code** is built as an Apple framework:
   - an **XCFramework**, consumed through Swift Package Manager or a direct embed,
   - or a CocoaPods integration (`kotlin("native.cocoapods")`),
   - or direct integration with the `embedAndSignAppleFrameworkForXcode` Gradle task in an Xcode
     build phase.
   Release builds must use the **release** Kotlin framework (optimized). Debug frameworks are big
   and slow.
2. **Archive:** Xcode → Product → Archive, or `xcodebuild archive` / fastlane `gym` in CI.
3. **Upload** to App Store Connect: Xcode Organizer, `xcrun altool` / Transporter, or fastlane
   `pilot` / `deliver`.
4. **Processing:** App Store Connect processes the build (minutes to an hour). Then it appears in
   TestFlight.
5. **Symbols:** upload **dSYMs** to Crashlytics (or your crash tool). Kotlin/Native crashes need the
   Kotlin framework's dSYM too, or the stack traces are unreadable (Phase 16 file 07, CrashKiOS).

**CI options:**
- **Xcode Cloud** (Apple's own),
- **GitHub Actions with macOS runners**,
- Bitrise, Codemagic.
iOS builds **require macOS**. KMP's iOS targets also compile only on macOS.

---

## 4. TestFlight

| | Internal testers | External testers |
|---|---|---|
| Who | up to 100 members of your App Store Connect team | up to 10,000 people by email or a **public link** |
| Review | no review | the **first build of each version needs Beta App Review** (usually quick) |
| Use | daily QA, developers | clinic pilots, beta users |

- Builds expire after **90 days**.
- Testers give feedback with screenshots from inside the app.
- Write "What to Test" notes for each build.

---

## 5. App Review: the rules that matter for MedicaLab

App Review is done by **people** following the **App Review Guidelines**. Typical review time is
about a day, but plan for rejections and re-submissions.

### Health and medical (Guideline 1.4.1 and related)
- Medical apps that could give **inaccurate data or harm** get extra scrutiny. You must be clear
  about **data and methodology**, and apps that claim diagnosis or measurement (for example
  measuring blood pressure with the phone camera) need validation. **Regulatory clearance documents**
  may be requested for regulated functions.
- Remind users to **consult a doctor**.
- Apps from a **legal entity** providing medical services are expected (not individuals pretending
  to be a clinic).
- **HealthKit:** only for health and fitness purposes, never for advertising or data mining, not
  stored in iCloud, and explained in your privacy policy. The HealthKit entitlement requires a clear
  use in the app.

### Privacy (Guideline 5.1)
- **Privacy policy** link in App Store Connect **and** inside the app.
- **Account deletion:** if users can create an account in the app, they must be able to **start
  deleting it inside the app** (5.1.1(v)), not just "email us".
- **Purpose strings** (`NSCameraUsageDescription`, `NSLocationWhenInUseUsageDescription`, …) in
  `Info.plist`. They must clearly explain the use. A vague text is a common rejection reason.
- **App Tracking Transparency (ATT):** you must ask before tracking users across apps and websites
  of other companies (for example ad attribution with the IDFA). Most medical apps should simply
  **not track**.
- **Privacy nutrition labels** ("App Privacy" in App Store Connect): declare the data you and your
  SDKs collect, its purpose, and whether it's linked to the user. This is like Play's Data safety
  form, and it must match reality.
- **Privacy manifests** (`PrivacyInfo.xcprivacy`): the app and many third-party SDKs must include
  one, declaring the data collected and the **"required reason APIs"** used (for example
  `UserDefaults`, file timestamps, system boot time) with an approved reason code. Uploads that use
  these APIs without a declared reason are rejected. **Check that the KMP framework and every SDK
  have correct manifests.**

### Payments (Guideline 3.1)
- **Digital content and features** in the app → **In-App Purchase** (like Play Billing, Phase 17 file 03).
- **Physical goods and services used outside the app** (3.1.5) → your own payment (Paymob, Stripe).
- **Person-to-person services (3.1.3(d)):** real-time, one-to-one services between two people (Apple's
  examples include **medical consultations** and tutoring) may use payment methods other than In-App
  Purchase. This is relevant for paid video consultations.
- Regional rules (for example in the EU under the DMA, and changes in the US after court rulings)
  allow external links or alternative payments in some cases, with conditions. Check the current
  guidelines.

### Sign-in (Guideline 4.8)
- If you offer third-party social login (Google, Facebook), you must also offer an equivalent
  privacy-friendly option (Sign in with Apple meets it). Phone/email login of your own doesn't
  trigger this rule.

### Other frequent rejection reasons
- Crashes or broken features during review: provide a **demo account** and notes for the reviewer
  (for example "use OTP 000000 for the test number" via a review-only backend path, carefully
  secured).
- Placeholder content, broken links, or incomplete metadata.
- Screenshots that don't match the app.
- Asking for permissions before they're needed.
- Hidden features or features unlocked remotely to avoid review (Guideline 2.3.1).

**If you're rejected:** reply in the **Resolution Center** with facts and screenshots. Fix it and
resubmit, or appeal to the App Review Board if you think the decision is wrong.

---

## 6. Release strategies

- **Manual release** after approval, so you choose the launch time (coordinate with the backend and
  with Android).
- **Phased release** for automatic updates: rolls out over **7 days** to users with automatic
  updates (it can be paused). Users can still update manually. This is like a Play staged rollout,
  but less granular.
- **Expedited review:** request it for critical fixes (security, a broken core feature). Use it rarely.
- **Forced updates:** same approach as Android: a minimum supported version from your API or Remote
  Config, and a blocking screen that links to the App Store (Phase 17 file 06).
- **Coordinate both platforms:** server changes must support both apps' old versions. Plan releases
  so a feature doesn't appear on Android two weeks before iOS unless that's intended (feature flags
  help).

---

## 7. Other setup you'll need

- **Push notifications:** APNs auth key in Firebase (if you use FCM for iOS) or your server. Request
  notification permission in context.
- **Universal links:** the `apple-app-site-association` file on your domain + the associated domains
  entitlement (the iOS version of Android App Links).
- **Export compliance:** declare encryption use (`ITSAppUsesNonExemptEncryption`). Standard HTTPS is
  usually exempt, but you still answer the question.
- **Age rating** questionnaire, **localization** of metadata and screenshots (EN/AR/FR), and the
  **App Store product page** (screenshots per device size, preview videos, keywords).
- **App Store Connect analytics, crash reports and Xcode Organizer metrics** (launch time, hangs,
  battery), the iOS equivalent of Android vitals.

---

## Pitfalls

- A personal developer account for a company app.
- Signing set up by hand on one Mac, so CI breaks when that person is away.
- Expired certificates or push certificates causing outages.
- Missing or wrong privacy manifests in SDKs, or the KMP framework without required reason
  declarations.
- Privacy labels that don't match what SDKs collect.
- No in-app account deletion.
- Using In-App Purchase for physical services, or your own payment for digital features.
- No demo account for the reviewer (or an insecure review backdoor).
- Not uploading dSYMs (unreadable crashes, especially from Kotlin/Native).
- Planning a launch date without time for review and rejections.

---

## Interview questions

1. What are certificates, provisioning profiles and entitlements, and how do they relate?
2. How do you automate iOS signing in CI?
3. Internal vs external TestFlight testing?
4. What extra review rules apply to medical apps?
5. What are privacy manifests and required reason APIs?
6. When can an iOS app take payments without In-App Purchase?
7. What's needed for account deletion on iOS?
8. Phased release on iOS vs staged rollout on Play?
9. How does a KMP framework get into the iOS app, and what's special about crash symbols?

---

## Exercises

1. **Signing in CI.** Set up fastlane match (or Xcode Cloud) for the MedicaLab iOS app, and build and
   upload a TestFlight build from CI with an App Store Connect API key.
2. **Privacy audit.** List every SDK in the iOS app with its privacy manifest status. Write the App
   Privacy answers. Make sure they match the Android Data safety form.
3. **Review readiness.** Write the App Review notes for MedicaLab: a demo account, what the medical
   features do and don't do, and the payment model (with the guideline numbers).
4. **Account deletion.** Implement in-app account deletion with a server endpoint, for both iOS and
   Android (Play also requires a deletion path).
5. **Release plan.** Write a release checklist for a coordinated Android + iOS release: backend
   compatibility, flags, Play staged rollout, iOS phased release, forced update rules, monitoring.

---

## Resources (with what you'll learn there)

### Official documentation
- **App Review Guidelines**: https://developer.apple.com/app-store/review/guidelines/
  - All rules: safety and medical (1.4.1), payments (3.1, including 3.1.3(d) person-to-person
    services), sign-in (4.8), privacy (5.1, account deletion).
- **App Store Connect Help**: https://developer.apple.com/help/app-store-connect/
  - Creating apps, uploading builds, TestFlight, phased releases, metadata and App Privacy.
- **TestFlight overview**: https://developer.apple.com/testflight/
  - Internal and external testing limits and Beta App Review.
- **Privacy manifest files** and **Describing use of required reason API**: https://developer.apple.com/documentation/bundleresources/privacy-manifest-files
  - What must be declared, by the app and by SDKs, and the approved reason codes.
- **App privacy details on the App Store (nutrition labels)**: https://developer.apple.com/app-store/app-privacy-details/
  - How to answer the privacy questions, including data collected by SDKs.
- **Offering account deletion in your app**: https://developer.apple.com/support/offering-account-deletion-in-your-app/
  - Apple's requirements and recommendations.
- **Code signing (Xcode documentation)**: https://developer.apple.com/documentation/xcode/distribution
  - Certificates, profiles, automatic signing and distribution.
- **HealthKit: Protecting user privacy**: https://developer.apple.com/documentation/healthkit/protecting_user_privacy
  - Authorization, data use rules, and review expectations.
- **Supporting universal links**: https://developer.apple.com/documentation/xcode/supporting-universal-links-in-your-app
  - The `apple-app-site-association` file and associated domains.
- **Kotlin Multiplatform: iOS integration methods** and **publishing your app**: https://kotlinlang.org/docs/multiplatform/multiplatform-ios-integration-overview.html
  - XCFramework, SPM, CocoaPods and direct integration, and release considerations.
- **fastlane docs (match, gym, pilot, deliver)**: https://docs.fastlane.tools/
  - Automating signing, builds, TestFlight and App Store submission.

### Articles (search by exact title)
- **"App Store review: common rejection reasons"** (Apple "App Review" page and its "Avoiding common issues" section)
  - Apple's own list of the most frequent problems.
- **"Code signing explained"** / **"iOS code signing demystified"** (community articles, e.g. objc.io issue on code signing)
  - A clear explanation of certificates, profiles and entitlements.
- **"Shipping a Kotlin Multiplatform app to the App Store"** (Touchlab blog / JetBrains KMP blog case studies)
  - Real experiences with framework integration, crash reporting and CI for KMP iOS apps.

---

## Checklist

- [ ] I understand certificates, profiles and entitlements, and signing is automated in CI
- [ ] I can upload builds and run internal and external TestFlight tests
- [ ] My app meets the medical, privacy, payment and sign-in guidelines
- [ ] Privacy manifests and App Privacy answers are complete and accurate
- [ ] dSYMs (including Kotlin/Native) are uploaded, and releases are coordinated with Android

## My notes

_Write your 5-line summary here after finishing the file._
