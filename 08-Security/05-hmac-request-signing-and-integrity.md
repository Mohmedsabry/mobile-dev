# HMAC, Request Signing and Message Integrity

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 02 (crypto) and 03 (network security and auth)

## Why it matters

TLS protects data **in transit between two endpoints**. Many security problems are about something
else: **is this message authentic and unchanged, and did it really come from who it claims?**
Examples:
- a payment provider's webhook telling your backend "appointment fee paid",
- a download link for a lab result that must expire in 10 minutes,
- an OTP code,
- a JWT signed with HS256,
- an API that wants to reject replayed requests.

**HMAC** (Hash-based Message Authentication Code) is the standard tool for these. It's also one
of the most **misused** tools in mobile apps: "we sign every request with a secret key in the APK"
is a very common, and mostly useless, design. This file teaches both how to use it and when it
doesn't help.

---

## 1. Hash vs MAC vs digital signature

| | Hash (SHA-256) | MAC (HMAC-SHA256) | Digital signature (ECDSA, Ed25519, RSA) |
|---|---|---|---|
| Key | none | **shared secret key** (symmetric) | **private key** signs, **public key** verifies |
| Proves integrity? | only if the hash itself is delivered safely | ✅ | ✅ |
| Proves authenticity? | ❌ anyone can compute a hash | ✅ to anyone **who holds the key** | ✅ to **anyone** with the public key |
| Non-repudiation | ❌ | ❌ both sides can create the MAC | ✅ only the private-key holder can sign |
| Speed | fastest | very fast | slower |
| Typical uses | checksums, content addressing, password hashing (with slow KDFs) | webhooks, signed URLs, JWT HS256, cookies, TOTP, API request signing | JWT RS256/ES256, APK signing, certificate chains, device attestation |

**Rule of thumb:**
- If **both sides can safely share a secret** (server ↔ server, server ↔ itself), use HMAC.
- If **the verifier must not be able to create signatures** (many verifiers, public clients),
  use digital signatures.

---

## 2. How HMAC works

```
HMAC(K, m) = H( (K' ⊕ opad) ‖ H( (K' ⊕ ipad) ‖ m ) )

K'   = key padded (or hashed if longer than the block size) to the block size (64 bytes for SHA-256)
ipad = 0x36 repeated, opad = 0x5c repeated, ‖ = concatenation
```

- **Why not `SHA256(key ‖ message)`?** SHA-256 (a Merkle–Damgård hash) is vulnerable to
  **length-extension attacks**: knowing `H(key‖m)`, an attacker can compute `H(key‖m‖padding‖x)`
  **without the key**. HMAC's nested construction prevents this. Never build your own MAC from a
  plain hash. (SHA-3 and BLAKE2/3 aren't vulnerable and have keyed modes, but HMAC-SHA256 is the
  interoperable default.)
- **Key size:** use a random key of at least 32 bytes for HMAC-SHA256, from a CSPRNG
  (`SecureRandom`), never a human password. If you must derive a key from a password, use a KDF
  (Argon2/PBKDF2). If you derive several keys from one master key, use **HKDF**.
- **Output:** 32 bytes for SHA-256. It's usually encoded as hex or base64url. Truncation (for
  example to 16 bytes) is allowed but reduces security margin.
- **Verification must be constant-time**, or timing differences leak how many bytes matched.

### Kotlin (JVM/Android)

```kotlin
import javax.crypto.Mac
import javax.crypto.spec.SecretKeySpec
import java.security.MessageDigest

fun hmacSha256(key: ByteArray, message: ByteArray): ByteArray =
    Mac.getInstance("HmacSHA256").run {
        init(SecretKeySpec(key, "HmacSHA256"))
        doFinal(message)
    }

fun verify(key: ByteArray, message: ByteArray, receivedMac: ByteArray): Boolean =
    MessageDigest.isEqual(hmacSha256(key, message), receivedMac)     // ✅ constant-time
    // ❌ hmac.contentEquals(received) or hex1 == hex2 → returns at first differing byte

fun ByteArray.toHex() = joinToString("") { "%02x".format(it) }
```

On Kotlin Multiplatform, use a multiplatform crypto library (e.g., **cryptography-kotlin** by
whyoleg, which wraps JCA on JVM/Android, CommonCrypto/OpenSSL on Apple, and WebCrypto on JS)
rather than writing actuals yourself.

### HMAC keys in the Android Keystore

The Keystore can **generate** HMAC keys that never leave secure hardware:

```kotlin
val kg = KeyGenerator.getInstance(KeyProperties.KEY_ALGORITHM_HMAC_SHA256, "AndroidKeyStore")
kg.init(KeyGenParameterSpec.Builder("local_integrity_key", KeyProperties.PURPOSE_SIGN).build())
val key = kg.generateKey()
val mac = Mac.getInstance("HmacSHA256").apply { init(key) }        // key material never in app memory
```

Because the key can't be exported, the **server can't verify** these MACs. That makes them useful
for **local integrity** (detecting tampering with a cached file, or with a local DB row that
holds a security decision), not for client-to-server authentication. For proving something to the
server, use an **asymmetric** Keystore key (section 6).

---

## 3. Real uses of HMAC

### A) Verifying webhooks (server side): the most common real use
Payment providers (Stripe, Paymob, Fawry, Checkout.com), GitHub, Twilio and Slack sign their
webhook calls with a secret you share with them.

```
Stripe-Signature: t=1797840000,v1=5257a869e7ecebeda32affa62cdca3fa51cad7e77a0e56ff536d0ce8e108d8bd
signed_payload = "{t}.{raw request body}"
expected = HMAC_SHA256(webhook_secret, signed_payload)
```

```kotlin
// Ktor: verify a Stripe-style webhook
post("/webhooks/payments") {
    val raw = call.receiveChannel().toByteArray()                     // RAW bytes — never re-serialize parsed JSON
    val header = call.request.header("Stripe-Signature") ?: return@post call.respond(HttpStatusCode.BadRequest)
    val parts = header.split(",").associate { it.substringBefore("=") to it.substringAfter("=") }
    val t = parts["t"]?.toLongOrNull() ?: return@post call.respond(HttpStatusCode.BadRequest)
    val sig = parts["v1"]?.hexToByteArray() ?: return@post call.respond(HttpStatusCode.BadRequest)

    if (abs(clock.instant().epochSecond - t) > 300) return@post call.respond(HttpStatusCode.BadRequest)  // replay window: 5 min
    val expected = hmacSha256(webhookSecret, "$t.".toByteArray() + raw)
    if (!MessageDigest.isEqual(expected, sig)) return@post call.respond(HttpStatusCode.Unauthorized)

    val event = json.decodeFromString<PaymentEvent>(raw.decodeToString())
    if (!processedEvents.insertIfAbsent(event.id)) return@post call.respond(HttpStatusCode.OK)   // idempotent (Phase 11 file 06)
    payments.markPaid(event.appointmentId, event.amount)
    call.respond(HttpStatusCode.OK)
}
```

Key points:
- **Sign and verify the raw bytes.** Parsing and re-encoding JSON changes whitespace and key
  order, and the MAC won't match. (Or worse, you verify one thing and process another.)
- Include a **timestamp in the signed data** and reject old messages (replay protection).
- Treat webhooks as **at-least-once**: deduplicate by event ID.
- Support **secret rotation**: accept signatures from both the old and new secret during a
  transition (Stripe sends multiple `v1` values).
- Even when the signature is valid, **re-fetch critical state** from the provider's API if the
  amount matters, or check the amount against your own records.

### B) Signed, expiring URLs
"Download lab result PDF, valid for 10 minutes, for this user only":

```
https://files.medicalab.dev/results/r_123.pdf?uid=u_9&exp=1797840600&kid=k2&sig=<base64url(HMAC(key_k2, "GET\n/results/r_123.pdf\nu_9\n1797840600"))>
```

- The server (or CDN edge) recomputes and compares the MAC, and checks `exp`. No DB lookup is
  needed.
- Include **everything that must not change**: method, path, user, expiry. Include `kid` (a key
  ID) for rotation.
- Cloud equivalents: **GCS/S3 signed URLs** (they use RSA or HMAC under the hood), and CloudFront
  or Cloud CDN signed URLs/cookies. Prefer these over home-made schemes for files.

### C) Tamper-proof tokens and cursors
- **JWT HS256** = HMAC over `base64url(header).base64url(payload)` (Phase 11, file 05). Fine for a
  single service that both issues and verifies. Use asymmetric keys when other services verify.
- **Pagination cursors, "magic link" tokens, password-reset tokens, unsubscribe links:** HMAC the
  payload so clients can't edit it (for example change `userId` inside a base64 cursor).
- **Cookies:** Ktor's `SessionTransportTransformerMessageAuthentication` signs session cookies
  with HMAC.

### D) One-time passwords: HOTP and TOTP
- **HOTP (RFC 4226):** `code = truncate(HMAC-SHA1(secret, counter)) mod 10^6`.
- **TOTP (RFC 6238):** the same with `counter = floor(unixTime / 30)`. Google Authenticator,
  Microsoft Authenticator and most 2FA apps use this. It's good for doctor/admin MFA in
  MedicaLab.
- The server allows ±1 time step for clock drift, rate-limits attempts, and prevents reuse of a
  code inside its window.

### E) API request signing (server-to-server)
AWS **Signature Version 4** is the reference design:
1. Build a **canonical request**: method, path, sorted query string, sorted lowercase headers,
   list of signed headers, and the SHA-256 of the body.
2. Create a string to sign that includes the timestamp and scope (date/region/service).
3. Derive a signing key with chained HMACs (`kDate → kRegion → kService → kSigning`), so leaked
   derived keys have limited scope.
4. Send the signature in the `Authorization` header. The server repeats the same steps.

**Canonicalization is where bugs live:** URL encoding differences, duplicate headers, trailing
slashes, and header case. Use a library or a carefully specified format, and test against
official vectors. The IETF **HTTP Message Signatures (RFC 9421)** standardizes signing HTTP
requests (with HMAC or asymmetric keys) and is worth knowing.

---

## 4. Replay protection

A valid signed message can be **captured and sent again** ("book this slot" twice, "mark paid"
twice). HMAC alone doesn't stop that. Add:

| Technique | How | Notes |
|---|---|---|
| **Timestamp** in the signed data | reject if older than N minutes | needs roughly synchronized clocks (allow skew) |
| **Nonce** (unique random value) | store seen nonces until they expire. Reject duplicates | needs shared storage (Redis with TTL) |
| **Idempotency key / event ID** | process each key once (Phase 11, file 01) | protects the business operation even when replays pass other checks |
| **Monotonic counter** | per client, reject counters ≤ the last seen | used in HOTP and some IoT protocols |
| **Short-lived tokens** | expiring JWTs, signed URLs with `exp` | limits the replay window |

Use **timestamp + nonce** for signed requests, and **idempotency** for the business effect.

---

## 5. The mobile trap: a secret in the APK is not a secret

A common design: "the app computes `HMAC(APP_SECRET, request)` and the backend verifies it, so only
our app can call our API." **This doesn't work against a motivated attacker:**
- Anything in the APK can be extracted: `strings`, jadx/apktool decompiling, native `.so`
  disassembly, and **runtime hooking with Frida** (which reads the key or calls your signing
  function directly, however obfuscated it is).
- One extracted key lets an attacker sign any request, forever, for every user, until you ship a
  new key (and old app versions keep the old one).
- Obfuscation, NDK storage, splitting the key, and "white-box crypto" only **raise the cost**.
  That's sometimes fine (it stops casual scraping), but it's never a security boundary.

**What actually provides each property:**

| Goal | Right tool |
|---|---|
| Protect data in transit | TLS (+ pinning where justified: file 03) |
| Know **which user** is calling | user authentication: short-lived access tokens (OAuth/OIDC) |
| Know the call comes from **your genuine app on a genuine device** | **Play Integrity API** / **Firebase App Check** (Phase 16, file 01). These are attestation tokens signed by Google that the server verifies |
| Bind requests to **this device/session** (stolen tokens are useless elsewhere) | an **asymmetric** key generated in the Keystore, with its public key registered at login (optionally with **key attestation**), then sign requests with it. Or the standard **DPoP (RFC 9449)** |
| Stop abuse of expensive endpoints (OTP, search scraping) | rate limiting, App Check/Play Integrity, CAPTCHA/risk scoring |
| Protect webhooks, signed URLs, server-to-server calls | **HMAC** ✅ (the secret stays on servers) |

### Per-session HMAC keys (acceptable when designed right)
If you really need request MACs from the app (for example a legacy gateway requires them):
1. After the user logs in, the server creates a **random per-session key** and returns it over
   TLS. It's bound to that session and expires with it.
2. The app stores it encrypted with a Keystore key (file 02) and signs requests:
   `HMAC(sessionKey, method‖path‖timestamp‖nonce‖SHA256(body))`.
3. The server looks up the session's key, verifies the MAC, checks the timestamp and nonce, and
   rotates or revokes the key with the session.

A leaked key then affects **one session**, not the whole user base. It still doesn't prove the app
is genuine. For that, use attestation.

### Device-bound asymmetric signing (stronger)

```kotlin
// Generate once (non-exportable EC key in TEE/StrongBox)
val kpg = KeyPairGenerator.getInstance(KeyProperties.KEY_ALGORITHM_EC, "AndroidKeyStore")
kpg.initialize(
    KeyGenParameterSpec.Builder("request_signing", KeyProperties.PURPOSE_SIGN)
        .setDigests(KeyProperties.DIGEST_SHA256)
        .setAttestationChallenge(serverChallenge)          // key attestation: server verifies the key lives in secure hardware
        .build()
)
val pair = kpg.generateKeyPair()                           // send pair.public (+ attestation cert chain) to server at login

// Sign each request
fun sign(data: ByteArray): ByteArray = Signature.getInstance("SHA256withECDSA").run {
    initSign((KeyStore.getInstance("AndroidKeyStore").apply { load(null) }.getEntry("request_signing", null) as KeyStore.PrivateKeyEntry).privateKey)
    update(data); sign()
}
```

The private key can't be extracted (even root can't copy it from StrongBox/TEE). A stolen access
token is useless without the device. Frida on a compromised device can still **use** the key while
the app runs, which is why attestation and server-side risk signals complete the picture.

---

## 6. Key management for HMAC secrets (server side)

- Store secrets in a **secret manager** (GCP Secret Manager, AWS Secrets Manager, Vault), never in
  git or images (Phase 12).
- **Key IDs (`kid`)** in every signed artifact enable rotation without downtime: sign with the new
  key, accept both the old and new keys for verification until the old artifacts expire.
- **Separate keys per purpose** (webhooks, signed URLs, cursors, sessions). Derive them with HKDF
  from a master key if convenient: `HKDF(master, info = "signed-urls-v2")`.
- **Rotate** on a schedule and immediately after a suspected leak. Log verification failures
  (without logging secrets or full signatures) and alert on spikes.

---

## Pitfalls

1. Comparing MACs with `==`/`contentEquals` (timing leaks). Use `MessageDigest.isEqual`.
2. `SHA256(secret + message)` instead of HMAC (length extension).
3. Verifying a re-serialized parsed body instead of the raw bytes.
4. Signing only the body, not the method, path, query and timestamp (an attacker moves a valid
   signature to another endpoint).
5. No timestamp or nonce (replays). No idempotency for the business effect.
6. A static HMAC secret in the APK treated as proof that the request came from the app.
7. One key for everything, no key IDs, never rotated.
8. Logging full signatures, secrets or signed URLs (signed URLs are bearer credentials until they
   expire).
9. Inventing a canonicalization format without test vectors.

---

## Interview questions

1. What's the difference between a hash, a MAC and a digital signature?
2. Why is `SHA256(key ‖ message)` insecure? What does HMAC do differently?
3. How do you verify a payment webhook securely? What about replays and duplicates?
4. Why must MAC comparison be constant-time?
5. Design an expiring download link for a lab result.
6. A teammate proposes signing all API requests with a secret stored in the app. What do you say,
   and what do you propose instead?
7. How do TOTP codes work?
8. How do you rotate HMAC keys without breaking existing signed links or tokens?
9. How can you bind an access token to a device?

---

## Exercises

1. **HMAC utilities.** Implement `hmacSha256`, constant-time `verify`, and hex/base64url helpers.
   Test them against the **RFC 4231** HMAC-SHA256 test vectors.
2. **Webhook endpoint.** In the MedicaLab Ktor server, implement a Stripe-style signed webhook:
   raw-body verification, a 5-minute timestamp window, deduplication by event ID, and support for
   two secrets during rotation. Write tests for tampered bodies, old timestamps, wrong secrets and
   duplicates.
3. **Signed lab-result links.** Generate URLs with `uid`, `exp`, `kid` and `sig`. Verify them in a
   Ktor route. Prove that changing any parameter, or waiting past `exp`, fails. Then compare with a
   GCS signed URL.
4. **TOTP MFA.** Implement TOTP enrollment (secret + `otpauth://` QR) and verification (±1 step,
   rate limit, no reuse) for doctor accounts. Test it with Google Authenticator.
5. **Break the APK secret.** Build a toy app with a hard-coded HMAC key, then extract it with jadx
   (and, optionally, read it at runtime with Frida on an emulator). Write a one-page note on what
   to use instead.
6. **Device-bound signing (stretch).** Generate a Keystore EC key with attestation, register the
   public key, sign requests, and verify them on the server.

---

## Resources (with what you'll learn there)

### Standards
- **RFC 2104 HMAC**: https://www.rfc-editor.org/rfc/rfc2104
  - The original HMAC definition and its security rationale. Short and readable.
- **RFC 4231 HMAC-SHA test vectors**: https://www.rfc-editor.org/rfc/rfc4231
  - Official vectors to test your implementation.
- **RFC 5869 HKDF**: https://www.rfc-editor.org/rfc/rfc5869
  - Extract-and-expand key derivation built on HMAC, for deriving per-purpose keys.
- **RFC 4226 HOTP** and **RFC 6238 TOTP**: https://www.rfc-editor.org/rfc/rfc4226 · https://www.rfc-editor.org/rfc/rfc6238
  - How authenticator-app codes are computed, with truncation details and test values.
- **RFC 9421 HTTP Message Signatures**: https://www.rfc-editor.org/rfc/rfc9421
  - The standard way to sign HTTP requests and responses (components, signature parameters,
    algorithms).
- **RFC 9449 DPoP**: https://www.rfc-editor.org/rfc/rfc9449
  - Binding OAuth access tokens to a client's key pair, so stolen tokens can't be replayed.

### Official documentation
- **Android Keystore system**: https://developer.android.com/privacy-and-security/keystore
  - Generating HMAC and EC keys, StrongBox, key use authorizations, and key attestation.
- **Verifying hardware-backed key pairs with key attestation**: https://developer.android.com/privacy-and-security/security-key-attestation
  - The attestation certificate chain, and how a server verifies a key lives in secure hardware.
- **Play Integrity API**: https://developer.android.com/google/play/integrity
  - Requesting and verifying integrity verdicts (app, device, account) on your server.
- **Stripe: Check webhook signatures**: https://docs.stripe.com/webhooks#verify-events
  - A real production scheme: signed payload format, tolerance, multiple signatures during
    rotation.
- **AWS Signature Version 4**: https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_sigv.html
  - The canonical request and the derived signing-key chain. The best-known request-signing
    design.
- **Google Cloud Storage signed URLs**: https://cloud.google.com/storage/docs/access-control/signed-urls
  - Managed expiring URLs for files, V4 signing, and HMAC keys for service accounts.
- **cryptography-kotlin**: https://whyoleg.github.io/cryptography-kotlin/
  - Multiplatform HMAC, digests, AES and ECDSA for KMP projects.

### Books and articles (search by exact title)
- **Serious Cryptography, 2nd ed.** (Jean-Philippe Aumasson), chapter on keyed hashing
  - MACs, PRFs, HMAC, and why length extension breaks naive constructions.
- **"Everything you need to know about hash length extension attacks"**, SkullSecurity blog (Ron Bowes, 2012)
  - A worked demonstration of the attack HMAC prevents.
- **"A Lesson In Timing Attacks (or, Don't use MessageDigest.isEquals)"**, Coda Hale (2009)
  - The historical bug: Java's `MessageDigest.isEqual` was **not** constant-time before Java 6u17.
    It's fixed now, and the post shows why constant-time comparison matters.
- **"API keys in mobile apps are not secrets"** / **"Hardcoded secrets in mobile apps"** (OWASP MASTG test cases MASTG-TEST for secrets, and Approov/Guardsquare blogs)
  - How secrets are extracted from apps, and what attestation adds.
- **OWASP MASVS: MASVS-CRYPTO and MASVS-RESILIENCE**: https://mas.owasp.org/MASVS/
  - Requirements for proper key management and for anti-tampering as defense in depth.

---

## Checklist

- [ ] I can explain hash vs MAC vs signature and why HMAC resists length extension
- [ ] I verify webhooks on raw bytes with timestamp and dedup
- [ ] I built expiring signed links with key IDs
- [ ] I know why APK secrets fail and what to use instead (App Check / Play Integrity / device-bound keys)
- [ ] I implemented TOTP and tested it against an authenticator app

## My notes

_Write your 5-line summary here after finishing the file._
