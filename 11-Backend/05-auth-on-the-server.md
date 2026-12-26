# Authentication and Authorization on the Server

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 8 file 03 (auth from the client side), file 02 (Ktor)

## Why it matters

The app side of auth (secure token storage, refresh interceptors) was Phase 8. Here you build the
**server side**, where the real security decisions happen:
- How are passwords stored?
- What's inside a token?
- What happens when a refresh token is stolen?
- Can a patient read another patient's record?
- Who looked at this medical file?

For medical data, mistakes here are **legal and ethical incidents**, not just bugs.

---

## 1. Authentication basics

### Password storage
- **Never store passwords**, not even encrypted. Store a **slow, salted hash**:
  - **Argon2id** (recommended: memory-hard, so it resists GPU attacks). OWASP: m=19 MiB, t=2,
    p=1 as a minimum, or tune to about 250–500 ms on your servers.
  - **bcrypt** (cost ≥ 10–12; input limited to 72 bytes) and **scrypt** are also acceptable.
  - **Never** use MD5, SHA-1, or plain SHA-256 for passwords (too fast: billions of guesses per
    second).
- A **salt** (unique per password, stored with the hash) defeats rainbow tables. A **pepper** (a
  secret key held outside the DB) adds protection if only the DB leaks.

```kotlin
// Using Password4j / Spring Security Crypto / Bouncy Castle (Argon2)
val encoder = Argon2PasswordEncoder(16, 32, 1, 19_456, 2)     // salt, hash length, parallelism, memory KiB, iterations
val hash = encoder.encode(rawPassword)                          // "$argon2id$v=19$m=19456,t=2,p=1$<salt>$<hash>"
val ok = encoder.matches(attempt, hash)                         // constant-time comparison inside
```

- Upgrade hashes transparently on login when parameters change (rehash if outdated).
- **Login hardening:**
  - rate limit per account and IP,
  - generic error messages ("invalid email or password": no user enumeration),
  - breached-password checks (the HIBP k-anonymity API),
  - MFA for doctors and admins.

### Phone/OTP login (common in Egypt and the MENA region)
- Generate a random 6-digit code, **store only its hash** with an expiry (5 min) and an attempt
  counter (max 5).
- **Rate limit sending** (SMS pumping fraud costs real money): per phone, per IP, per device, with
  CAPTCHA/App Check on suspicious traffic.
- Consider Firebase Phone Auth or a provider such as Twilio Verify instead of building it
  yourself.

### Sessions vs tokens
| | Server sessions (cookie with session ID) | Self-contained tokens (JWT) |
|---|---|---|
| State | stored server-side (DB/Redis) | in the token (signed claims) |
| Revocation | instant (delete the session) | hard until expiry → keep access tokens **short-lived** |
| Scaling | needs a shared session store | any instance can verify with the key |
| Mobile fit | possible, but cookies are awkward in native apps | **natural** (`Authorization: Bearer`) |
| Web fit | **best for browsers** (HttpOnly, Secure, SameSite cookies) | storing JWTs in localStorage is XSS-exposed |

**The common mobile design:** a short-lived **JWT access token** (5–15 min) + a long-lived
**opaque refresh token** (random, stored hashed in the DB, rotated). You get stateless verification
for most requests and revocation via refresh tokens.

---

## 2. JWT in depth

```
eyJhbGciOiJFUzI1NiIsImtpZCI6ImtleS0yMDI2LTEyIn0 . eyJzdWIiOiJ1XzEyMyIsInJvbGUiOiJwYXRpZW50Ii… . MEUCIQ…
          header (base64url JSON)                              payload (claims)                       signature
```

```json
// header
{ "alg": "ES256", "kid": "key-2026-12", "typ": "JWT" }
// payload
{
  "iss": "https://api.medicalab.dev",      // issuer — verify
  "aud": "medicalab-app",                  // audience — verify (prevents token reuse across services)
  "sub": "u_123",                          // subject = user ID
  "role": "patient",
  "iat": 1797840000, "exp": 1797840900,    // issued at, expires (15 min)
  "jti": "a8f3…",                          // unique ID (for denylists if needed)
  "sid": "sess_77"                         // session/device ID → ties to refresh token family
}
```

- **Signed, not encrypted.** Anyone can read the payload, so **never put sensitive data** in it
  (no diagnoses, no national ID). JWE exists for encryption, but it's rarely needed.
- **Algorithms:**
  - **HS256** (a shared secret: every verifier can also mint tokens; OK for a single service),
  - **RS256/ES256/EdDSA** (asymmetric: the auth server signs with a private key, and services
    verify with a public key published at a **JWKS** endpoint `/.well-known/jwks.json`).
  - **Key rotation:** publish new keys by `kid`, sign with the new one, and keep the old one in
    the JWKS until its tokens expire.
- **Validation checklist** (libraries do it if configured):
  1. the signature with an **allowlisted algorithm** (reject `alg: none`; never let the token
     choose the algorithm and key type: the classic algorithm-confusion attack),
  2. `exp` / `nbf` with small leeway,
  3. `iss` and `aud`,
  4. required claims present.
- **Why short-lived?** A stolen JWT works until `exp`. There's no central check. Fifteen minutes
  limits the damage. For instant revocation (a fired doctor, a stolen phone), check a
  **denylist** of `jti`/`sid` in Redis on sensitive endpoints, or keep a per-user "tokens valid
  after" timestamp.

---

## 3. Refresh token rotation and reuse detection

```
Login → access token (15 min) + refresh token RT1 (random 256-bit, 30–60 days)
DB: refresh_tokens(id, user_id, family_id, token_hash, expires_at, used_at, revoked_at, device_info)

Refresh with RT1 → server marks RT1 used, issues access2 + RT2 (same family) → app replaces both
Refresh with RT2 → RT3 …

Attacker steals RT2 and uses it first → gets RT3a. Legit app later uses RT2 (already used!)
→ REUSE DETECTED → revoke the whole family (RT3a dies too) → both must log in again; alert/log
```

```kotlin
suspend fun refresh(presented: String, device: DeviceInfo): TokenPair = db.tx {
    val hash = sha256(presented)                                          // store only hashes of refresh tokens
    val token = refreshTokens.findByHash(hash) ?: throw Unauthorized()
    when {
        token.revokedAt != null || token.expiresAt < clock.instant() -> throw Unauthorized()
        token.usedAt != null -> {                                         // reuse → theft signal
            refreshTokens.revokeFamily(token.familyId)
            audit.log(SecurityEvent.RefreshReuse(token.userId, token.familyId, device))
            throw Unauthorized()
        }
    }
    refreshTokens.markUsed(token.id, clock.instant())
    val newRefresh = secureRandomToken()
    refreshTokens.insert(token.userId, token.familyId, sha256(newRefresh), expiresAt = clock.instant() + 60.days)
    TokenPair(access = jwt.issue(token.userId, sessionId = token.familyId), refresh = newRefresh)
}
```

- **Grace window:** mobile apps sometimes send two refreshes concurrently (two parallel 401s) or
  lose the response. Either:
  - **serialize refresh on the client** (Phase 8: one `Mutex` in the authenticator), and/or
  - allow the just-used token for a few seconds and return the same new pair (idempotent
    refresh).
- **Logout:** revoke the family (this device). "Log out of all devices" revokes all families.
  Show active sessions (device, last used) in settings. It's good practice for medical apps.
- **Password change or account compromise:** revoke all families and bump "tokens valid after".

---

## 4. OAuth 2.0 and OpenID Connect: build or buy?

### Concepts
- **OAuth 2.0** is **delegated authorization** (an app gets an access token to call an API on the
  user's behalf).
- **OIDC** adds **authentication** on top: an **ID token** (a JWT about the user), a `userinfo`
  endpoint, and discovery (`/.well-known/openid-configuration`).
- **For mobile:** use the **Authorization Code flow + PKCE** through the system browser
  (**AppAuth** library, Custom Tabs), never an embedded WebView (RFC 8252 "OAuth for Native
  Apps"). The implicit flow and the password grant are deprecated (OAuth 2.1).
- **Social login:** "Sign in with Google" via **Credential Manager** on Android (returns a Google
  ID token). The server **verifies it** (signature via Google's JWKS, `aud` = your client ID,
  `iss`, `exp`), then finds or creates the user and issues **your own** tokens.

### Options
| Option | Pros | Cons |
|---|---|---|
| **Keycloak** (open source, self-hosted) | full OIDC, MFA, social login, admin UI, free | you operate it (upgrades, HA, DB) |
| **Auth0 / Okta, Azure AD B2C / Entra External ID, AWS Cognito** | managed, compliant, feature-rich | cost per MAU, vendor lock-in, data residency questions |
| **Firebase Authentication / Identity Platform** | easiest for mobile (phone OTP, Google, email), generous free tier | less control, Google-centric. Verify Firebase ID tokens on your server (Admin SDK) |
| **Supabase Auth, Clerk, others** | developer-friendly | younger platforms |
| **Build your own** | full control, no per-user cost | **you own every security detail** (hashing, OTP abuse, MFA, recovery, rotation, audits) |

**Recommendation:**
- For a learning project, build it once to understand it (exercise 1).
- For a real medical product, prefer a **proven identity provider**, then do **authorization**
  yourself, because it's domain-specific.
- Check **data residency** and compliance needs (patient data laws in Egypt, GDPR for EU users,
  HIPAA if serving the US).

---

## 5. Authorization models

### RBAC (role-based)
`patient`, `doctor`, `receptionist`, `clinic_admin`, `platform_admin`. Roles grant permissions:
`appointment:create`, `record:read`, `clinic:manage`. It's simple and coarse.

### ABAC / resource-based (needed for medical data)
Decisions depend on **attributes of the user, resource and context**:
- "A **patient** can read a medical record **if** `record.patientId == user.id`."
- "A **doctor** can read a record **if** they have an appointment with that patient (past 12
  months or upcoming), **or** the patient explicitly shared it with them."
- "A **receptionist** can see appointment times and names at **their clinic**, but **not**
  clinical notes."
- "Anyone accessing outside these rules gets a **break-glass** emergency override: allowed but
  flagged, justified, and reviewed."

```kotlin
sealed interface Actor { val id: UUID
    data class Patient(override val id: UUID) : Actor
    data class Doctor(override val id: UUID, val clinicIds: Set<UUID>) : Actor
    data class Receptionist(override val id: UUID, val clinicId: UUID) : Actor
    data class Admin(override val id: UUID) : Actor
}

class RecordPolicy(private val relationships: CareRelationshipRepository, private val shares: ShareRepository) {
    suspend fun canRead(actor: Actor, record: MedicalRecord): Decision = when (actor) {
        is Actor.Patient -> if (record.patientId == actor.id) Allow else Deny("not owner")
        is Actor.Doctor -> when {
            relationships.hasActiveCare(actor.id, record.patientId) -> Allow
            shares.isSharedWith(record.id, actor.id) -> Allow
            else -> Deny("no care relationship")
        }
        is Actor.Receptionist -> Deny("clinical data not permitted")
        is Actor.Admin -> Deny("admins use break-glass flow")
    }
}

// In the route/service — check EVERY access, server-side
val record = records.get(id) ?: throw NotFoundException()
when (val d = policy.canRead(actor, record)) {
    Allow -> { audit.recordRead(actor, record, call.callId); call.respond(record.toDto()) }
    is Deny -> throw NotFoundException()        // 404 instead of 403 avoids confirming existence (choose consistently)
}
```

- **The #1 API vulnerability (OWASP API1: BOLA / IDOR):** endpoints like
  `GET /records/{id}` that check **authentication but not ownership**. Every handler that takes an
  ID must authorize access to **that object**.
- **Query scoping:** list endpoints filter by the actor
  (`WHERE patient_id = :actorId`). Never filter by a client-supplied `patientId` without checking
  it.
- **Hiding UI is not authorization.** The app hides buttons for usability, and the server
  enforces.
- **Policy engines** for complex systems: **OPA (Open Policy Agent)** with Rego, **Cedar** (AWS),
  **OpenFGA / SpiceDB** (Zanzibar-style relationship-based access control: "doctor X is in care
  team of patient Y").

---

## 6. Audit logs for medical data access

**Requirements** (shaped by HIPAA, GDPR, and medical record regulations):
- **Who** (actor ID, role, on behalf of whom),
- **what** (resource type and ID, action: read/create/update/delete/export/print),
- **when** (UTC timestamp),
- **where** (IP, device, app version, request ID),
- **why** (purpose: treatment, break-glass justification),
- **outcome** (allowed/denied).

```sql
CREATE TABLE audit.access_log (
  id            BIGSERIAL PRIMARY KEY,
  occurred_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  actor_id      UUID NOT NULL,
  actor_role    TEXT NOT NULL,
  action        TEXT NOT NULL,              -- 'record.read', 'record.update', 'record.export'
  resource_type TEXT NOT NULL,
  resource_id   UUID NOT NULL,
  patient_id    UUID,                       -- whose data — enables "who viewed my data" reports
  outcome       TEXT NOT NULL,              -- 'allowed' | 'denied' | 'break_glass'
  reason        TEXT,
  request_id    TEXT,
  ip            INET,
  user_agent    TEXT
);
-- The app role may INSERT only (no UPDATE/DELETE) → append-only
REVOKE UPDATE, DELETE ON audit.access_log FROM medicalab_app;
```

- **Append-only and tamper-evident:**
  - restrict permissions,
  - ship to separate storage (a log pipeline → write-once object storage with retention lock),
  - optionally hash-chain entries (each row includes the hash of the previous one).
- **Don't put medical content in audit logs.** Log IDs, not diagnoses.
- **Use it:**
  - patient-facing "who accessed my record" screens (a trust feature),
  - alerts on anomalies (a receptionist exporting 500 records, a doctor viewing a celebrity's
    record),
  - retention per regulation (often 6+ years).
- Write the audit entry in the **same transaction** as the data access when possible, or use the
  outbox (file 06) so it can't be silently lost.

---

## Pitfalls

1. Fast hashes (SHA-256) for passwords. Distinguishable "user not found" errors.
2. Sensitive data in JWT payloads. Long-lived access tokens. Accepting `alg: none` or
   confused algorithms.
3. Refresh tokens stored in plaintext, not rotated, with no reuse detection.
4. **BOLA/IDOR:** checking authentication but not object ownership.
5. Authorization only in the app UI.
6. OTP endpoints without rate limits (SMS pumping).
7. Audit logs that are mutable, incomplete, or full of PHI.
8. Building your own identity system for production without the expertise to run it.

---

## Interview questions

1. How should passwords be stored? Why Argon2/bcrypt instead of SHA-256?
2. Sessions vs JWT: trade-offs for mobile and web?
3. What does a JWT contain? How do you validate it? Why is it short-lived?
4. Explain refresh token rotation and reuse detection.
5. Why must mobile apps use Authorization Code + PKCE with the system browser?
6. How do you verify a Google ID token on your server?
7. RBAC vs ABAC: model "doctors can read records of their patients".
8. What is BOLA/IDOR, and how do you prevent it systematically?
9. What should a medical audit log contain, and how do you make it tamper-evident?

---

## Exercises

1. **Auth in Ktor.**
   - Register/login with Argon2id.
   - ES256 access tokens with a JWKS endpoint.
   - Opaque refresh tokens with rotation, reuse detection, and a grace window.
   - Logout and "log out of all devices".
   - Tests for each case, including the stolen-token scenario.
2. **Authorization.**
   - Implement `RecordPolicy` (patient owns, doctor with a care relationship, receptionist with no
     clinical access).
   - Write tests proving a patient can't read another patient's record **by ID, by list filter,
     or by search**.
3. **Audit log.**
   - Log every medical-record read and write (allowed and denied) in an append-only table.
   - Build `GET /v1/me/access-log` for patients.
4. **Provider comparison.** Integrate Firebase Auth (phone OTP) or Keycloak as an alternative
   login. Verify its tokens server-side, map them to your users, and write a one-page build-vs-buy
   note.

---

## Resources (with what you'll learn there)

### Official documentation and standards
- **OWASP Password Storage Cheat Sheet**: https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html
  - Argon2id/scrypt/bcrypt parameters, salting, peppering, and upgrading legacy hashes.
- **OWASP Authentication Cheat Sheet**: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html and **Session Management**: https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html
  - Login flows, error messages, MFA, and session lifecycle.
- **OWASP JSON Web Token Cheat Sheet**: https://cheatsheetseries.owasp.org/cheatsheets/JSON_Web_Token_for_Java_Cheat_Sheet.html
  - JWT pitfalls (`none`, algorithm confusion, token sidejacking) and mitigations.
- **OWASP API Security Top 10 (2023)**: https://owasp.org/API-Security/
  - API1 BOLA, API2 broken authentication, API5 broken function-level authorization, with
    examples.
- **RFC 8725 JWT Best Current Practices**: https://www.rfc-editor.org/rfc/rfc8725 and **RFC 9700 OAuth 2.0 Security BCP**: https://www.rfc-editor.org/rfc/rfc9700
  - How to use JWTs safely, and current OAuth security requirements (PKCE everywhere, refresh
    token rotation or sender-constraining).
- **RFC 8252 OAuth 2.0 for Native Apps**: https://www.rfc-editor.org/rfc/rfc8252
  - Why mobile apps use the system browser, redirect URI types, and PKCE.
- **OpenID Connect Core**: https://openid.net/specs/openid-connect-core-1_0.html
  - ID tokens, claims, flows, and discovery.
- **Keycloak docs**: https://www.keycloak.org/documentation and **Firebase Admin: verify ID tokens**: https://firebase.google.com/docs/auth/admin/verify-id-tokens
  - Realms, clients, roles, and token settings; server-side verification of Firebase tokens.
- **Google: Verify the Google ID token on your server**: https://developers.google.com/identity/gsi/web/guides/verify-google-id-token
  - Required checks (signature, `aud`, `iss`, `exp`) and libraries.

### Books
- **OAuth 2 in Action** (Justin Richer, Antonio Sanso)
  - How OAuth works by building clients, servers and resource servers. Includes common
    vulnerabilities.
- **API Security in Action** (Neil Madden, Manning)
  - Authentication, tokens (JWT, macaroons), OAuth, capability-based security, and audit logging,
    with code.
- **Solving Identity Management in Modern Applications** (Yvonne Wilson, Abhishek Hingnikar)
  - Identity concepts end to end: provisioning, SSO, OIDC, sessions, and logout.

### Articles (search by exact title)
- **"Refresh Token Rotation"** and **"What Are Refresh Tokens and How to Use Them Securely"**, Auth0 blog
  - Rotation, automatic reuse detection, and family revocation explained with diagrams.
- **"Stop using JWT for sessions"**, Sven Slootweg (joepie91, 2016) and the follow-up flowchart
  - A strong critique of JWTs for browser sessions: understand the counter-arguments.
- **"Zanzibar: Google's Consistent, Global Authorization System"** (USENIX ATC 2019 paper)
  - Relationship-based access control at scale. It inspired OpenFGA and SpiceDB.
- **"Critical vulnerabilities in JSON Web Token libraries"**, Tim McLean (Auth0 blog, 2015)
  - The original `alg: none` and RS/HS confusion attacks.
- **"Have I Been Pwned: Pwned Passwords API"**: https://haveibeenpwned.com/API/v3#PwnedPasswords
  - A k-anonymity range API to block breached passwords without sending them.

---

## Checklist

- [ ] I implemented secure password hashing and login hardening
- [ ] I issue short-lived JWTs with rotation-protected refresh tokens
- [ ] I can explain OAuth/OIDC with PKCE and when to use a provider
- [ ] Object-level authorization is enforced and tested
- [ ] Medical data access is audit-logged, append-only

## My notes

_Write your 5-line summary here after finishing the file._
