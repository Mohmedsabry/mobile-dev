# Code Protection, Reverse Engineering and Privacy

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01–03, Phase 7 file 03 (R8)

## Why it matters

Anyone can download your APK and read it in minutes. You need to know **what an attacker sees**,
so you:
- never ship secrets,
- don't rely on client-side checks,
- understand the real (and limited) value of obfuscation and root detection.

On the privacy side, Google Play requires accurate **Data safety** declarations, and regulators
and users expect **data minimization**. Health apps get extra scrutiny.

---

## 1. Reverse engineering your own app

### The tools

| Tool | What it does |
|---|---|
| **jadx** (jadx-gui) | decompiles DEX → readable Java-like code, resources, manifest. Search for strings and classes |
| **apktool** | decodes resources and the manifest to near-original XML, disassembles to **smali**. Can **rebuild** a modified APK |
| **dex2jar + JD-GUI / Bytecode Viewer** | alternative decompilers |
| **Frida** | injects JavaScript into a running process to hook any method at runtime (bypass checks, log arguments, dump decrypted data) |
| **objection** | Frida-based toolkit: SSL pinning bypass, root detection bypass, Keystore exploration |
| **MobSF** | automated static and dynamic analysis reports |
| **Burp Suite / mitmproxy / HTTP Toolkit** | intercept API traffic (with pinning bypassed on test devices) |

```bash
# Decompile your own release APK
jadx-gui app-release.apk
apktool d app-release.apk -o decoded/
grep -rniE "api[_-]?key|secret|password|token|https?://" decoded/ | head -50
```

### What an attacker finds in a typical APK
- **All strings:** API base URLs, endpoints, feature flag names, error messages,
  **hard-coded keys and secrets**.
- **The full manifest:** exported components, permissions, deep link schemes.
- **Resources:** layouts, raw files, JSON configs, `google-services.json` values (in resources).
- **Code logic:** decompiled. R8 renames classes and methods, but the **logic, string literals and
  Android/framework API calls remain readable**.
- **Native libraries** (`.so`): harder (needs Ghidra/IDA), but not secret.

### What R8 obfuscation does and doesn't hide
- ✅ Renames your classes, methods and fields (`a.b.c()`), and removes unused code. This slows down
  understanding.
- ❌ **Doesn't** hide strings, resource contents, framework calls (`Cipher.getInstance("AES/…")`
  stays readable), network traffic, the manifest, or logic structure.
- ❌ **Doesn't** stop Frida from hooking at runtime.
- **Commercial obfuscators** (DexGuard, Promon SHIELD, Appdome, Guardsquare) add string
  encryption, control-flow obfuscation, anti-tampering, anti-hooking and RASP (runtime application
  self-protection). They raise the cost, but they're not unbreakable.

**The core lesson:** the client is in the attacker's hands. **Security decisions belong on the
server.** Client protections only raise the cost of attacks.

---

## 2. Secrets in APKs

### What's "secret"?
| Value | Secret? | Notes |
|---|---|---|
| Backend base URL | no | it's visible in traffic anyway |
| Google Maps API key | not really, but **restrict it** | restrict by Android package + SHA-1 signing cert and by API in the Cloud console |
| Firebase config (`google-services.json`) | no, by design | protect data with **Firebase Security Rules** and **App Check**, not by hiding config |
| OAuth client ID | no | public client (file 03) |
| OAuth client **secret** | **yes**, so don't use one in mobile | use PKCE |
| Payment provider **secret key** / server API keys / DB credentials / signing keys | **yes, NEVER in the app** | keep them on the backend. The app calls your backend, and the backend calls the provider |
| Encryption keys for local data | must not be hard-coded | generate in the Keystore (file 02) |

### "Hiding" secrets doesn't work
Putting secrets in:
- `BuildConfig`,
- `local.properties` → BuildConfig,
- NDK native code,
- XOR'd strings,
- the Secrets Gradle Plugin

keeps them **out of git** (good!) but **not out of the APK**. Anyone can extract them with jadx,
`strings` on the `.so`, or Frida at runtime.

**The fix is architectural:**
- **Backend proxy:** the app calls your backend (authenticated user). The backend holds the third-party
  secret and calls the provider.
- **Short-lived, scoped tokens** issued by your backend (for example a 10-minute upload URL, or a
  video SDK room token for one call).
- **Restricted keys** where a client key is unavoidable (Maps): restrict them by app signature and
  API, and use quotas and alerts.
- **App attestation** (Play Integrity / Firebase App Check) so only your genuine app can call your
  backend's sensitive endpoints.

### Keep secrets out of git too
- `local.properties` and `secrets.properties` in `.gitignore`, the **Secrets Gradle Plugin** for
  build-time values, and CI secrets in GitHub Actions secrets (Phase 9).
- Scan with gitleaks (file 01).

---

## 3. Root, emulator and tampering detection: and its limits

### What you can detect
- **Root:**
  - `su` binaries,
  - Magisk packages and artifacts,
  - test-keys builds,
  - writable system partitions,
  - root management apps.
  - (RootBeer-style libraries check a dozen signals.)
- **Emulators:** build properties (`ro.kernel.qemu`, `generic` fingerprints), sensors and
  telephony absence.
- **Debugger/hooking:** `Debug.isDebuggerConnected()`, Frida server ports and artifacts, unexpected
  libraries in `/proc/self/maps`.
- **Tampering:** a signing certificate different from yours, an installer that isn't Play, a
  modified DEX checksum.

### Why it's weak on its own
- **Every client-side check can be bypassed:**
  - Magisk hides root (DenyList, Zygisk modules),
  - Frida hooks your `isRooted()` to return `false`,
  - apktool patches the check out and re-signs the app.
- **False positives** hurt legitimate users (custom ROM enthusiasts, some OEM builds, developers).
- It's an arms race that costs maintenance.

### What to do instead (or in addition)
- **Server-side attestation:** Play Integrity verdicts (file 03) are much harder to fake than local
  checks, because the verdict is signed by Google, checked on your server, and hardware-backed for
  `MEETS_STRONG_INTEGRITY`.
- **Risk-based responses:** don't crash the app on root. Limit high-risk features (payments, bulk
  data export), require step-up authentication, or flag the account for fraud review.
- **Design so that a compromised client can't do damage:** server-side authorization, rate limits,
  and amounts and prices computed on the server.
- **For a health app:** patients on rooted phones still deserve access to their own data. Consider
  warning them ("Your device may not be secure") instead of blocking.

---

## 4. Privacy engineering

### Google Play Data safety form
You must declare, for the app **and all SDKs inside it**:
- what data types are **collected** (sent off device) and **shared** (to third parties):
  location, personal info, **health and fitness**, messages, photos, files, app activity, device
  IDs, crash logs…
- the **purposes** (app functionality, analytics, advertising, fraud prevention, personalization),
- whether collection is **optional** or required,
- **encryption in transit**,
- whether users can **request deletion**.

Inaccurate declarations lead to Play enforcement (app removal or update rejection). **SDKs count:**
if your analytics SDK collects device IDs, you collect device IDs. Check each SDK's data
disclosure docs.

### Permissions minimization
- Request **only** what's needed, **when** it's needed, with an explanation **before** the system
  dialog (rationale).
- Prefer **permission-less alternatives:**
  - **Photo Picker** instead of storage or media permissions,
  - `ACTION_CREATE_DOCUMENT` instead of storage,
  - approximate location (`ACCESS_COARSE_LOCATION`) for "clinics near me",
  - the Contacts Picker intent instead of `READ_CONTACTS`,
  - the SMS Retriever API instead of `READ_SMS`,
  - **Credential Manager** instead of account permissions.
- **Sensitive permissions** (SMS, call log, all-files access, background location, accessibility
  services) require Play declarations and justification. Avoid them.
- Android 12+'s **Privacy Dashboard** and mic/camera indicators show users your access, so
  surprises damage trust.

### Analytics and consent
- **No PII or PHI in analytics events:** no names, phone numbers, emails, diagnoses, doctor
  specialties tied to identifiable users, or free-text inputs. Use event names and coarse,
  non-identifying parameters (`booking_completed`, `{specialty_group: "internal"}`, maybe not even
  that).
- **Pseudonymous IDs** (random, resettable), not phone numbers or national IDs, as analytics user
  IDs.
- **Consent:**
  - GDPR/ePrivacy requires consent for non-essential analytics and advertising in the EU,
  - in some regions you need a consent screen (**Google's Consent Mode v2** for Firebase/Google
    Ads in the EEA),
  - respect opt-outs (`FirebaseAnalytics.setAnalyticsCollectionEnabled(false)`).
- **Crash reports** can contain PHI (exception messages with user data, breadcrumbs, screenshots
  attached by some SDKs). Scrub them with `beforeSend` hooks (Sentry) and custom key hygiene
  (Crashlytics).
- **Data retention:** set the shortest useful retention in analytics consoles.

### Logging PII
- A release logging policy:
  - Timber with a release tree that only sends warnings and errors to crash reporting,
  - **redaction helpers** (`maskPhone("01012345678") → "010*****678"`),
  - never log request or response bodies for medical endpoints.
- **Lint/Detekt rule:** forbid `Log.d` / `println` in production code.
- Logs on device are readable by the app itself and through `adb logcat` on debuggable builds, and
  bug reports (`adb bugreport`) include logcat. Assume logs leak.

### Data deletion and access
- Google Play requires **account deletion** in-app **and** via a web link for apps with account
  creation, and the deletion must include associated data (or explain what's retained, and why).
- Support **data export** requests (GDPR access and portability) through the backend.

### Privacy Sandbox and advertising IDs
- The **Advertising ID** (`AdvertisingIdClient`) is resettable, and users can **delete it**
  (Android 12+ returns zeros if they opt out). Apps targeting Android 13+ must declare the
  `com.google.android.gms.permission.AD_ID` permission to access it.
- **Privacy Sandbox on Android** (Topics API, Protected Audience, Attribution Reporting, SDK
  Runtime) was Google's plan to reduce cross-app tracking. Its rollout has changed several times
  (Google announced in 2025 that it was winding down parts of Privacy Sandbox). **Check the current
  status** before relying on any of it.
- **For a health app, the simplest stance is no advertising SDKs at all.** Health data + ad
  tracking is a regulatory and reputational minefield (the US FTC has acted against health apps,
  for example GoodRx and BetterHelp, for sharing health data with advertisers).

### Privacy by design checklist
1. Do we need this data? (minimize)
2. Can we process it on device instead? (local-first)
3. Can we store less precise data? (year of birth instead of full date, if possible)
4. Who receives it? (SDK inventory)
5. How long do we keep it? (retention)
6. Can the user see, export and delete it? (rights)
7. Is it protected in transit, at rest, in logs, in backups, and in notifications? (files 01–03)

---

## Pitfalls

1. Believing R8 or NDK hides secrets.
2. Payment or server secret keys in the app.
3. Unrestricted Google API keys.
4. Firebase data protected only by "hidden" config (no Security Rules / App Check).
5. Hard-crashing on rooted devices (bad UX, easily bypassed anyway).
6. An inaccurate Data safety form, or forgetting SDK data collection.
7. Requesting permissions upfront without a rationale or alternatives.
8. PII or PHI in analytics, crash reports or logs.
9. Advertising SDKs in a health app.

---

## Interview questions

1. What can an attacker learn by decompiling your APK? What does R8 hide?
2. How do you handle third-party API secrets in a mobile app?
3. Is `google-services.json` a secret? How is Firebase data protected?
4. What are the limits of root detection? What's a better approach?
5. What does Frida enable for attackers and testers?
6. What goes into the Play Data safety form? How do SDKs affect it?
7. How do you minimize permissions? Give permission-less alternatives.
8. How do you keep PII out of analytics and crash reports?
9. What privacy risks are specific to health apps?

---

## Exercises

1. **Decompile yourself.** Decompile both apps' release APKs with jadx and apktool. List everything
   sensitive or useful to an attacker (keys, endpoints, exported components, debug flags, feature
   flags). Fix or document each item.
2. **Key restriction.** Make sure every Google API key used by the apps is restricted by package +
   signing certificate and API.
3. **PII scrub.** Remove PII and PHI from logs, analytics events and crash report metadata in one
   app. Add a Detekt rule or lint check against `Log.d` in main code.
4. **Data safety.** Fill a mock Data safety form for MedicaLab (and compare it with what the
   MedicaProf store listing declares), including all SDKs.
5. **Permission audit.** List all permissions in both merged manifests with their purpose. Replace
   at least one with a permission-less alternative.
6. **Frida lab.** On an emulator, use Frida/objection against your **own** debug app to bypass a
   client-side check. This shows why server-side enforcement matters.

---

## Resources (with what you'll learn there)

### Official documentation
- **Google Play Data safety section**: https://support.google.com/googleplay/android-developer/answer/10787469
  - What to declare, definitions of collection vs sharing, SDK responsibilities, and enforcement.
- **Permissions on Android / best practices**: https://developer.android.com/privacy-and-security/minimize-permission-requests
  - Permission-less alternatives (photo picker, intents) and when permissions are really needed.
- **Request runtime permissions**: https://developer.android.com/training/permissions/requesting
  - The rationale flow, handling denial, and the Activity Result API.
- **Privacy best practices**: https://developer.android.com/privacy-and-security/about
  - Data minimization, transparency, user control, and the Privacy Dashboard.
- **Advertising ID**: https://support.google.com/googleplay/android-developer/answer/6048248
  - Usage rules, the AD_ID permission requirement, and user opt-out behavior.
- **Privacy Sandbox on Android**: https://privacysandbox.google.com/
  - The current status of Topics, Attribution, SDK Runtime (verify, as plans changed in 2025).
- **Secrets Gradle Plugin**: https://github.com/google/secrets-gradle-plugin
  - Keeping keys out of version control (not out of the APK!).
- **API key restrictions (Google Cloud)**: https://cloud.google.com/docs/authentication/api-keys#adding-application-restrictions
  - Restricting keys to Android apps and specific APIs.
- **Firebase App Check**: https://firebase.google.com/docs/app-check
  - Protecting backend resources with Play Integrity-based attestation.
- **Play account deletion requirements**: https://support.google.com/googleplay/android-developer/answer/13327111
  - In-app and web deletion requirements and the data deletion expectations.
- **OWASP MASTG: Reverse engineering and tampering (Android)**: https://mas.owasp.org/MASTG/
  - Static and dynamic analysis techniques, Frida usage, and testing resilience controls.

### Tools
- **jadx**: https://github.com/skylot/jadx (decompiler with GUI, search, deobfuscation helpers)
- **apktool**: https://apktool.org/ (resource decoding, smali, rebuilding)
- **Frida**: https://frida.re/ (dynamic instrumentation; the official docs have Android tutorials)
- **objection**: https://github.com/sensepost/objection (Frida-powered mobile exploration)

### Articles and talks (search by exact title)
- **"Hiding secrets in Android apps"** / **"Your API keys are not safe in your Android app"**,
  *ProAndroidDev* / Guardsquare blog
  - Demonstrations of extracting "hidden" keys from BuildConfig, NDK and obfuscated code.
- **"Root detection is a losing battle"** / **"Android root detection bypass with Frida"**, mobile
  security blogs (NowSecure, Guardsquare)
  - How bypasses work, and why attestation plus server-side controls are better.
- **"FTC Enforcement Action: GoodRx"** (2023) and **"BetterHelp"** (2023), ftc.gov press releases
  - Real penalties for health apps sharing health data with advertising platforms. Essential
    context for product decisions.
- **"Privacy by Design: The 7 Foundational Principles"**, Ann Cavoukian
  - The original privacy-by-design framework referenced by GDPR Art. 25.
- **The Mobile Application Hacker's Handbook** (Chell et al.)
  - The attacker's perspective on Android and iOS apps. Older, but the methodology is solid.

---

## Checklist

- [ ] I decompiled my own app and removed what shouldn't be there
- [ ] No server secrets ship in the APK, and client keys are restricted
- [ ] I understand root detection's limits and prefer attestation
- [ ] Logs and analytics contain no PII or PHI
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
