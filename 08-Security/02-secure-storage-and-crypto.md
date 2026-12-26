# Secure Storage and Cryptography

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** file 01, Phase 5 file 04 (storage)

## Why it matters

Tokens, cached medical records, chat attachments, and draft notes all live on the device. Devices
get:
- lost and stolen,
- rooted,
- backed up to the cloud,
- screen-recorded,
- shared with family.

Secure storage is about making on-device data useless to anyone except the legitimate user, and
doing it **correctly**. Broken crypto is worse than none, because it gives false confidence.

---

## 1. The Android security baseline

Android already gives you:
- **App sandbox:** each app runs as its own Linux user. Other apps can't read your internal
  storage (`/data/data/<pkg>`) without root.
- **File-based encryption (FBE)** (mandatory since Android 10): storage is encrypted at rest. Most
  data is in **Credential Encrypted (CE)** storage, unlocked after the user's first unlock.
- **Verified boot**, SELinux, and process isolation.

So why encrypt more?
- **Rooted or compromised devices** bypass the sandbox.
- **Backups** (Auto Backup, adb backup on older versions) copy your data elsewhere.
- **Forensic extraction** of unlocked devices.
- **Defense in depth** for highly sensitive data (PHI, tokens), and **compliance requirements**
  (MASVS-L2, HIPAA-style audits).
- **Binding data to user authentication** (biometrics) so that data is unreadable unless the user
  is present.

---

## 2. Android Keystore

The Keystore lets you generate and use cryptographic keys **without the key material ever
entering your app's process**. The key lives in a secure environment, and you ask it to
encrypt or decrypt.

- **TEE (Trusted Execution Environment):** an isolated secure world on the main processor (for
  example ARM TrustZone). Most devices have hardware-backed keys.
- **StrongBox** (Android 9+, some devices): a **separate secure chip** (like Titan M). It's the
  strongest, and slower.
- **Key attestation:** a certificate chain proving the key was generated in secure hardware, with
  its properties. Servers can verify it, which matters for device binding (file 03).

```kotlin
val keyGenerator = KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_AES, "AndroidKeyStore")
keyGenerator.init(
    KeyGenParameterSpec.Builder("records_key", KeyProperties.PURPOSE_ENCRYPT or KeyProperties.PURPOSE_DECRYPT)
        .setBlockModes(KeyProperties.BLOCK_MODE_GCM)
        .setEncryptionPaddings(KeyProperties.ENCRYPTION_PADDING_NONE)
        .setKeySize(256)
        .setIsStrongBoxBacked(strongBoxAvailable)                 // try StrongBox; fall back if StrongBoxUnavailableException
        .setUserAuthenticationRequired(true)                       // only usable after biometric/credential auth
        .setUserAuthenticationParameters(0, KeyProperties.AUTH_BIOMETRIC_STRONG)   // 0 = auth required per use
        .setInvalidatedByBiometricEnrollment(true)                 // new fingerprint added → key invalidated
        .build()
)
val key = keyGenerator.generateKey()
```

Key properties you can enforce:
- algorithms and block modes,
- user authentication required (per use, or for N seconds after unlock),
- `setUnlockedDeviceRequired(true)` (only usable while the device is unlocked),
- invalidation on new biometric enrollment.

**Keys can be lost.** They're invalidated by biometric changes, factory resets and some OS
upgrades, and they're not backed up. Design for this: if decryption fails with
`KeyPermanentlyInvalidatedException`, delete the encrypted data and re-authenticate or re-download.
Never encrypt the only copy of user data with a Keystore key.

---

## 3. Encrypting data: use Tink, don't roll your own

**Rule #1 of cryptography: don't invent your own scheme.** Even using standard primitives directly
(`Cipher.getInstance(...)`) is easy to get wrong:
- ECB mode,
- reused IVs or nonces,
- no authentication,
- weak key derivation,
- comparing MACs with `==` (timing attacks).

### AES-GCM basics (so you understand what Tink does)
- **AES:** a block cipher with a 128/256-bit key.
- **GCM mode:** authenticated encryption (**AEAD**). It provides **confidentiality + integrity**:
  tampered ciphertext fails to decrypt.
- **Nonce/IV:** 12 bytes, **must never repeat with the same key** (a repeat breaks GCM
  catastrophically). Generate a random one per encryption and store it with the ciphertext.
- **Associated data (AD):** authenticated but not encrypted context (for example the record ID or
  user ID), which prevents swapping ciphertexts between records.

### Google Tink

```kotlin
// build.gradle.kts: implementation("com.google.crypto.tink:tink-android:<latest>")
AeadConfig.register()

val keysetHandle: KeysetHandle = AndroidKeysetManager.Builder()
    .withSharedPref(context, "medica_keyset", "medica_keyset_prefs")   // keyset stored here, ENCRYPTED…
    .withKeyTemplate(KeyTemplates.get("AES256_GCM"))
    .withMasterKeyUri("android-keystore://medica_master_key")          // …by a Keystore master key
    .build()
    .keysetHandle

val aead: Aead = keysetHandle.getPrimitive(RegistryConfiguration.get(), Aead::class.java)

val ciphertext = aead.encrypt(plaintext, /* associatedData = */ userId.toByteArray())
val decrypted = aead.decrypt(ciphertext, userId.toByteArray())   // throws GeneralSecurityException if tampered
```

What Tink gives you:
- safe defaults (nonce handling, AEAD),
- **key rotation** (keysets hold multiple keys, so you can encrypt with the new key and decrypt
  old data with old keys),
- **envelope encryption** via Keystore,
- streaming AEAD for large files (`StreamingAead`).

### Encrypting a DataStore or file

```kotlin
// Encrypted typed DataStore: wrap the serializer
class EncryptedSerializer<T>(private val delegate: Serializer<T>, private val aead: Aead, private val ad: ByteArray) : Serializer<T> {
    override val defaultValue = delegate.defaultValue
    override suspend fun readFrom(input: InputStream): T {
        val bytes = input.readBytes()
        if (bytes.isEmpty()) return defaultValue
        return delegate.readFrom(aead.decrypt(bytes, ad).inputStream())
    }
    override suspend fun writeTo(t: T, output: OutputStream) {
        val plain = ByteArrayOutputStream().also { delegate.writeTo(t, it) }.toByteArray()
        output.write(aead.encrypt(plain, ad))
    }
}
```

### Encrypting the database
- **SQLCipher for Android** (`net.zetetic:sqlcipher-android`) + Room's
  `openHelperFactory(SupportOpenHelperFactory(passphrase))`. The whole DB file is encrypted (AES-256).
  The passphrase is random, stored encrypted with a Keystore/Tink key. It costs some performance
  (about 5–15%) and APK size.
- **Field-level encryption** (encrypt only sensitive columns with Tink): cheaper, but you can't
  query or index encrypted columns.

---

## 4. EncryptedSharedPreferences deprecation and alternatives

`androidx.security:security-crypto` (`EncryptedSharedPreferences`, `EncryptedFile`,
`MasterKey`) was widely used, but **it has been deprecated** (security-crypto 1.1.0-alpha07+ and
the library's guidance). Reasons:
- it was built on SharedPreferences (with all its problems, Phase 5, file 04),
- it had performance and reliability issues (keyset corruption crashes on some devices, slow
  first access),
- and it stalled in alpha/beta for years.

Modern alternatives:
- **DataStore + Tink** (an encrypted serializer as above). That's the common recommendation.
- **Tink directly** for files (`StreamingAead`).
- **SQLCipher** for databases.
- For tokens specifically: **Keystore-wrapped encryption** in DataStore, or the
  **Credential Manager / Block Store** APIs where applicable (file 03).

If your apps still use `EncryptedSharedPreferences`, plan a migration: read the old values once,
write them to the new encrypted store, and delete the old file.

---

## 5. Biometric authentication tied to keys

`BiometricPrompt` only shows UI. The **security comes from binding a Keystore key to
authentication** (`CryptoObject`). Otherwise an attacker with Frida can just call your
`onAuthenticationSucceeded`.

```kotlin
fun unlockRecords(activity: FragmentActivity, encryptedData: EncryptedBlob, onDecrypted: (ByteArray) -> Unit) {
    val cipher = Cipher.getInstance("AES/GCM/NoPadding").apply {
        init(Cipher.DECRYPT_MODE, keyStore.getKey("records_key", null) as SecretKey, GCMParameterSpec(128, encryptedData.iv))
    }

    val prompt = BiometricPrompt(activity, ContextCompat.getMainExecutor(activity),
        object : BiometricPrompt.AuthenticationCallback() {
            override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) {
                val unlockedCipher = result.cryptoObject!!.cipher!!           // only THIS cipher can now decrypt
                onDecrypted(unlockedCipher.doFinal(encryptedData.ciphertext))
            }
            override fun onAuthenticationError(code: Int, msg: CharSequence) { /* show fallback / message */ }
        })

    prompt.authenticate(
        BiometricPrompt.PromptInfo.Builder()
            .setTitle(activity.getString(R.string.unlock_records_title))
            .setSubtitle(activity.getString(R.string.unlock_records_subtitle))
            .setAllowedAuthenticators(BiometricManager.Authenticators.BIOMETRIC_STRONG)   // Class 3 only for crypto
            .setNegativeButtonText(activity.getString(R.string.cancel))
            .build(),
        BiometricPrompt.CryptoObject(cipher),
    )
}
```

- **Class 3 (BIOMETRIC_STRONG)** is required for crypto-bound auth. Class 2 (weak) can't unlock
  keys.
- `DEVICE_CREDENTIAL` (PIN/pattern) can be allowed as a fallback (combined authenticators, API 30+
  for crypto).
- Check availability with `BiometricManager.canAuthenticate(...)` and offer settings enrollment.
- Handle `KeyPermanentlyInvalidatedException` (new fingerprint enrolled): re-authenticate with the
  account and re-create the key.
- UX for a medical app: offer "Require biometric to open medical records" as an **option**. Don't
  force it on every app open.

---

## 6. Backups

**Auto Backup** (Android 6+) uploads app data to Google Drive (up to 25 MB), and **device-to-device
transfer** copies it to new phones. By default this includes files, databases and shared prefs.

```xml
<!-- AndroidManifest.xml -->
<application
    android:allowBackup="true"
    android:dataExtractionRules="@xml/data_extraction_rules"   <!-- Android 12+ -->
    android:fullBackupContent="@xml/backup_rules">             <!-- Android 11 and lower -->
```

```xml
<!-- res/xml/data_extraction_rules.xml -->
<data-extraction-rules>
    <cloud-backup>
        <exclude domain="sharedpref" path="medica_keyset_prefs.xml" />
        <exclude domain="file" path="datastore/session.preferences_pb" />
        <exclude domain="database" path="medica.db" />            <!-- PHI cache: re-download instead -->
    </cloud-backup>
    <device-transfer>
        <exclude domain="file" path="datastore/session.preferences_pb" />
        <exclude domain="sharedpref" path="medica_keyset_prefs.xml" />
    </device-transfer>
</data-extraction-rules>
```

- **Tokens and keysets must never be restored** onto another device. The Keystore key won't exist
  there, so encrypted data becomes garbage and causes crashes. Restored tokens also act as session
  transfer.
- Settings (language, theme, text size) are fine to back up. That's a nice UX.
- Alternatively, `android:allowBackup="false"` (simplest for highly sensitive apps, but users lose
  harmless settings too).
- Test with `adb shell bmgr backupnow <pkg>` and `adb shell bmgr restore <pkg>`.

---

## 7. Clearing data, screenshots and other leaks

### Logout
Clear **everything user-specific**:
- tokens (local and **revoked on the server**, file 03),
- Room user tables (or delete the DB file),
- DataStore user data,
- the encrypted keyset (or keep it per user),
- image and HTTP caches,
- files (downloaded PDFs),
- in-memory caches and singletons (Phase 4, file 05),
- WorkManager jobs for that user (`cancelAllWork` by tag),
- notifications (`NotificationManager.cancelAll()`),
- the push token registration (Phase 5, file 06).

Write a single `SessionCleaner` that every logout path (manual, 401 refresh failure, account
deletion) calls, and **test it**.

### Screenshots and recents

```kotlin
// On screens showing PHI (records, prescriptions, chat):
window.setFlags(WindowManager.LayoutParams.FLAG_SECURE, WindowManager.LayoutParams.FLAG_SECURE)

// Compose: per-screen toggle
@Composable fun SecureScreen(content: @Composable () -> Unit) {
    val activity = LocalActivity.current
    DisposableEffect(Unit) {
        activity?.window?.addFlags(WindowManager.LayoutParams.FLAG_SECURE)
        onDispose { activity?.window?.clearFlags(WindowManager.LayoutParams.FLAG_SECURE) }
    }
    content()
}
```

`FLAG_SECURE`:
- blocks screenshots and screen recording,
- shows a blank thumbnail in recents,
- prevents display on non-secure displays (casting).

Android 14 added `ScreenCaptureCallback` to detect screenshots (without blocking them). Android
13+'s `setRecentsScreenshotEnabled(false)` hides only the recents thumbnail.

Trade-off: users sometimes **want** to screenshot an appointment confirmation. Apply
`FLAG_SECURE` to truly sensitive screens, not the whole app (a product decision).

### Other leak channels
- **Logs:** never log tokens, PHI or full request bodies in release. Strip logs with R8
  (`-assumenosideeffects class android.util.Log { *; }`) or use Timber with a release tree that
  drops debug logs.
- **Keyboard caches:** `KeyboardOptions(autoCorrect = false, keyboardType = KeyboardType.Password)`
  for sensitive fields, and `ImeOptions.NO_PERSONALIZED_LEARNING` (`imeOptions` flag
  `flagNoPersonalizedLearning`) so the keyboard doesn't learn medical terms or IDs.
- **Clipboard:** mark sensitive clips as such (file 01). Avoid auto-copying.
- **Notifications** (Phase 5, file 06) and **widgets** (Glance) showing PHI on the lock screen.
- **External storage / Downloads:** encrypted or app-private storage for medical documents. Use SAF
  only when the user explicitly exports.

---

## Pitfalls

1. Rolling your own crypto, or using ECB, static IVs, or Base64 "encryption".
2. Hard-coded encryption keys in code (extractable in minutes).
3. BiometricPrompt without a CryptoObject (bypassable).
4. Not handling Keystore key invalidation (crash loops).
5. Backing up tokens and keysets.
6. Incomplete logout (data of user A visible to user B).
7. PHI in logs, notifications or recents thumbnails.
8. Keeping deprecated EncryptedSharedPreferences without a migration plan.
9. Encrypting the only copy of irreplaceable data with a device-bound key.

---

## Interview questions

1. What does the Android Keystore protect against? TEE vs StrongBox?
2. Why use Tink instead of `javax.crypto` directly?
3. What does AES-GCM provide? What happens if a nonce repeats?
4. Why was EncryptedSharedPreferences deprecated, and what replaces it?
5. How do you make biometric authentication actually secure?
6. What happens to Keystore keys when a new fingerprint is enrolled?
7. How do you keep tokens out of backups?
8. What should logout clear?
9. When would you use `FLAG_SECURE`, and what are the trade-offs?

---

## Exercises

1. **Encrypted token store.** Implement token storage with DataStore + Tink (Keystore master key).
   Test encryption, decryption, tamper detection (modified bytes → failure), and key-loss
   recovery.
2. **Biometric unlock.** Add optional biometric unlock for opening medical records in a sample
   (CryptoObject-bound key, invalidation handling, credential fallback).
3. **Backup rules.** Configure `dataExtractionRules` so tokens, keysets and the PHI cache are never
   backed up. Verify with `bmgr`.
4. **SessionCleaner.** Implement and test a `SessionCleaner` that wipes everything user-specific.
   Run it from every logout path.
5. **Leak audit.** Search both apps for `Log.`, `println`, `HttpLoggingInterceptor` levels,
   `EncryptedSharedPreferences` and screens with PHI lacking `FLAG_SECURE`. Fix the top findings.

---

## Resources (with what you'll learn there)

### Official documentation
- **Android Keystore system**: https://developer.android.com/privacy-and-security/keystore
  - Key generation, hardware backing, StrongBox, key use authorization, and supported algorithms.
- **Key attestation**: https://developer.android.com/privacy-and-security/security-key-attestation
  - Verifying hardware-backed keys on your server, attestation extensions, and root certificates.
- **Cryptography on Android**: https://developer.android.com/privacy-and-security/cryptography
  - Recommended algorithms, deprecated ones, and providers.
- **Tink for Android / Java**: https://developers.google.com/tink
  - Primitives (AEAD, streaming AEAD, MAC, signatures), keysets, key management, and Android
    Keystore integration.
- **Tink: choosing a primitive / AEAD**: https://developers.google.com/tink/aead
  - When to use AEAD, associated data semantics, and key templates.
- **Biometric authentication**: https://developer.android.com/identity/sign-in/biometric-auth
  - BiometricPrompt, authenticator classes, CryptoObject binding, and handling errors.
- **Data backup (Auto Backup)**: https://developer.android.com/identity/data/autobackup
  - What's backed up, `dataExtractionRules` syntax, testing backup and restore.
- **Security-crypto library releases (deprecation notes)**: https://developer.android.com/jetpack/androidx/releases/security
  - The status of EncryptedSharedPreferences and related APIs.
- **SQLCipher for Android**: https://www.zetetic.net/sqlcipher/sqlcipher-for-android/
  - Integration with Room via `SupportOpenHelperFactory`, and performance notes.
- **Secure sensitive activities (FLAG_SECURE, screen capture detection)**: https://developer.android.com/security/fraud-prevention/activities
  - Protecting sensitive screens from capture, and Android 14 screenshot detection.
- **OWASP MASTG: Android data storage tests**: https://mas.owasp.org/MASTG/
  - How testers find sensitive data in prefs, DBs, logs, backups and memory.

### Articles and books (search by exact title)
- **"Data encryption on Android with Jetpack Security"**, *Android Developers* (Medium)
  - The original EncryptedSharedPreferences article. Read it for the concepts (master keys,
    keysets), knowing the library is now deprecated.
- **"Goodbye EncryptedSharedPreferences: a 2025 migration guide"**, *ProAndroidDev* (Medium) and
  similar community posts
  - Migrating to DataStore + Tink, with code and pitfalls.
- **"Using BiometricPrompt with CryptoObject: how and why"**, Isai Damier, *Android Developers*
  (Medium)
  - Why crypto-bound biometrics matter, with a complete implementation.
- **"Cryptographic Right Answers"**, Latacora (latacora.com/blog)
  - A practical cheat sheet: which algorithms and modes to use for each need (2018 + 2024 updates).
- **Serious Cryptography, 2nd edition** (Jean-Philippe Aumasson)
  - A modern, readable introduction to how ciphers, AEAD, hashing and key exchange work, and how
    they fail.

---

## Checklist

- [ ] I can explain Keystore, TEE/StrongBox and key invalidation
- [ ] I built an encrypted token store with Tink and tests
- [ ] I implemented crypto-bound biometric unlock
- [ ] My backup rules exclude secrets, and logout clears everything
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
