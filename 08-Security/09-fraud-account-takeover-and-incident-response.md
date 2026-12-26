# Fraud, Account Takeover, Malware and Security Incident Response

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 03 (auth), 05 (HMAC, integrity) and 06 (platform security), Phase 11 file 05 (server auth), Phase 12 incident response basics

## Why it matters

Most attacks on real apps aren't clever exploits. They're **abuse at scale**:
- bots trying leaked passwords,
- SMS OTP fraud that costs thousands of dollars in a night,
- SIM swaps to steal accounts,
- banking-style malware that reads the screen,
- scammers who call users and ask them to share their screen,
- fake doctors, prescription fraud, promo abuse.

When something goes wrong (a vulnerability, a leak, a compromised SDK), the team that has an
**incident plan** limits the damage in hours. The team without one takes weeks.

This file covers **abuse-resistant auth**, **mobile malware**, **fraud detection** for a medical
marketplace, and **security incident response** for mobile apps (where old versions stay installed
for months).

---

## 1. Account takeover (ATO)

### Attack types
| Attack | How it works |
|---|---|
| **Credential stuffing** | bots try email/password pairs leaked from other sites |
| **Password spraying** | a few common passwords against many accounts |
| **Phishing** | a fake login page or app steals credentials and OTPs (real-time phishing proxies even pass OTPs) |
| **SIM swap** | the attacker convinces the mobile operator to move the victim's number to a new SIM, then receives their SMS codes |
| **OTP interception** | malware reads SMS / notifications; social engineering ("read me the code we sent you") |
| **Session theft** | tokens stolen from a compromised device, logs or backups |
| **Recovery abuse** | "forgot password" flows with weak checks |

### Defenses (layered)
1. **Phishing-resistant auth:** **passkeys** (Phase 17 file 10) stop phishing and credential
   stuffing at the root. Offer them to doctors first.
2. **Rate limiting** per account, per IP, per device and per phone number, with exponential backoff
   (Phase 11 file 06). Return generic errors ("wrong credentials") to prevent account enumeration.
3. **Breached password checks** at signup and password change (Have I Been Pwned's k-anonymity
   range API: you send only the first 5 characters of the SHA-1 hash).
4. **Risk-based step-up:** a new device, a new country or an impossible travel speed means extra
   verification (passkey, email link, biometric with a device-bound key).
5. **Device binding:** register device keys (Keystore, Phase 8 file 05). High-risk actions require a
   signature from a known device.
6. **Session hygiene:**
   - short access tokens,
   - **refresh token rotation with reuse detection** (reuse → revoke the whole session family),
   - a "devices and sessions" screen with remote logout,
   - revoke all sessions on password change.
7. **Notifications to the user:** "New sign-in on Pixel 8 in Cairo. Not you?" with a one-tap
   "secure my account" link.
8. **Recovery:** treat account recovery as the **most** dangerous flow. Use several factors,
   add waiting periods for sensitive changes (for example 24 hours before a new phone number becomes
   active for login), and notify the old channels.

---

## 2. SMS OTP: abuse and fraud

SMS OTP is everywhere (MedicaProf uses phone login), but it has problems:

### SMS pumping / toll fraud (IRSF)
Attackers use your "send OTP" endpoint to send SMS to **premium-rate numbers** they control, and
they get a share of the fees. You pay the bill: often thousands of dollars in hours.
- **Rate limits** per phone number, per prefix, per IP, per device and globally (with alerts).
- **Country allow-list:** only allow SMS to countries where you have users (for example Egypt,
  France, and the Gulf). Block or challenge the rest.
- **Bot protection** before sending:
  - Firebase **App Check** / **Play Integrity** (Phase 16 file 01),
  - reCAPTCHA (or a similar challenge) on suspicious traffic.
- **Monitor conversion:** OTPs sent vs OTPs verified per country. A sudden drop in the verified
  ratio from one prefix = pumping.
- Firebase Phone Auth has **SMS region policies** (allow/deny regions). Use them.

### OTP design
- 6 digits, **short expiry** (3–5 minutes), **max attempts** (for example 5, then lock and require a
  new code), single use.
- Bind the OTP to the phone number **and** the session/device that requested it.
- **On Android, use the SMS Retriever API** (automatic, no SMS permission; it needs an app hash in
  the message) or the **SMS User Consent API** (the user taps "allow" once). **Never** ask for
  `READ_SMS`: Play restricts it, and it's a privacy risk.
- Message format: include the app name and a warning: "Your MedicaProf code is 123456. Never share
  it. MedicaProf will never call you to ask for it."

### SIM swap
- Don't use SMS as the **only** factor for high-risk actions (changing the phone number, payouts to
  doctors, exporting patient data). Add passkeys or device-bound keys.
- Some operators offer **SIM swap check APIs** (GSMA Open Gateway / CAMARA "SIM Swap" API), which
  tell you if the SIM changed recently. Use them for risk scoring where available.
- **Recycled phone numbers:** a number can be given to a new person. Re-verify accounts that
  haven't logged in for a long time, and don't treat a phone number as permanent identity.

---

## 3. Mobile malware and scams

### How Android banking-style malware works
- Installed by sideloading ("update your app", fake delivery apps, links in SMS or WhatsApp).
- Asks for **Accessibility Service** permission. With it, it can **read the screen**, **click
  buttons**, and **type** as the user.
- Uses **overlays** (fake login screens on top of the real app), reads **SMS and notifications**
  (OTPs), records the screen, and sometimes gives the attacker **remote control**.

### Screen-sharing scams (social engineering)
A "bank employee" or "clinic support" calls the victim and asks them to install a remote-support app
or share their screen. Then they watch the OTP or tell the victim what to tap.

### Defenses in your app
- **Accessibility data sensitivity** (Android 14+): `setAccessibilityDataSensitive(true)` on
  OTP, payment and PHI views. Only real accessibility tools (declared `isAccessibilityTool`) can read
  them (file 06).
- **`FLAG_SECURE`** on OTP, payment and result screens. Android 15+ screen recording detection
  (`addScreenRecordingCallback`): hide sensitive content or warn while recording or sharing is
  active.
- **Overlay protection:** `setHideOverlayWindows(true)` + obscured-touch filtering on critical
  screens (file 06).
- **Play Integrity verdicts** (Phase 16 file 01) as risk signals:
  - app and device integrity,
  - **app access risk** (whether other apps that can capture the screen or control the device are
    running),
  - **Play Protect status** (Play Protect off, or known malware found).
  Decide on the **server**: allow, step up, or block high-risk actions.
- **In-app warnings:** "Never share your screen or codes with anyone who calls you." Show it in the
  OTP screen and in an active-call situation if you can detect it.
- **Platform help:** Google Play Protect scans apps (including sideloaded ones), and newer Android
  versions **restrict sideloaded apps** from getting Accessibility and other sensitive permissions
  ("restricted settings"). Users who keep Play Protect on are much safer.
- **Respect real accessibility users.** Don't block every accessibility service. Users with
  disabilities depend on TalkBack and switch access. Use the `isAccessibilityTool` distinction and
  risk scoring, not blanket blocks.

---

## 4. Fraud in a medical marketplace

| Fraud type | Example | Controls |
|---|---|---|
| **Fake doctors / clinics** | someone registers as a doctor to collect payments or patient data | KYC: license verification with the medical syndicate or registry, ID checks, manual review, re-verification |
| **Prescription fraud** | forged or altered prescriptions, especially for controlled drugs | signed prescriptions (doctor's device-bound key + server signature), QR verification for pharmacies, audit logs, alerts on unusual volumes |
| **Insider snooping** | a staff member or doctor opens records of people who aren't their patients (a celebrity, a neighbor) | access only through a treatment relationship, **"break-glass" access** with a reason and alerts, audit logs reviewed regularly (Phase 11 file 05) |
| **Promo and referral abuse** | many fake accounts claim "first booking free" | device and payment-method limits, Play Integrity, phone verification, velocity rules |
| **Slot scalping / no-show bots** | bots book all slots and resell them | rate limits per account and device, deposits for popular doctors (Phase 17 file 04), behavior signals |
| **Fake reviews** | doctors rating themselves, competitors attacking each other | only patients with a completed appointment can review, anomaly detection |
| **Refund and chargeback fraud** | claiming the doctor didn't show up | evidence: check-in records, call logs, audit trails |

### A simple risk engine

```
signals                                      decision
- Play Integrity verdicts (device, app,      score = Σ weights → 
  app access risk, Play Protect)              < 30   allow
- account age, verified phone/email           30–70  step-up (passkey / biometric / OTP to known channel)
- device new? emulator? many accounts/device  > 70   block + manual review
- velocity (bookings/hour, OTPs/hour)
- geo / IP reputation / impossible travel
- payment method reuse across accounts
```

- Start with **simple rules** and log every decision. Add scoring or ML later, with the data you
  collected.
- **Never block on a single signal** like "rooted device". It causes false positives, and
  attackers adapt. Combine signals, and prefer step-up over block.
- Give support staff a way to review and override decisions, and to explain them to users.

---

## 5. Security incident response for mobile

### What's special about mobile
- **You can't patch installed apps.** Old versions stay in use for months. The **server** is your
  main control point.
- **Store review and staged rollouts** slow down fixes. A hotfix can take hours to days to reach
  users.
- **Secrets in shipped APKs are public forever.** Rotation is the only fix.

### Prepare before anything happens
- **Kill switches:** remote flags that turn off features on the server **and** in the app (Phase 16
  file 04).
- **Forced update:** a minimum supported version enforced by the API (Phase 17 file 06).
- **Session revocation:** revoke all sessions or tokens for a user, a device, an app version, or
  everyone.
- **Key rotation runbooks:** for API keys, signing secrets, HMAC keys (file 05) and third-party
  credentials.
- **Logging and audit trails** good enough to answer "who accessed what, when", without PHI in the
  logs themselves.
- **Contacts:** a security lead, a legal/DPO contact, the cloud provider, Google Play support, and
  SDK vendors.
- **Practice:** a tabletop exercise twice a year ("the analytics SDK is leaking patient phone
  numbers, what do we do?").

### During an incident (the steps)
1. **Detect and triage.** What is affected, which versions, which users, how severe? Open an
   incident channel, and assign an incident commander and a scribe.
2. **Contain** (minutes to hours):
   - flip the kill switch, block vulnerable endpoints or app versions on the server,
   - revoke sessions and rotate exposed keys,
   - **halt the staged rollout** in Play Console if a new release causes it.
3. **Eradicate:** fix the root cause, ship a hotfix (expedited review if needed), and raise the
   minimum version.
4. **Recover:** monitor for abuse, restore features gradually, check data integrity.
5. **Notify** (with legal):
   - **regulators** (GDPR: within **72 hours** of becoming aware of a personal data breach, where
     required; check HIPAA rules for US patients and your local law, such as Egypt's Personal Data
     Protection Law),
   - **affected users** in clear language: what happened, what data, what we did, what they should do,
   - partners (clinics), app stores if relevant.
6. **Postmortem** (blameless, Phase 12): timeline, root cause, what went well, what didn't, and
   action items with owners. Add tests and detection, so the same class of issue can't come back.

### Vulnerability management
- **Intake:** `security.txt` / a vulnerability disclosure page (file 07), a security email monitored
  daily, and a **safe harbor** statement for good-faith researchers.
- **Triage SLAs:** acknowledge in 2 business days, fix critical issues in days, keep the reporter
  informed.
- **Bug bounty** (HackerOne, Intigriti, Bugcrowd) once the basics are solid. It brings many reports,
  so be ready to handle them.
- **Track** every vulnerability to closure, with a regression test.

---

## Pitfalls

- SMS OTP without rate limits or country restrictions (a big SMS bill overnight).
- `READ_SMS` permission instead of SMS Retriever / User Consent.
- SMS as the only factor for phone number changes or payouts.
- Account enumeration through different error messages.
- No session list, no remote logout, no refresh token reuse detection.
- Blocking all accessibility services (hurts disabled users) or all rooted devices (false
  positives) instead of risk-based decisions.
- No KYC for doctors; no audit or break-glass for record access.
- No kill switch, forced update or key rotation runbook before an incident.
- Ignoring old app versions during an incident.
- Missing legal notification deadlines.

---

## Interview questions

1. What is credential stuffing, and how do you defend against it?
2. What is SMS pumping fraud, and how do you prevent it?
3. Why is SMS a weak second factor? What's better?
4. How do you implement OTP auto-fill on Android without `READ_SMS`?
5. How does Android banking malware use accessibility services, and what can an app do?
6. Design a risk engine for bookings and logins in a medical marketplace.
7. How do you prevent staff or doctors from snooping on patient records?
8. Walk me through your response to "our app's analytics SDK leaked patient phone numbers".
9. What's special about incident response for mobile apps compared with web apps?

---

## Exercises

1. **OTP hardening.** Review MedicaProf's phone login: add per-number, per-IP, per-device and global
   rate limits, a country allow-list, attempt limits, expiry, and SMS Retriever on Android. Add an
   alert on the OTP verified/sent ratio.
2. **Sessions.** Add a "devices and sessions" screen with remote logout, "revoke all on password or
   phone change", and refresh token reuse detection (if it's not already done in Phase 11).
3. **Malware defenses.** On OTP and payment screens: accessibility data sensitivity, `FLAG_SECURE`,
   overlay hiding, and a screen-recording warning (Android 15+). Request the Play Integrity app
   access risk verdict and use it in a server decision.
4. **Risk rules.** Implement 5 simple risk rules for bookings (velocity, new device, emulator,
   promo reuse, Play Integrity) with logging and a step-up action.
5. **Audit and break-glass.** Make record access require a treatment relationship, add break-glass
   access with a reason, and a weekly report of break-glass usage.
6. **Tabletop exercise.** Write an incident runbook (contacts, kill switches, forced update, session
   revocation, key rotation, notification templates in EN/AR/FR), then run a one-hour tabletop
   exercise with your team.

---

## Resources (with what you'll learn there)

### Official documentation and standards
- **OWASP Authentication Cheat Sheet** and **Credential Stuffing Prevention Cheat Sheet**: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html and https://cheatsheetseries.owasp.org/cheatsheets/Credential_Stuffing_Prevention_Cheat_Sheet.html
  - Rate limiting, MFA, generic errors, device fingerprinting and breached password checks.
- **OWASP Forgot Password Cheat Sheet**: https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html
  - Designing safe account recovery.
- **NIST SP 800-63B: Digital Identity Guidelines (Authentication)**: https://pages.nist.gov/800-63-4/sp800-63b.html
  - Authenticator assurance levels, why SMS is a "restricted" authenticator, and rate limiting
    requirements.
- **Android SMS Retriever API / SMS User Consent API**: https://developers.google.com/identity/sms-retriever/overview
  - Automatic OTP verification without SMS permissions.
- **Play Console: SMS and Call Log permissions policy**: https://support.google.com/googleplay/android-developer/answer/10208820
  - Why `READ_SMS` is restricted, and the allowed uses.
- **Firebase Auth: SMS region policy and abuse prevention**: https://firebase.google.com/docs/auth/android/phone-auth
  - Restricting SMS regions and combining with App Check.
- **Play Integrity API: verdicts (including app access risk and Play Protect)**: https://developer.android.com/google/play/integrity/verdicts
  - Every verdict field and how to use it in server decisions.
- **View.setAccessibilityDataSensitive (Android 14)**: https://developer.android.com/reference/android/view/View#setAccessibilityDataSensitive(int)
  - Protecting sensitive views from non-accessibility-tool services.
- **Screen recording detection (Android 15)**: https://developer.android.com/about/versions/15/features#screen-recording-detection
  - Detecting when your app is being recorded.
- **Have I Been Pwned: Pwned Passwords range API**: https://haveibeenpwned.com/API/v3#PwnedPasswords
  - Checking passwords against breaches with k-anonymity.
- **GDPR Article 33 (breach notification)**: https://gdpr-info.eu/art-33-gdpr/ and **HHS HIPAA Breach Notification Rule**: https://www.hhs.gov/hipaa/for-professionals/breach-notification/
  - Legal notification deadlines and content.
- **NIST SP 800-61: Computer Security Incident Handling Guide**: https://csrc.nist.gov/pubs/sp/800/61/r3/final
  - The standard incident response lifecycle.

### Articles and research (search by exact title)
- **"SMS pumping fraud: what it is and how to prevent it"** (Twilio blog) and **"Artificially inflated traffic"** (Twilio / Vonage docs)
  - How toll fraud works and practical controls.
- **"Android banking trojans"** threat reports (ThreatFabric, Cleafy, Kaspersky; search for recent "Android banking malware report")
  - Current malware families, their use of accessibility and overlays, and trends.
- **"Phishing-resistant MFA"** (CISA fact sheet "Implementing Phishing-Resistant MFA")
  - Why FIDO2/passkeys beat SMS and app OTPs.
- **"Introducing the Play Integrity API app access risk verdict"** / Android Developers blog posts on Play Integrity updates
  - How newer verdicts help detect screen-capturing and remote-control apps.
- **"Site Reliability Engineering" — chapter "Managing Incidents"** (Google SRE book, free online at sre.google)
  - Incident roles (commander, scribe, communications) and running a calm response.
- **"The CAMARA SIM Swap API"** (GSMA Open Gateway / CAMARA project, camaraproject.org)
  - Using operator signals to detect recent SIM swaps.

---

## Checklist

- [ ] My login resists credential stuffing and enumeration, and offers passkeys
- [ ] My SMS OTP flow has rate limits, country rules, monitoring, and uses SMS Retriever
- [ ] High-risk actions don't depend on SMS alone; sessions can be listed and revoked
- [ ] Sensitive screens resist malware and screen-sharing scams; Play Integrity feeds server decisions
- [ ] I have fraud controls for doctors, prescriptions, record access and promos
- [ ] I have an incident runbook with kill switches, forced update, revocation, rotation and notification steps

## My notes

_Write your 5-line summary here after finishing the file._
