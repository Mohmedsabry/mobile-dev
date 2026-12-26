# OkHttp, Retrofit and Ktor Client in Depth

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** file 01, Phase 4 file 05 (DI)

## Why it matters

OkHttp + Retrofit power networking in almost every Android app, including yours. Knowing how they
work internally lets you:
- fix token refresh races (the "random logout" bug),
- add caching and observability,
- pin certificates safely,
- parse messy JSON robustly.

Ktor Client is the multiplatform alternative you'll need for KMP (Phase 14).

---

## 1. OkHttp architecture

```
Call ──► [Application interceptors] ──► RetryAndFollowUp ──► Bridge ──► Cache ──► Connect ──► [Network interceptors] ──► CallServer ──► network
         (your code: auth, logging)       (redirects, retries)  (headers,   (HTTP     (connection
                                                                  gzip)       cache)    pool)
```

- **One `OkHttpClient` per app** (a DI singleton). It owns the **connection pool** (5 idle
  connections, 5 min keep-alive by default), the **dispatcher** (thread pool for async calls: max
  64 requests, 5 per host), and the cache. Use `client.newBuilder()` for variants (different
  timeouts) that **share** the pool.
- Calls: `execute()` (blocking) or `enqueue()` (async). Retrofit's `suspend` support uses
  `enqueue` + `suspendCancellableCoroutine`, so cancelling the coroutine **cancels the HTTP call**.

### Application vs network interceptors

| | Application (`addInterceptor`) | Network (`addNetworkInterceptor`) |
|---|---|---|
| Called | once per call, even if served from cache | only for real network requests, once per redirect/retry |
| Sees | the original request | the final request (with `Host`, `Accept-Encoding: gzip`, connection info) |
| Can short-circuit | yes (return a fake response without calling `proceed`) | no (must call `proceed` exactly once) |
| Use for | auth headers, logging the app's view, mock responses, analytics | logging what actually goes over the wire, modifying cache headers on responses |

```kotlin
class HeadersInterceptor(private val appInfo: AppInfo, private val locale: () -> Locale) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response = chain.proceed(
        chain.request().newBuilder()
            .header("User-Agent", appInfo.userAgent)
            .header("Accept-Language", locale().toLanguageTag())
            .header("X-Request-Id", UUID.randomUUID().toString())
            .build()
    )
}
```

### HTTP cache

```kotlin
OkHttpClient.Builder()
    .cache(Cache(File(context.cacheDir, "http"), maxSize = 20L * 1024 * 1024))
```

OkHttp follows `Cache-Control`/`ETag` headers and sends conditional requests automatically. To
force behavior per request: `CacheControl.FORCE_CACHE` (offline) or `FORCE_NETWORK`. Don't cache
sensitive responses: the server should send `no-store`.

### EventListener (metrics)
`EventListener` gives callbacks for DNS start/end, connect, TLS, request and response timing. Use
it to measure real latency per phase in production (sampled).

---

## 2. Authentication and token refresh without races

### The problem
The access token expires. Five requests fire in parallel and all get **401**. Naive code refreshes
**five times**. With refresh token rotation (each refresh invalidates the old refresh token), four
of those refreshes fail, and the user gets **logged out**. That's the classic "random logout" bug.

### The solution: `Authenticator` + mutex + "already refreshed?" check

```kotlin
class TokenAuthenticator @Inject constructor(
    private val tokenStore: TokenStore,          // persisted, thread-safe
    private val authApi: Provider<AuthApi>,      // Provider/Lazy: avoid a DI cycle (AuthApi uses another client)
    private val sessionEvents: SessionEvents,    // to trigger logout
) : Authenticator {

    private val lock = Any()

    override fun authenticate(route: Route?, response: Response): Request? {
        if (responseCount(response) >= 2) return null            // already retried once → give up

        val failedToken = response.request.header("Authorization")?.removePrefix("Bearer ")

        synchronized(lock) {                                     // OkHttp calls this on its own threads (blocking OK)
            val current = tokenStore.accessToken()
            // Another thread already refreshed while we waited → just retry with the new token
            if (current != null && current != failedToken) {
                return response.request.withToken(current)
            }
            val refreshToken = tokenStore.refreshToken() ?: return logout()
            val result = runCatching { authApi.get().refreshBlocking(refreshToken) }   // Call.execute()
            val tokens = result.getOrNull() ?: return logout()
            tokenStore.save(tokens.access, tokens.refresh)
            return response.request.withToken(tokens.access)
        }
    }

    private fun logout(): Request? { sessionEvents.forceLogout(); return null }
    private fun Request.withToken(t: String) = newBuilder().header("Authorization", "Bearer $t").build()
    private fun responseCount(r: Response): Int = generateSequence(r) { it.priorResponse }.count()
}
```

Key points:
- OkHttp calls `Authenticator` **only on 401**. Returning `null` means "give up".
- **Serialize refreshes** with a lock. After acquiring it, **check whether the token already
  changed**. If so, skip the refresh.
- Use a **separate OkHttpClient** (or no authenticator) for the refresh call to avoid recursion.
- Distinguish **"refresh failed because the refresh token is invalid"** (logout) from **"refresh
  failed because there's no network"** (keep the session and fail the request). Don't log users
  out because they entered a lift!
- **Proactive refresh:** if the JWT `exp` is in less than 60s, refresh before the request (in an
  interceptor) to avoid the 401 round trip.
- Test it with **MockWebServer**: enqueue five 401s, one refresh response, then 200s. Assert
  exactly one refresh call.

---

## 3. Certificate pinning (and its risks)

Pinning makes the app trust only specific certificates/public keys for your domain, which defeats
MITM even with a compromised or user-installed CA.

```kotlin
val pinner = CertificatePinner.Builder()
    .add("api.medicaprof.com", "sha256/AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA=")   // current key
    .add("api.medicaprof.com", "sha256/BBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBBB=")   // BACKUP key (required!)
    .build()
OkHttpClient.Builder().certificatePinner(pinner)
```

Or declaratively in `network_security_config.xml` with `<pin-set expiration="2027-06-01">`.

**Risks:**
- If the certificate or key rotates and no pin matches, **every user's app stops working** until
  they update (and old versions never will).
- Mitigations:
  - pin the **public key (SPKI)**, not the certificate,
  - always include a **backup pin**,
  - pin intermediate or root CA keys rather than the leaf,
  - set an **expiration** in the network security config (pinning stops instead of bricking),
  - coordinate rotation with the backend team.
- Many security experts now consider pinning **optional** for typical apps (Certificate
  Transparency enforcement helps). For health data it's still commonly required by security
  audits. Decide with your security team (Phase 8).

---

## 4. Retrofit in depth

```kotlin
interface AppointmentApi {
    @GET("appointments/upcoming")
    suspend fun upcoming(@Query("limit") limit: Int = 50): List<AppointmentDto>          // throws HttpException on non-2xx

    @GET("appointments/{id}")
    suspend fun appointment(@Path("id") id: String): Response<AppointmentDto>            // no throw: inspect code/headers/body

    @POST("appointments")
    suspend fun book(@Body body: BookRequestDto, @Header("Idempotency-Key") key: String): AppointmentDto

    @Multipart @POST("tickets/{id}/attachments")
    suspend fun upload(@Path("id") id: String, @Part file: MultipartBody.Part): AttachmentDto

    @Streaming @GET
    suspend fun download(@Url url: String): ResponseBody                                 // large files: don't buffer in memory
}
```

- **How it works:** `retrofit.create(AppointmentApi::class.java)` returns a **dynamic proxy**.
  Each method call is parsed once (annotations → `RequestFactory`) and cached, then executed through
  OkHttp.
- **Converters** (body ↔ object): kotlinx.serialization (`asConverterFactory`), Moshi, Gson.
  **Order matters**: the first converter that accepts the type wins.
- **Call adapters** turn `Call<T>` into other return types: built-in `suspend`, plus custom ones
  that return `Result<T>`/`Either` directly so callers never see exceptions.
- **Return type choice:**
  - `T`: throws `HttpException` (non-2xx) or `IOException` (network). Simple, and you map errors at
    the repository boundary.
  - `Response<T>`: you check `isSuccessful` and read headers (pagination links, ETag). Note that
    `body()` is null on error and `errorBody()` must be read once and closed.
- `Unit` return for 204 responses works with `suspend fun x(): Unit` or `Response<Unit>`.

---

## 5. kotlinx.serialization

```kotlin
val json = Json {
    ignoreUnknownKeys = true       // tolerant reader: new server fields don't crash old apps
    explicitNulls = false          // missing nullable fields → null, and don't encode nulls
    coerceInputValues = true       // null/unknown enum for non-null field with default → default
    isLenient = false
}

@Serializable
data class AppointmentDto(
    val id: String,
    @SerialName("starts_at") val startsAt: String,
    val status: StatusDto = StatusDto.UNKNOWN,      // with coerceInputValues: unknown values → UNKNOWN
    val notes: String? = null,
)

@Serializable enum class StatusDto { @SerialName("booked") BOOKED, @SerialName("cancelled") CANCELLED, UNKNOWN }
```

### Polymorphism (different shapes in one list)

```kotlin
@Serializable
sealed interface TimelineItemDto {
    @Serializable @SerialName("appointment") data class Appointment(val id: String, val at: String) : TimelineItemDto
    @Serializable @SerialName("lab_result") data class LabResult(val id: String, val test: String) : TimelineItemDto
}
// JSON: {"type":"appointment","id":"a1","at":"…"}   ← "type" is the default class discriminator
val json = Json { classDiscriminator = "type" }
```

Unknown `type` values throw by default. Handle them with a custom `JsonContentPolymorphicSerializer`
or a `polymorphicDefaultDeserializer` returning an `Unknown` item, so new server item types don't
crash old apps.

### Custom serializers

```kotlin
object InstantSerializer : KSerializer<Instant> {
    override val descriptor = PrimitiveSerialDescriptor("Instant", PrimitiveKind.STRING)
    override fun serialize(encoder: Encoder, value: Instant) = encoder.encodeString(value.toString())
    override fun deserialize(decoder: Decoder): Instant = Instant.parse(decoder.decodeString())
}
@Serializable data class SlotDto(@Serializable(with = InstantSerializer::class) val start: Instant)
```

Why kotlinx.serialization over Gson:
- **Gson ignores Kotlin nullability and default values.** It uses Unsafe allocation, so a
  "non-null" `String` can be null at runtime, causing NPEs far from the cause.
- kotlinx is compile-time (no reflection), supports KMP, and works with R8 without keep rules
  (mostly).
- Moshi (with codegen) is also good, but JVM-only.

---

## 6. Ktor Client (multiplatform)

```kotlin
val client = HttpClient(OkHttp) {                // engines: OkHttp/Android (Android), Darwin (iOS), CIO, Js
    install(ContentNegotiation) { json(json) }
    install(HttpTimeout) { requestTimeoutMillis = 30_000 }
    install(HttpRequestRetry) { retryOnServerErrors(maxRetries = 3); exponentialDelay() }
    install(Auth) {
        bearer {
            loadTokens { BearerTokens(store.access(), store.refresh()) }
            refreshTokens {                       // Ktor serializes concurrent refreshes for you
                val t = client.post("auth/refresh") { markAsRefreshTokenRequest(); setBody(oldTokens?.refreshToken) }.body<TokensDto>()
                BearerTokens(t.access, t.refresh)
            }
        }
    }
    install(Logging) { level = LogLevel.HEADERS; sanitizeHeader { it == HttpHeaders.Authorization } }
    defaultRequest { url("https://api.medicaprof.com/v1/") }
    expectSuccess = true                          // throw on non-2xx (ClientRequestException / ServerResponseException)
}

suspend fun upcoming(): List<AppointmentDto> = client.get("appointments/upcoming").body()
```

### Testing with MockEngine

```kotlin
val engine = MockEngine { request ->
    when (request.url.encodedPath) {
        "/v1/appointments/upcoming" -> respond("""[{"id":"a1","starts_at":"2026-12-20T08:00:00Z"}]""",
            HttpStatusCode.OK, headersOf(HttpHeaders.ContentType, "application/json"))
        else -> respondError(HttpStatusCode.NotFound)
    }
}
val api = AppointmentApi(HttpClient(engine) { install(ContentNegotiation) { json(json) } })
```

### Retrofit vs Ktor

| | Retrofit + OkHttp | Ktor Client |
|---|---|---|
| Platforms | JVM/Android | Android, iOS, desktop, web, server |
| Style | declarative interface + annotations | imperative DSL calls |
| Ecosystem | huge, mature | growing, JetBrains-backed |
| Testing | MockWebServer (real HTTP) | MockEngine (in-memory) |
| Use when | Android-only app | KMP shared networking |

---

## 7. Testing networking code

- **MockWebServer** (OkHttp): a real local HTTP server. Enqueue responses, assert requests
  (path, headers, body). It tests the real Retrofit + serialization + interceptors stack.

```kotlin
@Test fun `sends idempotency key and parses response`() = runTest {
    server.enqueue(MockResponse().setResponseCode(201).setBody("""{"id":"a1","starts_at":"2026-12-20T08:00:00Z"}"""))
    val result = api.book(BookRequestDto("d1", "s1"), key = "k-123")
    val recorded = server.takeRequest()
    assertEquals("k-123", recorded.getHeader("Idempotency-Key"))
    assertEquals("a1", result.id)
}
```

- **Contract tests:** keep sample JSON from the real API in test resources (`src/test/resources/`)
  and parse them in unit tests. When the backend changes, refresh the samples. Tests show exactly
  what broke.
- Test **error paths:** 401 refresh flows, 500 retries, malformed JSON, timeouts
  (`setBodyDelay`), and `SocketPolicy.DISCONNECT_AT_START`.

---

## Pitfalls

1. Multiple OkHttpClient instances (no shared pool).
2. Token refresh without serialization (the random logout bug).
3. Logging out on network failure during refresh.
4. Pinning a leaf certificate without a backup pin.
5. Gson with Kotlin non-null types and defaults.
6. `ignoreUnknownKeys = false` in production.
7. New enum or polymorphic types from the server crashing old apps.
8. Reading `errorBody()` twice, or not closing response bodies (connection leaks).
9. `HttpLoggingInterceptor.Level.BODY` in release.
10. Downloading large files without `@Streaming`.

---

## Interview questions

1. How does OkHttp's interceptor chain work? Application vs network interceptors?
2. How would you implement token refresh for parallel 401s?
3. What are the risks of certificate pinning? How do you mitigate them?
4. How does Retrofit turn an interface into HTTP calls?
5. `suspend fun x(): T` vs `Response<T>`: when do you use each?
6. Why is Gson dangerous with Kotlin?
7. How do you handle unknown enum values and polymorphic types safely?
8. Retrofit vs Ktor Client?
9. How do you test networking code?

---

## Exercises

1. **Authenticator.** Write a token-refresh Authenticator and test it with MockWebServer: five
   parallel 401s → exactly one refresh call, all five succeed. Then test refresh failure → logout,
   and network failure during refresh → no logout.
2. **Serialization migration.** If any Gson remains in Pro or the patient app, migrate one API to
   kotlinx.serialization. Add a polymorphic response with an `Unknown` fallback.
3. **Ktor comparison.** Build the same three endpoints with Ktor Client + MockEngine tests.
   Compare code size and testing ergonomics.
4. **Contract tests.** Save five real API responses as JSON fixtures and add parsing tests.
5. **EventListener.** Add a debug-only `EventListener` that logs DNS, connect, TLS and TTFB timing.
   Compare Wi-Fi and throttled 3G.

---

## Resources (with what you'll learn there)

### Official documentation
- **OkHttp documentation**: https://lysine.dev/okhttp/
  - Calls, connections, caching, events, HTTPS, and recipes.
- **OkHttp: Interceptors**: https://lysine.dev/okhttp/features/interceptors/
  - Application vs network interceptors with diagrams, and rewriting requests and responses.
- **OkHttp: Authentication recipe**: https://lysine.dev/okhttp/recipes/#handling-authentication-kt-java
  - The `Authenticator` API, retry limits, and responding to 401s.
- **OkHttp: HTTPS and certificate pinning**: https://lysine.dev/okhttp/features/https/
  - TLS configuration, connection specs, `CertificatePinner`, and its warnings about pinning.
- **OkHttp: Events**: https://lysine.dev/okhttp/features/events/
  - `EventListener` callbacks for timing every phase of a call.
- **MockWebServer**: https://github.com/lysine-dev/okhttp/tree/main/mockwebserver
  - Scripting responses, recording requests, simulating slow or failed connections.
- **Retrofit**: https://lysine.dev/retrofit/
  - Annotations, converters, call adapters, and Kotlin `suspend` support.
- **kotlinx.serialization guide**: https://github.com/Kotlin/kotlinx.serialization/blob/master/docs/serialization-guide.md
  - Basics, builtin classes, custom serializers, polymorphism, JSON features
    (`ignoreUnknownKeys`, `coerceInputValues`, `explicitNulls`). Read the polymorphism chapter
    carefully.
- **Ktor Client**: https://ktor.io/docs/client-create-and-configure.html
  - Engines, plugins (Auth, ContentNegotiation, Retry, Logging), and testing with MockEngine.
- **Ktor bearer authentication**: https://ktor.io/docs/client-bearer-auth.html
  - `loadTokens`/`refreshTokens`, and how Ktor handles concurrent refresh.
- **Network security config: pinning**: https://developer.android.com/privacy-and-security/security-config#CertificatePinning
  - Declarative pin sets with expiration.

### Articles and talks (search by exact title)
- **"OkHttp: Effective Networking"** / **"Forcing bytes forward: OkHttp internals"**, Jesse Wilson
  (talks, Droidcon)
  - OkHttp's design: connection pooling, HTTP/2, the interceptor chain, from its creator.
- **"Handling token refresh with OkHttp Authenticator"**, *ProAndroidDev* (Medium)
  - Race conditions with parallel 401s and solutions with synchronized blocks or mutexes.
- **"Gson vs Moshi vs kotlinx.serialization"**, Zac Sweers / Jake Wharton posts and discussions
  - Why Gson is unsafe with Kotlin (Unsafe allocation bypasses constructors), and performance
    comparisons.
- **"Certificate pinning is broken / Is certificate pinning still worth it?"**, articles from
  Let's Encrypt community and security bloggers
  - The operational risks of pinning, and modern alternatives (Certificate Transparency).
- **"Retrofit call adapters for Result"**, *ProAndroidDev* (Medium)
  - Building a custom CallAdapter that returns typed results instead of throwing.

---

## Checklist

- [ ] I can draw OkHttp's interceptor chain
- [ ] I implemented and tested race-free token refresh
- [ ] I configured kotlinx.serialization defensively
- [ ] I built and tested an API client with Ktor
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
