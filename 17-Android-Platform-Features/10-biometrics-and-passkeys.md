# Biometrics and Passkeys

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 8 files 02 (Keystore) and 03 (auth, tokens), Phase 11 file 05 (server auth), Phase 16 file 01 (Credential Manager with Google sign-in)

## Why it matters

Doctors open MedicaProf many times a day, often between patients. Typing a password every time
is slow, so people choose weak passwords or stay logged in forever. Two technologies fix this:

- **Biometrics (BiometricPrompt):** unlock the app or approve a sensitive action (sign a
  prescription, view a patient file) with a fingerprint or face, **bound to a cryptographic key**
  in the Keystore.
- **Passkeys:** **phishing-resistant** sign-in that replaces passwords. A key pair is stored in
  the user's password manager. The server keeps only the public key. Nothing can leak from your
  database or be typed into a fake website.

A senior knows the difference between "a biometric check that returns true" (weak, can be
bypassed on a rooted device) and **crypto-bound** authentication. They also know the server side
of passkeys (WebAuthn) and the recovery flows.

---

## Part A: Biometrics

### 1. Authenticator classes

| Constant | Meaning |
|---|---|
| `BIOMETRIC_STRONG` (Class 3) | strong biometric. **Can unlock Keystore keys** (`CryptoObject`) |
| `BIOMETRIC_WEAK` (Class 2) | weaker biometric (some face unlock). Can't be used with crypto |
| `DEVICE_CREDENTIAL` | PIN, pattern or password of the screen lock |

- Check first: `BiometricManager.from(context).canAuthenticate(BIOMETRIC_STRONG)` →
  `BIOMETRIC_SUCCESS`, `BIOMETRIC_ERROR_NONE_ENROLLED` (offer to enroll with
  `Settings.ACTION_BIOMETRIC_ENROLL`), `BIOMETRIC_ERROR_NO_HARDWARE`, …
- `BIOMETRIC_STRONG or DEVICE_CREDENTIAL` together with a `CryptoObject` works only on API 30+.
  On older versions, choose one.
- When `DEVICE_CREDENTIAL` is allowed, you **can't** set a negative button (the system adds "Use
  PIN").

### 2. Weak pattern vs crypto-bound pattern

**Weak (don't use for security):**
```kotlin
// onAuthenticationSucceeded → isUnlocked = true
// A hooking tool (Frida) can call this callback on a rooted device. No secret was protected.
```

**Strong (use this): the key that protects a secret only works after biometric auth.**

```kotlin
private const val KEY_ALIAS = "medica_session_key"

fun getOrCreateAuthBoundKey(): SecretKey {
    val ks = KeyStore.getInstance("AndroidKeyStore").apply { load(null) }
    (ks.getKey(KEY_ALIAS, null) as? SecretKey)?.let { return it }

    val spec = KeyGenParameterSpec.Builder(KEY_ALIAS, KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT)
        .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
        .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
        .setKeySize(256)
        .setUserAuthenticationRequired(true)
        .setUserAuthenticationParameters(0, KeyProperties.AUTH_BIOMETRIC_STRONG) // 0 = auth needed for every use
        .setInvalidatedByBiometricEnrollment(true)     // a new fingerprint → key invalid → re-login
        .apply { if (Build.VERSION.SDK_INT >= 28) setIsStrongBoxBacked(hasStrongBox) }
        .build()
    return KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore")
        .apply { init(spec) }.generateKey()
}
```

**Flow:** after a password or passkey login, encrypt the **refresh token** with this key (the
first encryption also needs biometric auth). On the next app open:
1. create a `Cipher` in decrypt mode with the stored IV,
2. show `BiometricPrompt` with `CryptoObject(cipher)`,
3. on success, decrypt the refresh token with `result.cryptoObject.cipher`,
4. get a fresh access token from the server.

Without a real fingerprint, the token can't be decrypted, even on a rooted device.

```kotlin
fun unlockWithBiometrics(activity: FragmentActivity, cipher: Cipher, onToken: (String) -> Unit, onFallback: () -> Unit) {
    val prompt = BiometricPrompt(activity, ContextCompat.getMainExecutor(activity),
        object : BiometricPrompt.AuthenticationCallback() {
            override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
                val c = result.cryptoObject?.cipher ?: return onFallback()
                onToken(String(c.doFinal(storedEncryptedToken), Charsets.UTF_8))
            }
            override fun onAuthenticationError(code: Int, msg: CharSequence) {
                // ERROR_NEGATIVE_BUTTON / ERROR_USER_CANCELED → password login; ERROR_LOCKOUT → wait / PIN
                onFallback()
            }
            // onAuthenticationFailed = a single wrong finger; the prompt stays open, do nothing
        })
    val info = BiometricPrompt.PromptInfo.Builder()
        .setTitle(activity.getString(R.string.unlock_medicaprof))
        .setSubtitle(activity.getString(R.string.unlock_subtitle))
        .setAllowedAuthenticators(BiometricManager.Authenticators.BIOMETRIC_STRONG)
        .setNegativeButtonText(activity.getString(R.string.use_password))
        .setConfirmationRequired(false)     // face unlock: no extra "confirm" tap for unlock
        .build()
    prompt.authenticate(info, BiometricPrompt.CryptoObject(cipher))
}
```

- **`KeyPermanentlyInvalidatedException`** when you initialize the cipher: a fingerprint was
  added or removed, or the screen lock was removed. Delete the key and the encrypted token, and
  ask the user to log in again.
- **Activity type:** the classic `BiometricPrompt` constructor needs a `FragmentActivity`. A
  Compose app with a plain `ComponentActivity` must extend `FragmentActivity` (or
  `AppCompatActivity`). Newer `androidx.biometric` versions add result-API style helpers. Check
  the release notes.
- **Step-up authentication** for high-risk actions (sign or cancel a prescription, export patient
  data): ask for a biometric again with `setConfirmationRequired(true)`, ideally signing a server
  challenge with an auth-bound **private key** (an EC key in the Keystore). The server verifies the
  signature with the registered public key. Phase 8 file 05 covers device-bound keys.

### 3. UX rules
- Offer biometric unlock **after** a successful login ("Use fingerprint next time?"). Never force it.
- Always have a fallback (password, passkey, PIN).
- **Auto-lock:** lock after N minutes in the background (configurable by the clinic policy), and
  hide content in the recent-apps screen (`FLAG_SECURE` or the Android 13+ `setRecentsScreenshotEnabled(false)`).
- Biometrics confirm **the device owner**, not a specific doctor. On a shared clinic tablet, use
  per-user login (passkeys or passwords), not only device biometrics.

---

## Part B: Passkeys

### 4. How passkeys work

```
Registration                                       Sign-in
App → Server: "start registration"                 App → Server: "start sign-in"
Server → App: options JSON (challenge, rp.id,      Server → App: options JSON (challenge, rpId,
              user.id, pubKeyCredParams, …)                      allowCredentials?, userVerification)
App → Credential Manager → password manager        App → Credential Manager → user picks passkey,
      creates key pair (after biometric/PIN)             unlocks with biometric/PIN, signs challenge
App → Server: registrationResponseJson             App → Server: authenticationResponseJson
Server verifies attestation/origin/challenge,      Server verifies signature with stored public key,
stores credential id + PUBLIC key                  origin, challenge, sign counter → issues tokens
```

- Passkeys are **WebAuthn / FIDO2** credentials. The **private key never leaves** the password
  manager (Google Password Manager, Samsung Pass, 1Password, …). They are synced across the
  user's devices.
- **Phishing-resistant:** the credential is bound to your domain (the **RP ID**, for example
  `medicaprof.com`). A fake site can't use it.
- **Nothing to leak:** your database holds only public keys.

### 5. Linking the app to your domain (Digital Asset Links)

Host `https://medicaprof.com/.well-known/assetlinks.json`:

```json
[{
  "relation": ["delegate_permission/common.handle_all_urls", "delegate_permission/common.get_login_creds"],
  "target": {
    "namespace": "android_app",
    "package_name": "com.medicaprof.pro",
    "sha256_cert_fingerprints": ["AB:CD:…"]
  }
}]
```

- Use the SHA-256 of the **Play App Signing** key (from Play Console) **and** your upload/debug
  keys for testing.
- The server must accept the Android **origin** `android:apk-key-hash:<base64url SHA-256 of the
  signing cert>` in addition to `https://medicaprof.com`.

### 6. Client code with Credential Manager

```kotlin
class PasskeyAuth(private val credentialManager: CredentialManager, private val api: AuthApi) {

    suspend fun register(activity: Activity) {
        val optionsJson = api.startPasskeyRegistration()          // from your server
        try {
            val response = credentialManager.createCredential(
                context = activity,
                request = CreatePublicKeyCredentialRequest(requestJson = optionsJson),
            ) as CreatePublicKeyCredentialResponse
            api.finishPasskeyRegistration(response.registrationResponseJson)
        } catch (e: CreateCredentialCancellationException) { /* user cancelled */ }
          catch (e: CreateCredentialException) { /* log type, show error */ }
    }

    suspend fun signIn(activity: Activity): Session? {
        val optionsJson = api.startPasskeySignIn()
        val request = GetCredentialRequest(listOf(
            GetPublicKeyCredentialOption(requestJson = optionsJson),
            GetPasswordOption(),                  // also offer saved passwords during migration
        ))
        return try {
            when (val credential = credentialManager.getCredential(activity, request).credential) {
                is PublicKeyCredential -> api.finishPasskeySignIn(credential.authenticationResponseJson)
                is PasswordCredential -> api.passwordLogin(credential.id, credential.password)
                else -> null
            }
        } catch (e: NoCredentialException) { null /* show other sign-in options */ }
          catch (e: GetCredentialCancellationException) { null }
    }
}
```

- One **unified sign-in sheet**: passkeys, saved passwords and "Sign in with Google" (Phase 16
  file 01) can all be requested in one `GetCredentialRequest`.
- **Prefetch** with `prepareGetCredential()` to make the sheet appear faster.
- **Restore Credentials:** newer Credential Manager versions can create a **restore key** so users
  are signed in automatically on a new device after a backup restore. Check its availability.
- **Signal API:** tell the password manager when a passkey was deleted on the server, or when the
  user's name changed, so stale passkeys don't confuse users.

### 7. Server side (WebAuthn)

Use a well-tested library. **Never write WebAuthn verification yourself.**
- JVM: **java-webauthn-server** (Yubico) or **WebAuthn4J**.
- Store: credential id, public key (COSE), sign count, transports, created / last used, a friendly
  name ("Pixel 8, Google Password Manager"), and the user id.
- **Challenges:** random, single-use, short expiry (for example 5 minutes), stored on the server.
- **Verify:** challenge, origin (web + Android hash), RP ID hash, user verification flag (UV = the
  user unlocked with biometric/PIN), signature, sign counter.
- **Registration options:** `residentKey = "required"` (discoverable, so no username is needed),
  `userVerification = "required"` for a medical app.
- **Account management screen:** list passkeys, rename, delete.
- **Recovery:** if a doctor loses all devices, you need a strong recovery path (verified email +
  ID check by support, or a recovery code). Recovery is usually the weakest point. Design it on
  purpose.

### 8. Rollout strategy
1. Keep passwords. After a password login, **offer** "Create a passkey for faster sign-in".
2. Make passkeys the first option on the sign-in screen.
3. Measure adoption and sign-in success rate.
4. Later, let users remove their password (passkey-only accounts), with good recovery.

For doctors who sign prescriptions: passkey sign-in + biometric step-up for signing is a strong
and fast combination. It also helps with audit and compliance ("who approved this?").

---

## Pitfalls

- Treating `onAuthenticationSucceeded` as proof without a `CryptoObject` (bypassable).
- Not handling `KeyPermanentlyInvalidatedException`.
- Using `BIOMETRIC_WEAK` with crypto (it isn't allowed), or setting a negative button together
  with `DEVICE_CREDENTIAL`.
- Forcing biometric enrollment, or having no fallback.
- Passkeys: a wrong or missing `assetlinks.json` (only the debug key's fingerprint, not Play App
  Signing's).
- Not accepting the Android origin on the server.
- Reusable or non-expiring challenges.
- Writing WebAuthn verification by hand.
- No recovery path, which locks out doctors who lose their phone.
- Device biometrics as the only auth on shared clinic tablets.

---

## Interview questions

1. Why is a plain biometric callback not secure, and how does `CryptoObject` fix it?
2. Explain the Class 3 / Class 2 / device credential differences.
3. What happens to an auth-bound key when a new fingerprint is enrolled?
4. How would you implement "unlock with fingerprint" for a token-based app?
5. How do passkeys prevent phishing?
6. What is Digital Asset Links' role for passkeys?
7. What does the server verify during a passkey sign-in?
8. How do you roll out passkeys to users who have passwords?
9. How would you design account recovery for a passkey-only doctor?

---

## Exercises

1. **Biometric unlock.** Add "unlock with fingerprint" to MedicaProf / Pro: an auth-bound AES key,
   the refresh token encrypted with it, decryption through `BiometricPrompt` + `CryptoObject`,
   and invalidation handling. Test adding a new fingerprint.
2. **Step-up.** Require a biometric confirmation (`setConfirmationRequired(true)`) before
   cancelling a booking. Sign a server challenge with an auth-bound EC key and verify it in Ktor.
3. **Asset links.** Publish `assetlinks.json` on a test domain with debug and release
   fingerprints. Verify it with Google's Statement List Generator and Tester.
4. **Passkeys end to end.** Add passkey registration and sign-in with Credential Manager and
   java-webauthn-server (or WebAuthn4J) in your Ktor server. Include a "manage passkeys" screen.
5. **Unified sign-in.** Combine passkeys, passwords and Google sign-in in one
   `GetCredentialRequest`. Measure the time to sign in vs the old password flow.

---

## Resources (with what you'll learn there)

### Official documentation
- **Show a biometric authentication dialog**: https://developer.android.com/identity/sign-in/biometric-auth
  - `BiometricPrompt`, authenticator types, checking availability, and using `CryptoObject` with
    Keystore keys.
- **Android Keystore system**: https://developer.android.com/privacy-and-security/keystore
  - User authentication requirements on keys, StrongBox, and key invalidation.
- **Measuring biometric security (Android CDD classes)**: https://source.android.com/docs/security/features/biometric/measure
  - How Class 3 / 2 / 1 are defined (spoof and imposter acceptance rates).
- **Credential Manager overview**: https://developer.android.com/identity/credential-manager
  - One API for passkeys, passwords and federated sign-in, and the unified bottom sheet.
- **Sign in your user with Credential Manager (passkeys)**: https://developer.android.com/identity/sign-in/credential-manager
  - Creating and using passkeys, handling exceptions, and prefetching.
- **Add support for Digital Asset Links**: https://developer.android.com/identity/sign-in/credential-manager#add-support-dal
  - Setting up `assetlinks.json` for credential sharing between your site and app.
- **Restore Credentials** and **Signal API**: https://developer.android.com/identity/sign-in/restore-credentials
  - Signing users in on new devices, and keeping passkey metadata up to date.
- **Passkeys developer guide (Google)**: https://developers.google.com/identity/passkeys
  - Server requirements, UX guidelines, and rollout strategies.
- **WebAuthn Level 3 specification (W3C)**: https://www.w3.org/TR/webauthn-3/
  - The authoritative definition of registration and authentication ceremonies and what to verify.
- **FIDO Alliance: Passkeys**: https://fidoalliance.org/passkeys/
  - The ecosystem, design guidelines, and UX research.
- **Yubico java-webauthn-server**: https://github.com/Yubico/java-webauthn-server and **WebAuthn4J**: https://github.com/webauthn4j/webauthn4j
  - Production JVM libraries to verify WebAuthn on your Ktor or Spring server.

### Articles and talks (search by exact title)
- **"Using BiometricPrompt with CryptoObject: how and why"** (Isai Damier, Android Developers Medium)
  - Why crypto-bound biometrics matter, with a full walkthrough.
- **"Biometric authentication on Android — Part 1 & 2"** (Android Developers Medium)
  - Design guidelines and the API's behavior across Android versions.
- **"Passkeys: a shattered dream"** and **"Passkey implementation: misconceptions, pitfalls"** (community articles; search by title)
  - Practical problems: recovery, sync across ecosystems, and confusing UX. Good balance to the
    marketing.
- **"passkeys.dev"**: https://passkeys.dev/
  - A community reference with device support tables, libraries and implementation guides.
- **"Credential Manager sample"** (github.com/android/identity-samples)
  - Official sample for passkeys, passwords and Google sign-in.

---

## Checklist

- [ ] My biometric unlock uses an auth-bound Keystore key and handles invalidation
- [ ] I have a fallback and step-up auth for sensitive actions
- [ ] I can set up Digital Asset Links correctly
- [ ] I can implement passkey registration and sign-in end to end with a WebAuthn library
- [ ] I have a rollout plan and a recovery design

## My notes

_Write your 5-line summary here after finishing the file._
