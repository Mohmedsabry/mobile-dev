# Network Security and Authentication

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 01–02, Phase 5 files 01–02

## Why it matters

Authentication bugs are the most damaging mobile security bugs:
- sessions that never expire,
- tokens that survive logout,
- OAuth flows vulnerable to code interception,
- password logins that get phished.

Getting **TLS, OAuth/OIDC, token lifecycle, passkeys and app attestation** right protects every
patient and doctor account. And since doctors' accounts can see many patients' data, their
accounts are high-value targets.

---

## 1. TLS basics

TLS (Transport Layer Security) gives you:
- **confidentiality** (encryption),
- **integrity** (tamper detection),
- **server authentication** (certificates).

### The TLS 1.3 handshake (simplified)
1. **ClientHello:** supported cipher suites and a key share (ephemeral Diffie-Hellman public key).
2. **ServerHello:** the chosen cipher and the server's key share. Both sides compute the shared
   secret (**forward secrecy**: past traffic stays safe even if the server's long-term key leaks
   later).
3. **Server certificate + CertificateVerify:** proves the server owns the private key for a
   certificate.
4. **The client validates the certificate chain:**
   - signed by a trusted **CA** in the device trust store,
   - hostname matches (SAN),
   - not expired,
   - (Certificate Transparency on recent Android: logged publicly).
5. Encrypted application data flows. That's 1 round trip in total (0-RTT on resumption).

### Network Security Configuration

```xml
<!-- res/xml/network_security_config.xml -->
<network-security-config>
    <base-config cleartextTrafficPermitted="false">      <!-- default since targetSdk 28 -->
        <trust-anchors><certificates src="system" /></trust-anchors>   <!-- user-installed CAs NOT trusted (default since 24) -->
    </base-config>

    <domain-config>
        <domain includeSubdomains="true">api.medicaprof.com</domain>
        <pin-set expiration="2027-06-30">
            <pin digest="SHA-256">AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=</pin>
            <pin digest="SHA-256">BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB=</pin>   <!-- backup -->
        </pin-set>
    </domain-config>

    <debug-overrides>                                     <!-- only applies when android:debuggable="true" -->
        <trust-anchors><certificates src="user" /></trust-anchors>
    </debug-overrides>
</network-security-config>
```

### Never do these
- A custom `X509TrustManager` that trusts everything, or a `HostnameVerifier` that returns `true`.
  This is the most common critical finding in mobile pentests, and Google Play may reject apps for
  it.
- `WebViewClient.onReceivedSslError { handler.proceed() }`.
- Sensitive data in URLs (logged everywhere).
- Mixed HTTP/HTTPS for "non-sensitive" resources (images can leak which doctor someone is viewing).

### Certificate pinning trade-offs
See Phase 5, file 02. In summary:
- pin public keys (SPKI),
- always include a backup pin,
- set an expiration,
- coordinate rotations,
- for most apps, consider whether CT + system trust is sufficient.

For a health app, security audits frequently request pinning. Implement it carefully, with
monitoring and a kill-switch strategy (expiration).

---

## 2. OAuth 2.0 and OpenID Connect for mobile

### Vocabulary
- **OAuth 2.0:** **authorization** delegation. The app obtains an **access token** to call APIs on
  the user's behalf.
- **OpenID Connect (OIDC):** an **authentication** layer on top of OAuth. It adds an **ID token**
  (a JWT about the user: `sub`, `email`, `auth_time`) and a `userinfo` endpoint.
- **Authorization server (AS) / identity provider:** Keycloak, Auth0, Okta, Cognito, Firebase Auth,
  your own.
- **Public client:** a mobile app **can't keep a client secret** (anyone can extract it from the
  APK). That's why mobile flows use **PKCE** instead of secrets.

### Authorization Code + PKCE (RFC 7636): the mobile standard (RFC 8252 "OAuth for Native Apps")

```
App                                Browser (Custom Tab)              Authorization Server            API
 │ 1. code_verifier = random(43–128 chars)
 │    code_challenge = BASE64URL(SHA256(code_verifier))
 │ 2. open /authorize?response_type=code&client_id=…&redirect_uri=…
 │      &code_challenge=…&code_challenge_method=S256&state=…&scope=openid profile offline_access
 │ ───────────────────────────────►│────────────────────────────────►│
 │                                  │   user logs in (password, MFA, passkey) in the AS's page
 │                                  │◄──── 302 redirect_uri?code=XYZ&state=… ─│
 │◄───────── App Link / redirect ───│
 │ 3. verify state matches
 │ 4. POST /token  grant_type=authorization_code&code=XYZ&code_verifier=…&redirect_uri=…
 │ ─────────────────────────────────────────────────────────────────►│ checks SHA256(verifier) == challenge
 │◄──────────────── access_token, refresh_token, id_token ───────────│
 │ 5. GET /records  Authorization: Bearer access_token ──────────────────────────────────────────────►│
```

Why each piece matters:
- **External user agent** (Chrome Custom Tabs, not a WebView). The app never sees the password, the
  user sees the real URL, and SSO cookies are shared. WebView logins are discouraged and blocked
  by Google sign-in.
- **PKCE:** a malicious app that intercepts the redirect (custom scheme hijacking) gets the `code`
  but not the `code_verifier`, so the code is useless.
- **`state`:** prevents CSRF (an attacker injecting their own authorization response).
- **Redirect URI:** prefer **App Links** (`https://medicaprof.com/oauth/callback`, verified)
  over custom schemes.
- **`nonce`** (OIDC): binds the ID token to the request, which prevents replay.
- **Validate the ID token** (signature via the AS's JWKS, `iss`, `aud`, `exp`, `nonce`). The
  backend should validate access tokens on every request.

### AppAuth for Android

```kotlin
val serviceConfig = AuthorizationServiceConfiguration(Uri.parse("https://auth.medicaprof.com/authorize"), Uri.parse("https://auth.medicaprof.com/token"))
val request = AuthorizationRequest.Builder(serviceConfig, CLIENT_ID, ResponseTypeValues.CODE, Uri.parse("https://medicaprof.com/oauth/callback"))
    .setScopes("openid", "profile", "offline_access")
    .build()                                         // AppAuth generates PKCE verifier/challenge and state automatically

val authService = AuthorizationService(context)
launcher.launch(authService.getAuthorizationRequestIntent(request))   // opens a Custom Tab

// In the result:
val response = AuthorizationResponse.fromIntent(data!!)
authService.performTokenRequest(response!!.createTokenExchangeRequest()) { tokenResponse, ex -> … }
```

AppAuth is the OpenID Foundation's reference library (Android and iOS). Many IdPs ship their own
SDKs built on the same flow.

### Flows NOT to use on mobile
- **Implicit flow** (tokens in the URL fragment): deprecated.
- **Resource Owner Password Credentials** (the app collects the password and posts it to /token):
  deprecated in OAuth 2.1. Sometimes used for first-party apps, but you lose MFA, SSO and
  phishing resistance.
- Client secrets embedded in the app.

**OAuth 2.1** (draft) consolidates best practices: PKCE required, no implicit, no password grant,
exact redirect URI matching, and refresh token rotation or sender-constraining for public clients.

---

## 3. Tokens: lifecycle, rotation, revocation

| Token | Lifetime | Stored | Sent to |
|---|---|---|---|
| **Access token** | short (5–15 min) | memory + encrypted storage | resource APIs |
| **Refresh token** | long (days–months), **rotated on each use** | encrypted storage (Keystore/Tink), never in backups | the token endpoint only |
| **ID token** | short | rarely stored | the app reads claims. Never use it as an API credential |

### JWT basics
- `header.payload.signature`, Base64URL-encoded. **Signed, not encrypted**: anyone can read the
  claims, so **don't put PHI in JWTs**.
- The client may read `exp` for proactive refresh, but **the server must validate** signature,
  `iss`, `aud`, `exp` and scopes.
- Opaque tokens (random strings checked against the AS via introspection) are also common. The app
  doesn't care which kind it gets.

### Refresh token rotation and reuse detection
Each refresh returns a **new refresh token** and invalidates the old one. If an old refresh token
is ever reused (meaning it was stolen), the AS **revokes the whole token family**, logging out
both the attacker and the user. That's why your client must:
- **serialize refreshes** (Phase 5, file 02: the race condition causes false "reuse" and random
  logouts),
- **persist the new refresh token atomically** before using the new access token.

### Secure logout
1. Call the **revocation endpoint** (RFC 7009) for the refresh token (and the access token if
   supported).
2. Optionally use **RP-initiated logout** (OIDC end-session endpoint) to end the IdP's browser
   session too (otherwise the next login is silent SSO).
3. **Clear local data** (`SessionCleaner`, file 02).
4. Unregister the push token.
5. Server side: session records invalidated. Short access-token lifetimes limit the window for
   already-issued tokens.

### Session management
- **Idle timeout:** re-authenticate after inactivity (common in health apps). For example, require
  biometric or PIN after 5 minutes in the background before showing records.
- **Absolute session lifetime:** the refresh token family expires after N days, which forces a
  full login.
- **Step-up authentication:** require recent authentication (`auth_time`, `acr`/`amr` claims, or
  `max_age`) for sensitive actions: viewing full records, changing the phone number, payments.
- **Device/session list:** let users see and revoke their sessions ("Logged in on Pixel 8, Cairo").
- **Account takeover signals:** new device + new country + password reset → notify the user.

---

## 4. Passkeys and Credential Manager

**Passkeys** replace passwords with **public-key credentials** (FIDO2/WebAuthn):
- The device generates a key pair **per site/app (relying party)**. The private key stays in
  secure hardware and syncs across the user's devices through Google Password Manager.
- Login: the server sends a **challenge**, the device signs it after user verification
  (fingerprint, face, screen lock), and the server verifies with the stored public key.
- **Phishing-resistant:** the credential is bound to your domain, so a fake site can't use it.
- **Nothing reusable leaks** from your server (only public keys are stored).

### Credential Manager (Jetpack)
A unified API for **passkeys, passwords and federated sign-in (Sign in with Google)** in one bottom
sheet:

```kotlin
val credentialManager = CredentialManager.create(context)

// Sign in
val request = GetCredentialRequest(listOf(
    GetPublicKeyCredentialOption(requestJson = serverChallengeJson),     // WebAuthn options from YOUR server
    GetPasswordOption(),                                                  // saved passwords (migration period)
    GetGoogleIdOption.Builder().setServerClientId(WEB_CLIENT_ID).build(), // Sign in with Google
))
val result = credentialManager.getCredential(activity, request)
when (val credential = result.credential) {
    is PublicKeyCredential -> api.finishPasskeyLogin(credential.authenticationResponseJson)   // server verifies signature
    is PasswordCredential -> api.passwordLogin(credential.id, credential.password)
    is CustomCredential -> if (credential.type == GoogleIdTokenCredential.TYPE_GOOGLE_ID_TOKEN_CREDENTIAL) { /* send ID token to server */ }
}

// Create a passkey (after the user is logged in)
val createResult = credentialManager.createCredential(activity, CreatePublicKeyCredentialRequest(registrationJsonFromServer))
api.finishPasskeyRegistration((createResult as CreatePublicKeyCredentialResponse).registrationResponseJson)
```

Requirements:
- A **Digital Asset Links** file on your domain (`/.well-known/assetlinks.json`) with the
  `delegate_permission/common.get_login_creds` relation, linking the app and the website (the same
  relying party ID).
- **The server does the cryptography** (WebAuthn libraries: `webauthn4j`, Yubico's
  `java-webauthn-server`, SimpleWebAuthn for Node).
- Keep a fallback (password or OTP) during migration, and encourage passkey creation after login.

---

## 5. Device binding and OTP

- **SMS OTP** is common in Egypt and the MENA region, but it's weak:
  - SIM swap, SS7 interception, phishing relays,
  - **SMS pumping fraud** (attackers trigger OTPs to premium numbers to make money from your SMS
    bill).

  Mitigations:
  - rate limits per phone, IP and device,
  - Play Integrity checks before sending,
  - CAPTCHA on abuse,
  - the **SMS Retriever API** / **SMS User Consent API** for autofill without READ_SMS permission.
- **Device binding:** generate a Keystore key pair on first login (with **key attestation**),
  register the public key with the server, and sign sensitive requests or refresh requests with
  it. A stolen refresh token alone is then useless on another device. This is a **sender-constrained
  token** pattern. **DPoP** (RFC 9449) standardizes proof-of-possession for OAuth.

---

## 6. Play Integrity API and app attestation

The **Play Integrity API** lets your **server** check that a request comes from:
- **your genuine app binary** (`appIntegrity`: recognized by Play, signed with your key),
- **a genuine Android device** (`deviceIntegrity`: `MEETS_DEVICE_INTEGRITY`, `MEETS_STRONG_INTEGRITY`
  (hardware-backed, recent security patch), or `MEETS_BASIC_INTEGRITY`),
- **a Play-licensed install** (`accountDetails`),
- plus optional signals (risky apps running, Play Protect status, recent device activity).

```kotlin
// Standard request (low latency; prepare once, request per action)
val provider = IntegrityManagerFactory.createStandard(context)
    .prepareIntegrityToken(PrepareIntegrityTokenRequest.builder().setCloudProjectNumber(PROJECT_NUMBER).build()).await()

val requestHash = sha256(bookingRequestBody)                         // binds the token to THIS request
val token = provider.request(StandardIntegrityTokenRequest.builder().setRequestHash(requestHash).build()).await().token()
api.book(body, integrityToken = token)                               // SERVER decrypts/verifies via Google API and decides
```

- **Decisions happen on the server.** The client just forwards the opaque token. Never trust a
  client-side "is valid" check.
- Use it for **abuse-prone actions**: signup, OTP sending, payments, high-value APIs. Not for
  every request (there are quotas and latency).
- **Respond in tiers:** allow, add friction (CAPTCHA, step-up auth), or block. Don't hard-block
  users on custom ROMs from viewing their own medical data without thinking about it carefully.
- On iOS, the equivalent is App Attest / DeviceCheck.

---

## Pitfalls

1. Trust-all TrustManagers or `proceed()` on SSL errors.
2. WebView-based OAuth login.
3. Client secrets in the app, implicit or password grants.
4. Missing `state` or PKCE.
5. PHI in JWT claims.
6. Refresh races causing rotation "reuse" logouts.
7. Logout that doesn't revoke on the server.
8. No idle timeout or step-up for sensitive data.
9. Passkey `assetlinks.json` misconfigured (passkeys silently unavailable).
10. Integrity verdicts checked on the client.

---

## Interview questions

1. Walk through a TLS 1.3 handshake. What does certificate validation check?
2. Why do mobile apps use Authorization Code + PKCE? What attack does PKCE stop?
3. Why use Custom Tabs instead of WebViews for login?
4. Access vs refresh vs ID tokens: where is each used and stored?
5. What's refresh token rotation, and how does reuse detection work?
6. What does a secure logout involve?
7. How do passkeys work, and why are they phishing-resistant?
8. What does Play Integrity verify? Where must verdicts be checked?
9. Why is SMS OTP weak, and how do you mitigate it?

---

## Exercises

1. **Sequence diagram.** Draw the full OAuth 2.0 + PKCE + OIDC flow for MedicaProf (including
   refresh, rotation and logout with revocation) as a sequence diagram.
2. **Passkey sample.** Implement passkey registration and sign-in in a sample app with Credential
   Manager against a small WebAuthn server (Ktor + webauthn4j, in Phase 11).
3. **Token review.** Review both apps' token storage, refresh (race-free?), logout (server
   revocation? local wipe?), and idle timeout. Write the gaps.
4. **NSC audit.** Check both apps' network security config: cleartext, user CAs in release,
   pinning, and any custom TrustManager in code or SDKs.
5. **Integrity spike.** Integrate Play Integrity (standard request) for the OTP-send endpoint in a
   sample, with server-side verification and tiered decisions.

---

## Resources (with what you'll learn there)

### Official documentation and standards
- **Network security configuration**: https://developer.android.com/privacy-and-security/security-config
  - Cleartext rules, trust anchors, debug overrides, and pin sets with expiration.
- **Security with network protocols (HTTPS and SSL)**: https://developer.android.com/privacy-and-security/security-ssl
  - Common TLS mistakes on Android (custom trust managers, hostname verification) and how to
    handle custom CAs safely.
- **RFC 8252: OAuth 2.0 for Native Apps**: https://www.rfc-editor.org/rfc/rfc8252
  - The best current practice: external user agents, redirect URI options (App Links), and PKCE.
- **RFC 7636: PKCE**: https://www.rfc-editor.org/rfc/rfc7636
  - The code verifier and challenge mechanism, and the threat it addresses.
- **OAuth 2.1 draft**: https://datatracker.ietf.org/doc/draft-ietf-oauth-v2-1/
  - Consolidated modern OAuth: what's removed and required.
- **OAuth 2.0 Security Best Current Practice (RFC 9700)**: https://www.rfc-editor.org/rfc/rfc9700
  - Attacks and countermeasures, including refresh token protection and sender-constraining.
- **RFC 9449: DPoP**: https://www.rfc-editor.org/rfc/rfc9449
  - Proof-of-possession tokens bound to a client key.
- **RFC 7009: Token Revocation**: https://www.rfc-editor.org/rfc/rfc7009
  - The revocation endpoint semantics.
- **OpenID Connect Core**: https://openid.net/specs/openid-connect-core-1_0.html
  - ID tokens, claims, nonce, and ID token validation rules.
- **AppAuth for Android**: https://github.com/openid/AppAuth-Android
  - Library usage, Custom Tabs, PKCE handling, and token refresh helpers.
- **Credential Manager**: https://developer.android.com/identity/sign-in/credential-manager
  - Passkeys, passwords, Sign in with Google, the Digital Asset Links setup, and server-side
    requirements.
- **Passkeys developer guide**: https://developers.google.com/identity/passkeys
  - Passkey concepts, UX guidelines, and server implementation guidance.
- **Play Integrity API**: https://developer.android.com/google/play/integrity
  - Standard vs classic requests, verdicts, server-side decryption and verification, and response
    strategies.
- **SMS Retriever API**: https://developers.google.com/identity/sms-retriever/overview
  - Automatic OTP verification without SMS permissions.

### Articles and books (search by exact title)
- **"OAuth 2.0 Simplified"**, Aaron Parecki (oauth.com, free online book)
  - Clear explanations of every flow, mobile and native app specifics, and PKCE.
- **"The Illustrated TLS 1.3 Connection"**: https://tls13.xargs.org/
  - Every byte of a real TLS 1.3 handshake, annotated. Amazing for understanding.
- **"Refresh Token Rotation"**, Auth0 docs/blog
  - How rotation and automatic reuse detection work, with diagrams.
- **"Passkeys: a complete guide for developers"**, passkeys.dev: https://passkeys.dev/
  - Community reference for WebAuthn and passkey implementation, device support, and UX patterns.
- **"SMS pumping fraud: what it is and how to stop it"**, Twilio blog
  - The fraud pattern and practical mitigations for OTP endpoints.
- **OAuth 2 in Action** (Justin Richer & Antonio Sanso, Manning)
  - Building OAuth clients, servers and resource servers, with the common vulnerabilities.

---

## Checklist

- [ ] I can explain TLS and configure NSC safely
- [ ] I can draw OAuth + PKCE + OIDC with rotation and logout
- [ ] I implemented a passkey sample
- [ ] I reviewed my apps' token and session handling
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
