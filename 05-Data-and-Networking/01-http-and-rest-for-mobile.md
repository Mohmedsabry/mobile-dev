# HTTP and REST APIs from the Client Side

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** Phase 1 coroutines

## Why it matters

Almost every feature in MedicaProf is an HTTP call. Bugs that look like "the app is slow",
"the app logged me out randomly", "the booking happened twice" or "images load forever" are often
HTTP-level problems:
- missing caching,
- token refresh races,
- non-idempotent retries,
- no timeouts.

Mobile clients also face conditions backend developers rarely think about: flaky networks,
captive portals, slow 3G, and the app being killed mid-request.

---

## 1. HTTP versions

| | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transport | TCP | TCP | **QUIC over UDP** |
| Requests per connection | one at a time (head-of-line blocking) | **multiplexed** streams on one connection | multiplexed, no TCP HOL blocking |
| Headers | plain text, repeated | **HPACK** compressed | QPACK compressed |
| Handshake | TCP + TLS (2–3 RTT) | same | **1 RTT, 0-RTT on resumption** |
| Network change (Wi-Fi → 4G) | connection dies | connection dies | **connection migration** survives |

- OkHttp supports HTTP/2 automatically when the server does (via TLS ALPN). HTTP/3 needs Cronet or
  OkHttp extensions.
- On mobile, HTTP/2 multiplexing means **one connection** for many parallel requests, so firing 10
  small requests in parallel is fine. HTTP/3's connection migration is ideal for moving users.

### What happens in a request (know this for interviews)
1. **DNS** lookup (cached by OS/OkHttp).
2. **TCP** handshake (or QUIC).
3. **TLS** handshake: certificate validation, key exchange (TLS 1.3: 1 RTT).
4. The request is sent: method, path, headers, body.
5. The server processes it and responds: status, headers, body (maybe compressed and chunked).
6. The connection is **kept alive** in OkHttp's pool for reuse (which saves steps 1–3 next time).

On a 300ms-RTT mobile network, a cold request can take more than 1s before the server even sees
it. **Connection reuse matters**, which is why you should have one shared `OkHttpClient`.

---

## 2. Methods, safety and idempotency

| Method | Purpose | Safe (no side effects) | Idempotent (repeat = same effect) | Body |
|---|---|---|---|---|
| GET | read | ✅ | ✅ | no |
| HEAD | headers only | ✅ | ✅ | no |
| POST | create / action | ❌ | ❌ | yes |
| PUT | replace whole resource | ❌ | ✅ | yes |
| PATCH | partial update | ❌ | ❌ (can be made idempotent) | yes |
| DELETE | remove | ❌ | ✅ | optional |
| OPTIONS | capabilities (CORS) | ✅ | ✅ | no |

**Why it matters on mobile:**
- If a request times out, did the server process it? You don't know.
- Retrying a GET/PUT/DELETE is safe. **Retrying a POST** ("book appointment", "pay") can create
  duplicates, unless the API supports **idempotency keys**:

```http
POST /appointments
Idempotency-Key: 6f1c3e8a-2b7d-4c1e-9a55-0d8f2f4b7c11
Content-Type: application/json

{"doctorId":"d_42","slotId":"s_9001"}
```

The server stores the result per key, so a retry with the same key returns the same result
without booking twice. Generate the key **once per user action**, not once per attempt.

---

## 3. Status codes you must handle

| Code | Meaning | Client action |
|---|---|---|
| 200 OK / 201 Created / 204 No Content | success | 204 has **no body**. Don't parse it |
| 304 Not Modified | cached version is valid | use cache (OkHttp handles it) |
| 400 Bad Request | invalid input | show validation errors from the body |
| 401 Unauthorized | not authenticated / token expired | refresh token, retry once. If that fails → logout |
| 403 Forbidden | authenticated but not allowed | show "no permission". **Don't** refresh |
| 404 Not Found | resource doesn't exist | show "not found" / remove from local cache |
| 408 / 504 | timeout | retry with backoff |
| 409 Conflict | state conflict (slot taken, version mismatch) | domain error, conflict resolution |
| 412 Precondition Failed | `If-Match` failed | refetch + merge |
| 422 Unprocessable Content | semantic validation error | field errors |
| 429 Too Many Requests | rate limited | respect `Retry-After`, back off |
| 500 / 502 / 503 | server problems | retry idempotent requests with backoff. 503 may include `Retry-After` |

---

## 4. Headers that matter

### Authentication
- `Authorization: Bearer <access_token>`: short-lived JWT or opaque token. The refresh token is
  stored securely and used only against the token endpoint (Phase 8).
- **Never** put tokens in URLs (they get logged by proxies and servers).

### Caching

```http
Cache-Control: max-age=300, private          # fresh for 5 min, only for this user's cache
ETag: "a1b2c3"                                # version identifier
Last-Modified: Wed, 18 Dec 2026 10:00:00 GMT
```

The next request is **conditional**:

```http
GET /doctors/42
If-None-Match: "a1b2c3"
→ 304 Not Modified (no body: saves bandwidth)
```

- `no-cache` means "revalidate before using" (not "don't cache"). `no-store` means "never store"
  (use it for sensitive medical data!).
- OkHttp implements HTTP caching if you give it a `Cache(dir, size)`.

### Content
- `Content-Type: application/json; charset=utf-8`, `Accept: application/json`.
- `Accept-Encoding: gzip` is added by OkHttp automatically, which also decompresses transparently.
  JSON compresses 70–90%.
- `Accept-Language: ar-EG` lets the server localize error messages and content.

### Observability
- `X-Request-Id` / `traceparent` (W3C Trace Context): a unique ID per request to correlate client
  logs with server logs. Very valuable when users report bugs.
- `User-Agent: MedicaProfPro/3.2.1 (Android 15; Pixel 8)`: lets the backend find version-specific
  issues.

---

## 5. REST conventions

- **Resources are nouns, plural:** `/clinics`, `/clinics/{id}`, `/clinics/{id}/appointments`.
- **Methods are verbs:** `POST /clinics` creates, `PATCH /clinics/{id}` updates.
- **Actions that don't fit CRUD:** `POST /appointments/{id}/cancel` (pragmatic), or model them as
  a resource (`POST /cancellations`).
- **Filtering, sorting:** `GET /doctors?specialty=cardiology&sort=-rating`.
- **Consistent casing** (`snake_case` or `camelCase`) and **ISO-8601 dates in UTC**
  (`2026-12-19T08:30:00Z`).
- **HATEOAS** (links in responses) is the REST purist's ideal and rarely used in mobile APIs.

### Pagination styles

| Style | Request | Pros | Cons |
|---|---|---|---|
| **Offset/limit** | `?offset=40&limit=20` | simple, jump to page N | items shift when data changes (duplicates/skips). Slow for deep offsets in SQL |
| **Page number** | `?page=3&size=20` | same as offset | same |
| **Cursor / keyset** | `?after=eyJpZCI6MTIzfQ&limit=20` | stable under inserts, fast (indexed `WHERE id > x`) | no random page access |

Use **cursor pagination for feeds, chat and anything that changes often**. The response includes
`next_cursor` (null at the end).

### Versioning
- URL (`/v2/appointments`), header (`Accept: application/vnd.medicaprof.v2+json`), or query.
  URL versioning is the most common for mobile.
- **Mobile reality:** old app versions live for **years**. The backend must keep old versions
  working, or the app needs a **forced update** mechanism (minimum supported version check at
  startup, Play In-App Updates).
- **Tolerant reader:** the client ignores unknown JSON fields (`ignoreUnknownKeys = true`) and
  handles unknown enum values (`Unknown` fallback), so the server can add things without breaking
  old apps.

### Alternatives you should know
- **GraphQL:** the client asks for exactly the fields it needs. One endpoint, typed schema
  (Apollo Kotlin). Avoids over/under-fetching. Caching is harder.
- **gRPC:** Protobuf over HTTP/2, strongly typed, efficient, streaming. Used for service-to-service
  traffic and some mobile apps.
- **BFF (Backend for Frontend):** an API layer tailored to the mobile app's screens, which reduces
  round trips (Phase 11).

---

## 6. Error contracts: RFC 9457 Problem Details

A standard JSON error format (it replaced RFC 7807):

```http
HTTP/1.1 409 Conflict
Content-Type: application/problem+json

{
  "type": "https://api.medicaprof.com/problems/slot-taken",
  "title": "Slot no longer available",
  "status": 409,
  "detail": "The 10:30 slot with Dr. Sara was booked by another patient.",
  "instance": "/appointments/requests/8812",
  "code": "SLOT_TAKEN",
  "alternatives": ["s_9002", "s_9003"]
}
```

In the app, map them to typed errors (Phase 4, file 04):

```kotlin
@Serializable data class ProblemDetails(val type: String? = null, val title: String? = null,
    val status: Int? = null, val detail: String? = null, val code: String? = null)

fun HttpException.toDataError(json: Json): DataError {
    val problem = response()?.errorBody()?.string()?.let { runCatching { json.decodeFromString<ProblemDetails>(it) }.getOrNull() }
    return when (code()) {
        401 -> DataError.Network.Unauthorized
        409 -> DataError.Network.Api(problem?.code ?: "CONFLICT", problem?.detail)
        in 500..599 -> DataError.Network.Server(code())
        else -> DataError.Network.Api(problem?.code ?: "HTTP_${code()}", problem?.detail)
    }
}
```

- Show **localized** messages based on `code`. Use the server's `detail` only as a fallback (or
  when the server localizes via `Accept-Language`).
- Log `instance`/request ID to help support find the request.

---

## 7. Timeouts, retries and backoff

### Timeouts (OkHttp defaults: connect 10s, read 10s, write 10s, call: none)

```kotlin
OkHttpClient.Builder()
    .connectTimeout(15, TimeUnit.SECONDS)
    .readTimeout(30, TimeUnit.SECONDS)
    .callTimeout(60, TimeUnit.SECONDS)      // whole call including retries and redirects
    .build()
```

Uploads need longer write timeouts. Use per-call overrides with `client.newBuilder()` (which
shares the pool).

### Retries with exponential backoff and jitter

```kotlin
suspend fun <T> retryWithBackoff(
    maxAttempts: Int = 4,
    baseDelay: Duration = 500.milliseconds,
    maxDelay: Duration = 10.seconds,
    random: Random = Random.Default,
    shouldRetry: (Throwable) -> Boolean = { it is IOException || (it is HttpException && it.code() in setOf(408, 429, 500, 502, 503, 504)) },
    block: suspend () -> T,
): T {
    var attempt = 0
    while (true) {
        try { return block() }
        catch (e: CancellationException) { throw e }
        catch (e: Throwable) {
            attempt++
            if (attempt >= maxAttempts || !shouldRetry(e)) throw e
            val exp = (baseDelay * 2.0.pow(attempt - 1)).coerceAtMost(maxDelay)
            delay(random.nextLong(exp.inWholeMilliseconds + 1).milliseconds)   // "full jitter"
        }
    }
}
```

- **Exponential:** 0.5s, 1s, 2s, 4s… gives an overloaded server room to recover.
- **Jitter:** randomizes delays so thousands of clients don't retry in sync (the "thundering
  herd" after an outage). AWS's article shows "full jitter" works best.
- Respect **`Retry-After`** on 429/503.
- **Only retry idempotent requests**, or POSTs with idempotency keys.
- **Don't retry 4xx** (except 408/429). They won't succeed.
- Use a **circuit breaker** for repeated failures: stop calling for a while.
- Pass `Random` and use `runTest` virtual time, so delays are testable (Phase 6).

---

## 8. Inspecting traffic

| Tool | Use |
|---|---|
| **HttpLoggingInterceptor** (OkHttp) | logs requests/responses in Logcat. **`Level.BODY` only in debug** and **redact** `Authorization` (`redactHeader("Authorization")`) |
| **Android Studio Network Inspector** | timeline of requests in the running debug app, with bodies |
| **Chucker** | in-app HTTP inspector with a notification. Great for QA builds |
| **Charles / Proxyman / HTTP Toolkit / mitmproxy** | a proxy on your computer: see, modify, throttle, and replay traffic. Needs a user CA installed + `network_security_config` trusting user CAs **in debug only** |
| **curl / HTTPie / Bruno / Postman** | reproduce and explore API calls outside the app |

```xml
<!-- res/xml/network_security_config.xml (debug source set only!) -->
<network-security-config>
    <debug-overrides>
        <trust-anchors><certificates src="user" /></trust-anchors>
    </debug-overrides>
</network-security-config>
```

---

## Pitfalls

1. A new `OkHttpClient` per request (no connection reuse, wasted threads and memory).
2. Retrying non-idempotent POSTs without idempotency keys.
3. Refreshing the token on 403, or looping refreshes on 401.
4. Logging bodies and tokens in release builds.
5. Treating a 204 or empty body as an error (or parsing it).
6. Offset pagination for live feeds (duplicates and skips).
7. Assuming the server returns all enum values the app knows.
8. Local times without zone in the API.
9. No forced-update path for breaking backend changes.
10. `Cache-Control` ignored for sensitive data (no `no-store`).

---

## Interview questions

1. What happens when the app makes an HTTPS request? List every step.
2. HTTP/1.1 vs 2 vs 3: what improves for mobile?
3. Which HTTP methods are idempotent? How do idempotency keys work?
4. 401 vs 403: how does the client react to each?
5. How does HTTP caching with ETags work?
6. Offset vs cursor pagination?
7. How do you version APIs for mobile clients that never update?
8. Why add jitter to exponential backoff?
9. What's RFC 9457?
10. How would you debug "the app is slow on hospital Wi-Fi"?

---

## Exercises

1. **Traffic capture.** Proxy MedicaProf debug traffic with HTTP Toolkit or Charles. Document five
   endpoints (request, response, error shapes, caching headers).
2. **Error mapping.** Implement `HttpException.toDataError()` with Problem Details parsing and
   unit-test 401/403/409/422/500/malformed bodies.
3. **Backoff.** Implement `retryWithBackoff` and unit-test the delays with `runTest` and a seeded
   `Random`.
4. **Caching.** Add an OkHttp `Cache` and check whether the doctors list endpoint returns
   `Cache-Control`/`ETag`. If not, write a note for the backend team.
5. **Idempotency.** Check whether the booking endpoint is safe to retry. If not, propose an
   idempotency-key design.

---

## Resources (with what you'll learn there)

### Official documentation and standards
- **MDN: HTTP overview**: https://developer.mozilla.org/en-US/docs/Web/HTTP
  - The clearest reference for methods, status codes, headers, caching, cookies, and CORS.
  - Each header has its own page.
- **MDN: HTTP caching**: https://developer.mozilla.org/en-US/docs/Web/HTTP/Caching
  - Freshness, validation (ETag, Last-Modified), `Cache-Control` directives, and the
    no-cache/no-store confusion.
- **RFC 9110: HTTP Semantics**: https://www.rfc-editor.org/rfc/rfc9110
  - The authoritative definition of methods, safety, idempotency and status codes. Skim sections 9
    and 15.
- **RFC 9457: Problem Details for HTTP APIs**: https://www.rfc-editor.org/rfc/rfc9457
  - The standard error format: fields, extension members, and media type.
- **IETF draft: The Idempotency-Key HTTP Header**: https://datatracker.ietf.org/doc/draft-ietf-httpapi-idempotency-key-header/
  - Standardizing idempotency keys: semantics, expiry, and error responses.
- **Android: Connect to the network**: https://developer.android.com/develop/connectivity/network-ops/connecting
  - Network operations on Android, threading, and checking connectivity.
- **Network security configuration**: https://developer.android.com/privacy-and-security/security-config
  - Trusting user CAs in debug, cleartext rules, and pinning configuration.
- **Android Studio Network Inspector**: https://developer.android.com/studio/debug/network-profiler
  - Inspecting requests and responses in debug builds.

### Articles and books (search by exact title)
- **"Exponential Backoff And Jitter"**, Marc Brooker, AWS Architecture Blog
  - A simulation comparing no jitter, full jitter, equal jitter and decorrelated jitter. Full
    jitter wins.
- **"Designing robust and predictable APIs with idempotency"**, Stripe engineering blog
  - How Stripe implements idempotency keys, and the client retry rules.
- **"High Performance Browser Networking"**, Ilya Grigorik (free online: https://hpbn.co)
  - TCP, TLS, HTTP/2 and mobile networks (radio states, latency) in depth. Chapters on mobile
    networks are gold for app developers.
- **"Microsoft REST API Guidelines"**: https://github.com/microsoft/api-guidelines
  - A detailed, real-world REST style guide: naming, errors, pagination, versioning, long-running
    operations.
- **"Google API Design Guide"**: https://cloud.google.com/apis/design
  - Resource-oriented design, standard methods, errors, and naming conventions.
- **"Zalando RESTful API Guidelines"**: https://opensource.zalando.com/restful-api-guidelines/
  - Another excellent guideline set, with strong sections on compatibility and Problem Details.

---

## Checklist

- [ ] I can explain a full HTTPS request lifecycle
- [ ] I documented my app's endpoints and error shapes
- [ ] I implemented typed error mapping and backoff with tests
- [ ] I know which requests are safe to retry
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
