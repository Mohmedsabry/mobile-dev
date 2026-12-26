# Mobile Threat Modeling and OWASP MASVS

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** Phases 4–5

## Why it matters

MedicaProf handles **health data**, one of the most sensitive categories of personal data:
- diagnoses, prescriptions, allergies,
- appointments with specific specialists (which alone can reveal conditions),
- chat with doctors.

A breach harms real people and can bring legal penalties and loss of trust. Security isn't a
feature you add at the end. It's a way of thinking you apply from design onward. Threat modeling
and OWASP MASVS give you a structured way to do that.

---

## 1. Threat modeling

**Threat modeling** asks four questions (Adam Shostack's framework):
1. **What are we working on?** Draw the system: components, data flows, trust boundaries.
2. **What can go wrong?** Enumerate threats (STRIDE helps).
3. **What are we going to do about it?** Mitigate, accept, transfer or eliminate.
4. **Did we do a good job?** Review and validate.

### Step 1: data flow diagram (DFD)

```
┌────────────┐   HTTPS   ┌──────────────┐        ┌───────────────┐
│ Patient app │ ────────► │ API gateway  │ ─────► │ Booking svc   │──► DB (PHI)
│ (device)    │ ◄──────── │ (auth, rate  │        └───────────────┘
└─────┬──────┘           │  limiting)   │        ┌───────────────┐
      │ local storage     └──────┬───────┘ ─────► │ Chat svc      │──► object storage (attachments)
      ▼                          │                └───────────────┘
 [Room, DataStore, cache]        ▼
                          ┌──────────────┐   push   ┌─────────┐
                          │ Notification │ ───────► │  FCM    │ ──► device
                          └──────────────┘          └─────────┘
 ─ ─ ─ trust boundaries: device ↔ network ↔ backend ↔ third parties (FCM, payment, video SDK) ─ ─ ─
```

Mark **trust boundaries**: wherever data crosses from one trust level to another (the user's
device to your server, your server to Google, your app to another app through intents). Threats
cluster at boundaries.

### Step 2: STRIDE

| Threat | Violates | Mobile examples | Typical mitigations |
|---|---|---|---|
| **S**poofing | authentication | stolen tokens replayed; fake app impersonating yours; deep link spoofing another user's ID | strong auth (OAuth + PKCE), token binding, Play Integrity, App Links verification |
| **T**ampering | integrity | modified APK, MITM changing requests, editing local DB/prefs on a rooted device, intent injection | TLS, server-side validation (never trust the client), signature checks, integrity checks |
| **R**epudiation | non-repudiation | doctor denies changing a prescription | server-side audit logs with user, time, device. Immutable logs |
| **I**nformation disclosure | confidentiality | PHI in logs, backups, screenshots, notifications, unencrypted cache, exported components, clipboard | encryption at rest, `no-store`, `FLAG_SECURE`, backup rules, log hygiene, minimal data |
| **D**enial of service | availability | crash via malformed deep link or intent; API abuse draining quotas | input validation, rate limiting, robust parsing |
| **E**levation of privilege | authorization | patient accessing another patient's records by changing an ID (IDOR); exported activity bypassing login | **server-side authorization on every request**, non-exported components, permission checks |

### Step 3: a threat table

| # | Component/flow | Threat (STRIDE) | Risk (likelihood × impact) | Mitigation | Status |
|---|---|---|---|---|---|
| T1 | `GET /patients/{id}/records` | E: IDOR, changing `id` returns another patient's records | High | backend checks the record belongs to the caller. UUIDs (defense in depth, not a fix) | verify with backend |
| T2 | Room cache of lab results | I: readable on a rooted or stolen device | Medium | SQLCipher/encrypted fields, clear on logout, don't cache what isn't needed | todo |
| T3 | Push notifications | I: diagnosis text on the lock screen | High | generic text + `VISIBILITY_PRIVATE` | todo |
| T4 | Booking deep link `medicaprof://book?doctor=…` | T/S: crafted links with injected params | Medium | App Links, validate params, confirm before actions | todo |
| T5 | Refresh token in prefs | I/S: extraction from backups | High | Keystore-encrypted storage, excluded from backup | todo |

Use risk ratings (for example likelihood × impact, or DREAD/CVSS-style) to prioritize.

**Tools:** OWASP Threat Dragon (free), Microsoft Threat Modeling Tool, or a whiteboard + a
spreadsheet. The thinking matters more than the tool.

---

## 2. OWASP MASVS and MASTG

- **MASVS (Mobile Application Security Verification Standard):** **what** a secure app must
  satisfy, as testable controls.
- **MASTG (Mobile Application Security Testing Guide):** **how** to test each control, with
  techniques, tools and code examples for Android and iOS.
- **MASWE (Mobile Application Security Weakness Enumeration):** a catalog of weaknesses linking
  MASVS to tests.

### MASVS v2 control groups

| Group | Focus | Examples for MedicaProf |
|---|---|---|
| **MASVS-STORAGE** | secure storage of sensitive data | no PHI or tokens in plain prefs, logs, backups or external storage |
| **MASVS-CRYPTO** | correct use of cryptography | Keystore keys, AES-GCM via Tink, no hard-coded keys, no custom crypto |
| **MASVS-AUTH** | authentication and authorization | OAuth/OIDC done right, biometric unlock tied to keys, server-side authorization |
| **MASVS-NETWORK** | secure network communication | TLS everywhere, no cleartext, certificate validation, (optional) pinning |
| **MASVS-PLATFORM** | secure interaction with the OS and other apps | exported components, intents, WebViews, deep links, clipboard, screenshots |
| **MASVS-CODE** | code quality and secure development | input validation, up-to-date dependencies, no debug code in release |
| **MASVS-RESILIENCE** | resistance to reverse engineering and tampering | obfuscation, integrity checks, Play Integrity (Phase 8, file 04) |
| **MASVS-PRIVACY** | user privacy | data minimization, consent, transparency, deletion (added in v2) |

### Verification profiles
- **MAS-L1:** baseline security for all apps.
- **MAS-L2:** defense in depth for apps handling sensitive data (**health apps should target L2**).
- **MAS-R:** resilience against reverse engineering (for apps with high-value IP or anti-fraud
  needs).

---

## 3. OWASP Mobile Top 10 (2024)

| # | Risk | What it looks like | Medical app example |
|---|---|---|---|
| **M1** | Improper credential usage | hard-coded API keys/secrets, credentials in code or logs | a payment secret key in `BuildConfig` |
| **M2** | Inadequate supply chain security | malicious or vulnerable SDKs, compromised build pipeline | an outdated analytics SDK leaking device IDs |
| **M3** | Insecure authentication/authorization | weak session handling, client-side-only checks, IDOR | the "doctor mode" toggle checked only in the app |
| **M4** | Insufficient input/output validation | SQL injection in raw queries, WebView XSS, path traversal in file names | a chat attachment name `../../shared_prefs/x.xml` |
| **M5** | Insecure communication | cleartext HTTP, accepting all certificates, sensitive data in URLs | `TrustManager` that trusts everything "for testing" left in release |
| **M6** | Inadequate privacy controls | collecting more than needed, PII in analytics, no consent | sending diagnosis names as analytics event params |
| **M7** | Insufficient binary protections | no obfuscation, easy tampering, secrets extractable | premium features unlocked by patching the APK |
| **M8** | Security misconfiguration | `android:exported="true"` by mistake, `debuggable`, `allowBackup`, broad FileProvider paths | an exported activity opening medical records without login |
| **M9** | Insecure data storage | PHI in plain files, SD card, logs, caches, screenshots | lab PDF saved to public Downloads unencrypted |
| **M10** | Insufficient cryptography | ECB mode, MD5/SHA-1 for passwords, static IVs, home-made crypto | "encrypting" with Base64 or XOR |

---

## 4. Platform-specific attack surface (Android)

- **Exported components:** since Android 12, components with intent filters must declare
  `android:exported` explicitly. Every exported Activity, Service, Receiver or Provider is an entry
  point for other apps. Audit them in the **merged manifest**, because libraries add components.
- **Intents:**
  - validate incoming intent extras (they're attacker-controlled),
  - use explicit intents for internal communication,
  - beware **intent redirection** (forwarding an untrusted intent inside your app),
  - `PendingIntent` must be `FLAG_IMMUTABLE` (required since Android 12) unless mutability is
    needed.
- **WebViews:**
  - disable JavaScript unless needed,
  - never `addJavascriptInterface` with untrusted content,
  - don't load arbitrary URLs from deep links,
  - `setAllowFileAccess(false)`,
  - use `WebViewAssetLoader` for local content.
- **Deep links:** treat parameters as untrusted input (Phase 3, file 08).
- **Content providers:** `exported=false` by default, with permission protection and parameterized
  queries.
- **Clipboard:** Android 13+ shows a toast when apps read the clipboard. Mark sensitive copied data
  with `ClipDescription.EXTRA_IS_SENSITIVE`.
- **Tapjacking / overlays:** `filterTouchesWhenObscured` for critical buttons (confirm payment);
  `setHideOverlayWindows(true)` (Android 12+) on sensitive screens.
- **Screenshots and recents:** `FLAG_SECURE` on screens with PHI (file 02).

---

## 5. Health data regulations (high level, not legal advice)

| Regulation | Scope | Key points for app developers |
|---|---|---|
| **GDPR** (EU) | personal data of people in the EU | **Art. 9: health data is a "special category"**, so processing needs explicit consent or another specific legal basis. Data minimization, purpose limitation, right of access, erasure and portability, breach notification within 72h, DPIA (Data Protection Impact Assessment) for high-risk processing, privacy by design (Art. 25) |
| **HIPAA** (US) | covered entities and their business associates handling PHI | Privacy Rule, Security Rule (administrative, physical and technical safeguards: access control, audit controls, integrity, transmission security), Breach Notification Rule, BAAs with vendors (cloud, analytics) |
| **Egypt Personal Data Protection Law No. 151 of 2020** | personal data processed in Egypt | sensitive data (including health) needs explicit written consent and licensing/permits from the Data Protection Center. Its executive regulations were still being finalized for years. Check current status with legal |
| **Saudi PDPL, UAE PDPL** | regional regulations | similar principles: consent, sensitive data rules, cross-border transfer restrictions |

Developer-level principles that satisfy most regulations:
- **Data minimization:** collect, store, cache and log only what's needed.
- **Purpose limitation:** don't reuse health data for marketing.
- **Encryption** in transit and at rest.
- **Access control and audit logs** (server side).
- **Retention limits** and **deletion** (account deletion is also required by Google Play for apps
  with accounts: in-app and on the web).
- **Third parties:** every SDK that receives data is a processor. Review what analytics, crash
  reporting and video SDKs collect.
- **Breach readiness:** know how to revoke tokens, force logout and notify.

---

## 6. Security in the SDLC

| Phase | Practice |
|---|---|
| Design | threat modeling for new features touching sensitive data, privacy review |
| Code | secure coding guidelines, code review checklist (exported components, logging, crypto, storage) |
| Dependencies | **Dependabot/Renovate**, OWASP Dependency-Check or Snyk/OSV-Scanner for known CVEs, SBOM (CycloneDX Gradle plugin), Gradle **dependency verification** (`verification-metadata.xml`) against supply chain attacks |
| Secrets | **never commit secrets**: `gitleaks`/`trufflehog` pre-commit and in CI, GitHub secret scanning + push protection, rotate any leaked secret immediately (deleting the commit isn't enough) |
| Static analysis | Android Lint security checks, Detekt, MobSF (Mobile Security Framework) static scan of the APK, Semgrep rules |
| Dynamic testing | MobSF dynamic analysis, Frida/objection for runtime testing, a proxy (Burp/mitmproxy) for API testing |
| Release | signing key protection (Play App Signing), release build checks (not debuggable, minified) |
| Operations | monitoring, incident response, a vulnerability disclosure policy (`security.txt`), bug bounty |

---

## Pitfalls

1. "Security is the backend's job". The client leaks plenty: storage, logs, components.
2. Client-side authorization checks without server enforcement.
3. Never auditing the merged manifest for exported components.
4. Analytics and crash SDKs receiving PHI.
5. Secrets committed to git (even private repos), and not rotated after a leak.
6. No threat modeling until a pentest finds problems late.
7. Assuming regulations don't apply because the company is small.

---

## Interview questions

1. How do you threat-model a mobile feature? Explain STRIDE with mobile examples.
2. What's OWASP MASVS? What are its control groups and verification levels?
3. Name five OWASP Mobile Top 10 risks with examples.
4. What's an IDOR? Why can't the app fix it alone?
5. What are the main Android platform attack surfaces?
6. What does GDPR say about health data?
7. How do you keep secrets out of git, and what do you do if one leaks?
8. How do you secure the dependency supply chain?

---

## Exercises

1. **Threat model.** Threat-model the MedicaProf booking flow: a DFD with trust boundaries, a
   STRIDE table with at least ten threats, risk ratings and mitigations.
2. **MASVS gap analysis.** Map both apps against MAS-L1 (and L2 for storage, crypto and auth).
   List the gaps with priorities.
3. **Secrets and dependencies.** Run `gitleaks detect` on both repos (full history) and run
   OSV-Scanner or Dependency-Check. Triage the results.
4. **Manifest audit.** Inspect the merged manifests: list every exported component, its purpose,
   and whether it validates input.
5. **Privacy inventory.** List every piece of personal or health data each app collects, where it's
   stored, who receives it (SDKs), and the retention.

---

## Resources (with what you'll learn there)

### Official documentation and standards
- **OWASP MASVS**: https://mas.owasp.org/MASVS/
  - All controls by group, verification profiles (L1, L2, R), and the v2 changes (privacy group).
- **OWASP MASTG**: https://mas.owasp.org/MASTG/
  - Android testing techniques: static and dynamic analysis, storage, crypto, network, platform,
    resilience. Includes tools and test apps.
- **OWASP MASWE**: https://mas.owasp.org/MASWE/
  - The mobile weakness catalog mapped to MASVS and tests.
- **OWASP Mobile Top 10 (2024)**: https://owasp.org/www-project-mobile-top-10/
  - Each risk with description, examples, and prevention.
- **Android app security best practices**: https://developer.android.com/privacy-and-security/security-best-practices
  - Google's checklist: communication, permissions, data storage, WebViews, and updates.
- **Android security tips / risks catalog**: https://developer.android.com/privacy-and-security/risks
  - Specific Android vulnerabilities (intent redirection, tapjacking, pending intents, and more)
    with mitigations.
- **OWASP Threat Modeling / Threat Dragon**: https://owasp.org/www-project-threat-dragon/
  - Free threat modeling tool with STRIDE support.
- **GDPR text (Art. 9, 25, 32, 33, 35)**: https://gdpr-info.eu/
  - Readable text of each article. Read Art. 9 (special categories) and Art. 32 (security of
    processing).
- **HHS: HIPAA Security Rule summary**: https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html
  - Administrative, physical and technical safeguards explained.
- **Google Play: User Data policy / account deletion requirement**: https://support.google.com/googleplay/android-developer/answer/10144311
  - Data handling rules, prominent disclosure, and account deletion requirements.
- **MobSF**: https://github.com/MobSF/Mobile-Security-Framework-MobSF
  - Automated static and dynamic security analysis for APKs.
- **gitleaks**: https://github.com/gitleaks/gitleaks
  - Detecting secrets in git history, pre-commit and CI usage.

### Books and articles (search by exact title)
- **Threat Modeling: Designing for Security** (Adam Shostack)
  - The four-question framework, STRIDE in depth, and practical diagrams. The standard book.
- **"Threat Modeling Manifesto"**: https://www.threatmodelingmanifesto.org/
  - Values and principles of threat modeling from industry practitioners.
- **"Android Security Internals"** (Nikolay Elenkov)
  - How Android's security model works (permissions, sandboxing, keystore, package signing).
  - Older but foundational.
- **"OWASP Cheat Sheet Series"**: https://cheatsheetseries.owasp.org/
  - Concise guides (authentication, cryptographic storage, logging, threat modeling) useful for app
    and backend work.
- **"Oversecured blog"**: https://blog.oversecured.com/
  - Real Android vulnerabilities found in popular apps (intent redirection, content provider
    leaks), explained in detail.

---

## Checklist

- [ ] I threat-modeled a real flow with STRIDE
- [ ] I mapped my apps against MASVS and listed gaps
- [ ] I scanned for secrets and vulnerable dependencies
- [ ] I audited exported components and the privacy data inventory
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
