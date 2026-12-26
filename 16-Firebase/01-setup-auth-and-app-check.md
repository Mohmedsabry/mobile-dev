# Firebase Setup, Authentication and App Check

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 8 files 03 and 05, Phase 11 file 05

## Why it matters

Firebase gives a small team a production backend for many mobile needs:
- auth,
- databases,
- files,
- push,
- config,
- crash reporting.

But its defaults are designed for a fast start, not for medical data. A senior engineer sets it up
with:
- **separate environments**,
- **the right sign-in methods**,
- **App Check** so only your genuine app can reach your resources,
- an understanding of exactly what Firebase Auth does and doesn't protect.

---

## 1. Project setup done properly

### One Firebase project per environment
| Project | Used by | Data |
|---|---|---|
| `medicalab-dev` | debug builds, the Emulator Suite as the default (file 06) | fake |
| `medicalab-staging` | QA / internal testers (App Distribution) | synthetic or anonymized |
| `medicalab-prod` | Play Store builds | real (protected) |

**Never** point debug builds at production. Each project has its own `google-services.json`,
placed per build type or flavor:

```
app/src/debug/google-services.json      ← medicalab-dev
app/src/staging/google-services.json    ← medicalab-staging
app/src/release/google-services.json    ← medicalab-prod
```

### Gradle (BoM, no KTX modules)

```kotlin
// settings / root: plugins
plugins {
    id("com.google.gms.google-services") version "4.4.3" apply false
    id("com.google.firebase.crashlytics") version "3.0.4" apply false
    id("com.google.firebase.firebase-perf") version "2.0.0" apply false
}

// app/build.gradle.kts
plugins {
    id("com.google.gms.google-services")
    id("com.google.firebase.crashlytics")
}
dependencies {
    implementation(platform("com.google.firebase:firebase-bom:34.x.x"))   // the BoM keeps all Firebase versions compatible
    implementation("com.google.firebase:firebase-auth")
    implementation("com.google.firebase:firebase-firestore")
    implementation("com.google.firebase:firebase-database")
    implementation("com.google.firebase:firebase-config")
    implementation("com.google.firebase:firebase-messaging")
    implementation("com.google.firebase:firebase-crashlytics")
    implementation("com.google.firebase:firebase-analytics")
    implementation("com.google.firebase:firebase-appcheck-playintegrity")
    debugImplementation("com.google.firebase:firebase-appcheck-debug")
}
```

- **KTX modules are gone.** Since BoM 32.5.0 (October 2023) the Kotlin extensions (`Firebase.auth`,
  `snapshots()`, `dataObjects()`) live in the main modules, and **BoM 34.0.0 (July 2025) removed
  the `-ktx` artifacts**. If old code uses `firebase-auth-ktx`, migrate it (imports change from
  `com.google.firebase.ktx.Firebase` to `com.google.firebase.Firebase`).
- Versions above are examples. Use the latest BoM from the release notes.
- The `google-services` plugin turns `google-services.json` into resources (API key, project ID,
  app ID). **These values are not secrets.** Anyone can extract them from the APK. Your protection
  comes from **security rules, App Check and API key restrictions**, never from hiding the config.

### Restrict the API key
In Google Cloud Console → APIs & Services → Credentials, restrict the Android API key to:
- your **package name + SHA-256 signing certificate** (both the Play App Signing key and your
  upload/debug keys),
- only the Firebase APIs you use.

This doesn't stop a determined attacker (they can fake headers), but it stops casual reuse of the
key in other apps.

### Plans
- **Spark** (free, no billing): generous for development, but some products need billing
  (Cloud Functions, and new Cloud Storage buckets since the 2024–2025 changes).
- **Blaze** (pay as you go): needed for production. **Set budget alerts on day one** (Phase 12,
  file 03): Firestore reads and Functions invocations can grow quickly with a bug (an infinite
  listener loop).

---

## 2. Firebase Authentication

### What it gives you
- User accounts with a stable **UID**,
- sign-in providers: email/password, **phone (SMS OTP)**, Google, Apple, Facebook, GitHub,
  Microsoft, anonymous, custom tokens, SAML/OIDC (with Identity Platform),
- **ID tokens**: short-lived JWTs (1 hour) refreshed automatically by the SDK,
- integration with security rules (`request.auth.uid`) and the Admin SDK on your servers.

### Observing the user

```kotlin
class FirebaseAuthRepository(private val auth: FirebaseAuth) : AuthRepository {
    override val currentUser: Flow<User?> = callbackFlow {
        val listener = FirebaseAuth.AuthStateListener { trySend(it.currentUser?.toDomain()) }
        auth.addAuthStateListener(listener)
        awaitClose { auth.removeAuthStateListener(listener) }
    }.distinctUntilChanged()

    override suspend fun signOut() = auth.signOut()
}
```

### Google sign-in with Credential Manager (the current way)
The old `GoogleSignInClient` (play-services-auth) is deprecated. Use **Credential Manager**:

```kotlin
suspend fun signInWithGoogle(activity: Activity): FirebaseUser {
    val option = GetSignInWithGoogleOption.Builder(serverClientId = activity.getString(R.string.default_web_client_id)).build()
    val result = CredentialManager.create(activity).getCredential(activity, GetCredentialRequest(listOf(option)))
    val cred = result.credential
    require(cred is CustomCredential && cred.type == GoogleIdTokenCredential.TYPE_GOOGLE_ID_TOKEN_CREDENTIAL)
    val idToken = GoogleIdTokenCredential.createFrom(cred.data).idToken
    return Firebase.auth.signInWithCredential(GoogleAuthProvider.getCredential(idToken, null)).await().user!!
}
```

(`GetGoogleIdOption` shows the bottom-sheet account picker. `GetSignInWithGoogleOption` shows the
"Sign in with Google" button flow.)

### Phone authentication (OTP)

```kotlin
val options = PhoneAuthOptions.newBuilder(Firebase.auth)
    .setPhoneNumber("+201001234567")
    .setTimeout(60L, TimeUnit.SECONDS)
    .setActivity(activity)                                   // needed for reCAPTCHA / Play Integrity fallback
    .setCallbacks(object : PhoneAuthProvider.OnVerificationStateChangedCallbacks() {
        override fun onVerificationCompleted(credential: PhoneAuthCredential) { /* instant verification or auto-retrieval */ }
        override fun onVerificationFailed(e: FirebaseException) { /* invalid number, quota, too many requests */ }
        override fun onCodeSent(verificationId: String, token: PhoneAuthProvider.ForceResendingToken) { /* save both; show code UI */ }
    })
    .build()
PhoneAuthProvider.verifyPhoneNumber(options)
// later: Firebase.auth.signInWithCredential(PhoneAuthProvider.getCredential(verificationId, code))
```

- **Save `verificationId` in `SavedStateHandle`** (process death during the SMS wait is common).
- **SMS costs money and attracts fraud (SMS pumping).** Enable **SMS region policy** (allow only
  the countries you serve), App Check, and reCAPTCHA/Play Integrity verification, and watch quotas.
- Use **test phone numbers** (configured in the console) for development and automated tests.

### Account linking, anonymous users and email links
- **Anonymous auth** lets users start (browse doctors) before signing up. Later,
  `currentUser.linkWithCredential(...)` upgrades the same UID, so their data is kept.
- **Email link (passwordless) sign-in** used to rely on Firebase Dynamic Links. **Dynamic Links
  shut down on August 25, 2025**, so email-link flows must use a Firebase Hosting domain instead
  (check the migration guide).
- Account enumeration protection (on by default for new projects) prevents revealing which emails
  are registered.

### Custom claims (roles) and the server side
Firebase Auth handles **authentication**. **Authorization** is yours:

```ts
// Admin SDK (Cloud Function or your Ktor server via firebase-admin Java SDK)
await getAuth().setCustomUserClaims(uid, { role: "doctor", clinicIds: ["c_12"] });   // ≤ 1000 bytes total
```

- Claims appear in the ID token (`request.auth.token.role` in rules). The client must **refresh
  the token** (`user.getIdToken(true)`) to see new claims.
- Keep claims **small and slow-changing** (role, tenant). Fine-grained relationships ("doctor has
  a care relationship with patient X") belong in the database and in rules lookups, or in your
  backend (Phase 11, file 05).
- **Your own backend can trust Firebase Auth:** the app sends the ID token
  (`Authorization: Bearer <idToken>`), and the server verifies it with the Admin SDK
  (`verifyIdToken`, optionally `checkRevoked = true`) or as a standard JWT against Google's JWKS
  (`iss = https://securetoken.google.com/<projectId>`, `aud = <projectId>`).
- **Blocking functions** (`beforeUserCreated`, `beforeUserSignedIn`) let you reject sign-ups (for
  example doctor accounts not on an approved list) or add claims at sign-in. They need Identity
  Platform.

### Identity Platform
Upgrading Firebase Auth to **Google Cloud Identity Platform** adds:
- MFA (SMS and TOTP),
- blocking functions,
- SAML/OIDC providers,
- multi-tenancy,
- audit logging,
- an SLA.

For a medical product with doctor accounts, **MFA for doctors** is a strong reason to upgrade.

---

## 3. App Check

### What it does
App Check attaches an **attestation token** to requests to Firebase services (and to your own
backend, if you verify it), proving the request comes from **your genuine app on a genuine
device**. It blocks scripts and modified apps that reuse your (public) Firebase config.

| Platform | Provider |
|---|---|
| Android | **Play Integrity** (SafetyNet is shut down) |
| iOS | **App Attest** (iOS 14+), DeviceCheck as fallback |
| Web | reCAPTCHA Enterprise / reCAPTCHA v3 |
| Development / CI / emulators | **debug provider** with registered debug tokens |
| Others | custom providers (your own attestation) |

```kotlin
class MedicaLabApp : Application() {
    override fun onCreate() {
        super.onCreate()
        Firebase.initialize(this)
        Firebase.appCheck.installAppCheckProviderFactory(
            if (BuildConfig.DEBUG) DebugAppCheckProviderFactory.getInstance()       // prints a debug token in Logcat → register it in the console
            else PlayIntegrityAppCheckProviderFactory.getInstance()
        )
        Firebase.appCheck.setTokenAutoRefreshEnabled(true)
    }
}
```

### Rolling out enforcement safely
1. Integrate the SDK and ship. Old app versions don't send tokens.
2. **Monitor metrics** in the console (verified vs unverified requests per product).
3. **Enforce** per product (Firestore, Realtime Database, Storage, Auth, Functions) once almost
   all traffic is verified. Enforcing too early blocks users on old versions.

### Using App Check with your own backend

```kotlin
// App: attach the token
val token = Firebase.appCheck.getAppCheckToken(false).await().token
request.header("X-Firebase-AppCheck", token)
```

```kotlin
// Ktor server (Firebase Admin Java SDK has no App Check verify helper in all versions —
// verify as a JWT against https://firebaseappcheck.googleapis.com/v1/jwks)
// Checks: signature (RS256 via JWKS), iss = https://firebaseappcheck.googleapis.com/<projectNumber>,
//         aud contains "projects/<projectNumber>", exp not passed, sub = your app ID
```

(The Node.js Admin SDK has `getAppCheck().verifyToken(token)`, and callable Cloud Functions can
set `enforceAppCheck: true`.)

### Replay protection for sensitive calls
Normal App Check tokens can be reused until they expire (about 1 hour by default, configurable).
For very sensitive endpoints (OTP sending, booking, payments), request a **limited-use token**
(`getLimitedUseAppCheckToken()`) and have the backend **consume** it once
(`verifyToken(token, { consume: true })` in Node, or `consumeAppCheckToken: true` in callable
functions).

### What App Check doesn't do
- It **doesn't authenticate users**. Still use Firebase Auth + security rules.
- It **isn't absolute**: rooted devices with advanced tools can sometimes pass, and attestation
  has quotas and latency. It's one layer of defense in depth (Phase 8, file 05).
- **Play Integrity has quotas** (a daily standard-request limit by default; request more in the
  Play Console) and requires the app to be distributed via Play for the strongest verdicts.

---

## Pitfalls

1. One Firebase project for dev and prod.
2. Treating `google-services.json` as a secret, or thinking hiding it protects you.
3. Unrestricted API keys. No budget alerts on Blaze.
4. Still using `-ktx` artifacts or the deprecated `GoogleSignInClient`.
5. Phone auth without region policy, App Check or quotas (SMS pumping bills).
6. Using custom claims as a database (size limit, stale until token refresh).
7. Trusting a UID sent in a request body instead of verifying the ID token.
8. Enforcing App Check before most users have updated.
9. Assuming App Check replaces authentication or authorization.

---

## Interview questions

1. How do you separate environments in Firebase?
2. Is `google-services.json` a secret? What actually protects your Firebase resources?
3. How does Google sign-in with Credential Manager connect to Firebase Auth?
4. How do you handle phone-auth abuse and its cost?
5. Custom claims vs storing roles in the database: trade-offs?
6. How does your own backend verify a Firebase user?
7. What is App Check, how does it work on Android, and how do you roll out enforcement?
8. What's a limited-use App Check token for?

---

## Exercises

1. **Three environments.** Create dev/staging/prod projects, wire `google-services.json` per build
   type, and restrict each API key by package name + SHA-256.
2. **Auth flows.** Implement anonymous → Google (Credential Manager) account linking and phone
   OTP sign-in with `SavedStateHandle` surviving process death. Use test phone numbers in an
   instrumented test.
3. **Roles.** Write a Cloud Function (or a Ktor admin endpoint with the Admin SDK) that sets
   `role=doctor` claims after admin approval. Force a token refresh in the app, and show
   doctor-only UI.
4. **Backend verification.** In MedicaLab's Ktor server, accept Firebase ID tokens (verify against
   Google's JWKS) and App Check tokens on `/v1/appointments`. Test with expired and forged tokens.
5. **App Check rollout plan.** Enable App Check with Play Integrity + the debug provider, watch the
   metrics in the console, and write the enforcement criteria (for example "≥ 98% verified for 14
   days").

---

## Resources (with what you'll learn there)

### Official documentation
- **Add Firebase to your Android project**: https://firebase.google.com/docs/android/setup
  - BoM, the `google-services` plugin, initialization, and multiple projects/environments.
- **Firebase Android release notes**: https://firebase.google.com/support/release-notes/android
  - BoM versions, the KTX removal, and breaking changes. Check before every upgrade.
- **Learn about using and managing API keys for Firebase**: https://firebase.google.com/docs/projects/api-keys
  - Why Firebase API keys aren't secret, and how to restrict them.
- **Firebase Authentication (Android)**: https://firebase.google.com/docs/auth/android/start
  - Every provider, account linking, anonymous auth, and managing users.
- **Authenticate with Google using Credential Manager**: https://firebase.google.com/docs/auth/android/google-signin and https://developer.android.com/identity/sign-in/credential-manager-siwg
  - The current Google sign-in flow and its options.
- **Phone authentication (Android)**: https://firebase.google.com/docs/auth/android/phone-auth and **SMS region policy**: https://docs.cloud.google.com/identity-platform/docs/admin/sms-regions
  - OTP flow, test numbers, App Check / reCAPTCHA verification, and blocking abusive regions.
- **Custom claims**: https://firebase.google.com/docs/auth/admin/custom-claims and **Verify ID tokens**: https://firebase.google.com/docs/auth/admin/verify-id-tokens
  - Setting roles, size limits, propagation; verifying tokens on your servers.
- **Dynamic Links deprecation FAQ**: https://firebase.google.com/support/dynamic-links-faq
  - The shutdown timeline, and migrating email-link auth.
- **App Check**: https://firebase.google.com/docs/app-check (Android Play Integrity, debug provider, enforcement, custom backends, replay protection)
  - Providers, monitoring metrics, enforcing per product, verifying tokens in your own backend,
    and limited-use tokens.
- **Identity Platform**: https://cloud.google.com/identity-platform/docs
  - MFA, blocking functions, multi-tenancy, and how it upgrades Firebase Auth.

### Articles and talks (search by exact title)
- **"Firebase Authentication: Migrating to Credential Manager"**, Android Developers Blog / Firebase blog
  - Why the old Google Sign-In APIs were deprecated, and the migration steps.
- **"Protect your Firebase resources with App Check"** (Firebase YouTube / Firebase Summit talks)
  - How attestation works, and the rollout strategy.
- **"Reduce SMS fraud with Firebase Phone Auth"** / **"SMS pumping fraud"**, Firebase blog and Twilio blog
  - How toll fraud works, and the defenses (region policies, rate limits, App Check).
- **Doug Stevenson's Firebase articles** (Medium, former Firebase developer advocate)
  - Deep, practical posts on Auth, rules, and common misconceptions ("Firebase API keys are not
    secret").

---

## Checklist

- [ ] Dev/staging/prod projects with restricted API keys and budget alerts
- [ ] Google (Credential Manager) and phone sign-in work, with account linking
- [ ] Roles via custom claims, verified by my own backend
- [ ] App Check with Play Integrity is integrated and has a rollout plan
- [ ] I can explain what Auth and App Check do and don't protect

## My notes

_Write your 5-line summary here after finishing the file._
