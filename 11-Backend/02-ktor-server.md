# Building Servers with Ktor (Kotlin)

> **Status:** ✅ Written in full · **Time:** ~8 hours · **Prerequisites:** file 01, Phase 1 coroutines, Phase 10 file 06

## Why it matters

Ktor is JetBrains' Kotlin-first server framework. It's **coroutine-based**, lightweight, and you
already know its client side (Phase 5, file 02). As a Kotlin developer you can build a
production backend for MedicaLab **without learning a new language**, and share DTOs and
validation with the app through KMP (Phase 14).

---

## 1. Architecture

```
Engine (Netty / CIO / Jetty / Tomcat)  — accepts connections, owns threads (event loop)
   └── Application
         ├── Plugins (installed into the pipeline): ContentNegotiation, Authentication, StatusPages,
         │   CallLogging, CallId, CORS, Compression, RateLimit, DefaultHeaders, …
         └── Routing (a plugin too): route tree → handlers (suspend lambdas)

Call pipeline phases: Setup → Monitoring → Plugins → Call (routing/handlers) → Fallback
Each request = an ApplicationCall running in a coroutine; handlers can suspend freely
```

### Project setup

```kotlin
// build.gradle.kts
plugins {
    kotlin("jvm") version "2.2.0"
    kotlin("plugin.serialization") version "2.2.0"
    id("io.ktor.plugin") version "3.2.0"          // fat jar, Docker image tasks
}
application { mainClass.set("dev.medicalab.ApplicationKt") }
dependencies {
    implementation("io.ktor:ktor-server-core")
    implementation("io.ktor:ktor-server-netty")
    implementation("io.ktor:ktor-server-content-negotiation")
    implementation("io.ktor:ktor-serialization-kotlinx-json")
    implementation("io.ktor:ktor-server-status-pages")
    implementation("io.ktor:ktor-server-auth-jwt")
    implementation("io.ktor:ktor-server-call-logging")
    implementation("io.ktor:ktor-server-call-id")
    implementation("io.ktor:ktor-server-request-validation")
    implementation("io.ktor:ktor-server-rate-limit")
    implementation("io.insert-koin:koin-ktor:4.1.0")
    implementation("org.jetbrains.exposed:exposed-core:0.61.0")
    implementation("org.jetbrains.exposed:exposed-jdbc:0.61.0")
    implementation("org.jetbrains.exposed:exposed-java-time:0.61.0")
    implementation("com.zaxxer:HikariCP:6.3.0")
    implementation("org.postgresql:postgresql:42.7.7")
    implementation("org.flywaydb:flyway-database-postgresql:11.10.0")
    implementation("ch.qos.logback:logback-classic:1.5.18")
    testImplementation("io.ktor:ktor-server-test-host")
    testImplementation("org.testcontainers:postgresql:1.21.3")
}
```

(Versions are illustrative. Use current ones, or a version catalog as in Phase 9.)

### Entry point and configuration

```kotlin
fun main(args: Array<String>) = io.ktor.server.netty.EngineMain.main(args)   // reads application.yaml

fun Application.module() {
    configureDI()
    configureSerialization()
    configureMonitoring()
    configureSecurity()
    configureStatusPages()
    configureRouting()
}
```

```yaml
# src/main/resources/application.yaml
ktor:
  deployment: { port: "$PORT:8080" }              # env var with default
  application: { modules: [ dev.medicalab.ApplicationKt.module ] }
db:
  url: "$DB_URL:jdbc:postgresql://localhost:5432/medicalab"
  user: "$DB_USER:medicalab"
  password: "$DB_PASSWORD:"
jwt:
  issuer: "https://api.medicalab.dev"
  audience: "medicalab-app"
  secret: "$JWT_SECRET:"                           # never commit real secrets
```

```kotlin
data class AppConfig(val dbUrl: String, val dbUser: String, val dbPassword: String, val jwt: JwtConfig)
fun ApplicationConfig.toAppConfig() = AppConfig(
    dbUrl = property("db.url").getString(),
    dbUser = property("db.user").getString(),
    dbPassword = property("db.password").getString(),
    jwt = JwtConfig(property("jwt.issuer").getString(), property("jwt.audience").getString(), property("jwt.secret").getString()),
)
```

---

## 2. Routing, serialization and validation

```kotlin
fun Application.configureSerialization() {
    install(ContentNegotiation) {
        json(Json { ignoreUnknownKeys = true; explicitNulls = false; encodeDefaults = true })
    }
}

@Serializable data class ClinicDto(val id: String, val name: String, val address: String, val timezone: String)
@Serializable data class CreateClinicRequest(val name: String, val address: String, val timezone: String)
@Serializable data class Page<T>(val items: List<T>, val nextCursor: String?, val hasMore: Boolean)

fun Route.clinicRoutes(service: ClinicService) = route("/v1/clinics") {
    get {
        val limit = call.request.queryParameters["limit"]?.toIntOrNull()?.coerceIn(1, 100) ?: 20
        val after = call.request.queryParameters["after"]
        call.respond(service.list(limit, after))
    }
    get("/{id}") {
        val id = call.parameters["id"]!!
        call.respond(service.get(id) ?: throw NotFoundException("clinic $id"))
    }
    authenticate("jwt") {
        post {
            val req = call.receive<CreateClinicRequest>()     // validated by RequestValidation (below)
            val created = service.create(req, call.principalUserId())
            call.response.header(HttpHeaders.Location, "/v1/clinics/${created.id}")
            call.respond(HttpStatusCode.Created, created)
        }
        delete("/{id}") { service.delete(call.parameters["id"]!!); call.respond(HttpStatusCode.NoContent) }
    }
}
```

**Type-safe routing** (the `Resources` plugin) gives route classes like the Navigation type-safe
routes you know from Phase 3:

```kotlin
@Resource("/v1/doctors") class Doctors(val specialty: String? = null, val limit: Int = 20) {
    @Resource("{id}") class ById(val parent: Doctors = Doctors(), val id: String)
}
get<Doctors> { q -> call.respond(doctorService.search(q.specialty, q.limit)) }
get<Doctors.ById> { r -> call.respond(doctorService.get(r.id)) }
```

### Request validation

```kotlin
install(RequestValidation) {
    validate<CreateClinicRequest> { r ->
        val errors = buildList {
            if (r.name.isBlank() || r.name.length > 120) add("name: 1..120 characters")
            if (r.address.isBlank()) add("address: required")
            if (runCatching { ZoneId.of(r.timezone) }.isFailure) add("timezone: invalid IANA zone")
        }
        if (errors.isEmpty()) ValidationResult.Valid else ValidationResult.Invalid(errors)
    }
}
```

For larger apps, use a validation library (Konform, Akkurate) or validate in a domain factory
(`Clinic.create(...)` returning `Either`/`Result`), the same idea as the domain layer in Phase 4.

---

## 3. Error handling with StatusPages (a consistent error format)

```kotlin
@Serializable data class Problem(
    val type: String, val title: String, val status: Int,
    val detail: String? = null, val code: String, val requestId: String? = null,
    val errors: List<String> = emptyList(),
)

sealed class DomainException(val code: String, message: String) : RuntimeException(message)
class SlotUnavailable(slotId: String) : DomainException("SLOT_UNAVAILABLE", "Slot $slotId is no longer available")
class Forbidden(msg: String = "Not allowed") : DomainException("FORBIDDEN", msg)

fun Application.configureStatusPages() = install(StatusPages) {
    fun ApplicationCall.problem(status: HttpStatusCode, code: String, title: String, detail: String? = null, errors: List<String> = emptyList()) =
        Problem("https://api.medicalab.dev/problems/${code.lowercase()}", title, status.value, detail, code, callId, errors)

    exception<RequestValidationException> { call, e ->
        call.respond(HttpStatusCode.UnprocessableEntity, call.problem(HttpStatusCode.UnprocessableEntity, "VALIDATION_FAILED", "Invalid request", errors = e.reasons))
    }
    exception<BadRequestException> { call, e ->            // malformed JSON, missing params
        call.respond(HttpStatusCode.BadRequest, call.problem(HttpStatusCode.BadRequest, "BAD_REQUEST", "Malformed request", e.message))
    }
    exception<NotFoundException> { call, e -> call.respond(HttpStatusCode.NotFound, call.problem(HttpStatusCode.NotFound, "NOT_FOUND", "Not found", e.message)) }
    exception<SlotUnavailable> { call, e -> call.respond(HttpStatusCode.Conflict, call.problem(HttpStatusCode.Conflict, e.code, "Slot unavailable", e.message)) }
    exception<Forbidden> { call, e -> call.respond(HttpStatusCode.Forbidden, call.problem(HttpStatusCode.Forbidden, e.code, "Forbidden", e.message)) }
    exception<Throwable> { call, e ->
        call.application.log.error("Unhandled error [${call.callId}]", e)        // log the stack trace…
        call.respond(HttpStatusCode.InternalServerError,                         // …but never send it to the client
            call.problem(HttpStatusCode.InternalServerError, "INTERNAL", "Something went wrong"))
    }
    status(HttpStatusCode.Unauthorized) { call, _ -> call.respond(HttpStatusCode.Unauthorized, call.problem(HttpStatusCode.Unauthorized, "UNAUTHORIZED", "Authentication required")) }
}
```

Respond with `ContentType.Application.ProblemJson` (`application/problem+json`). The app maps
`code` to typed errors in one place.

---

## 4. Monitoring: call IDs and logging

```kotlin
fun Application.configureMonitoring() {
    install(CallId) {
        retrieveFromHeader("X-Request-Id")                 // the app can send its own ID (Phase 12 file 04)
        generate { "req_" + UUID.randomUUID().toString().replace("-", "").take(20) }
        verify { it.isNotEmpty() && it.length <= 64 }
        replyToHeader("X-Request-Id")
    }
    install(CallLogging) {
        level = Level.INFO
        callIdMdc("requestId")                             // every log line in this call includes requestId
        filter { it.request.path().startsWith("/v1") }
        format { call -> "${call.request.httpMethod.value} ${call.request.path()} → ${call.response.status()?.value}" }
    }
}
```

**Never log** tokens, passwords, or medical content (Phase 8, file 04). Log IDs and outcomes.

---

## 5. Dependency injection with Koin

```kotlin
fun Application.configureDI() {
    val cfg = environment.config.toAppConfig()
    install(Koin) {
        slf4jLogger()
        modules(module {
            single { cfg }
            single { createDataSource(get()) }                         // HikariCP pool (below)
            single { Database.connect(get<DataSource>()) }
            singleOf(::ExposedClinicRepository) bind ClinicRepository::class
            singleOf(::ExposedAppointmentRepository) bind AppointmentRepository::class
            singleOf(::ClinicService)
            singleOf(::BookingService)
            single<Clock> { Clock.systemUTC() }                       // injectable time → testable
        })
    }
}

fun Application.configureRouting() {
    val clinicService by inject<ClinicService>()
    val bookingService by inject<BookingService>()
    routing {
        get("/health") { call.respondText("ok") }
        clinicRoutes(clinicService)
        appointmentRoutes(bookingService)
    }
}
```

Alternatives: manual constructor wiring (perfectly fine for small services), Kodein, or Dagger.
Ktor 3.2+ also ships its own lightweight DI plugin (`ktor-server-di`).

---

## 6. Database access: Exposed, connection pools and migrations

### Connection pool (HikariCP)

```kotlin
fun createDataSource(cfg: AppConfig): DataSource = HikariDataSource(HikariConfig().apply {
    jdbcUrl = cfg.dbUrl; username = cfg.dbUser; password = cfg.dbPassword
    maximumPoolSize = 10                       // small! ~ (cores * 2) + disks; more ≠ faster (Phase 11 file 04)
    minimumIdle = 2
    connectionTimeout = 3_000                  // fail fast instead of queueing forever
    maxLifetime = 30 * 60_000
    isAutoCommit = false
    transactionIsolation = "TRANSACTION_READ_COMMITTED"
}).also { ds ->
    Flyway.configure().dataSource(ds).locations("classpath:db/migration").load().migrate()   // run migrations at startup
}
```

### Exposed (a JetBrains SQL library: DSL and DAO styles)

```kotlin
object Appointments : Table("appointments") {
    val id = uuid("id")
    val doctorId = uuid("doctor_id")
    val clinicId = uuid("clinic_id")
    val patientId = uuid("patient_id")
    val startsAt = timestampWithTimeZone("starts_at")
    val endsAt = timestampWithTimeZone("ends_at")
    val status = varchar("status", 16)
    val version = integer("version").default(0)
    override val primaryKey = PrimaryKey(id)
}

class ExposedAppointmentRepository(private val db: Database) : AppointmentRepository {
    // JDBC is blocking → run on Dispatchers.IO via newSuspendedTransaction
    private suspend fun <T> tx(block: Transaction.() -> T): T = newSuspendedTransaction(Dispatchers.IO, db) { block() }

    override suspend fun forDoctorBetween(doctorId: UUID, from: OffsetDateTime, to: OffsetDateTime): List<Appointment> = tx {
        Appointments.selectAll()
            .where { (Appointments.doctorId eq doctorId) and (Appointments.startsAt greaterEq from) and (Appointments.startsAt less to) }
            .orderBy(Appointments.startsAt)
            .map { it.toAppointment() }
    }

    override suspend fun book(cmd: BookCommand): Appointment = tx {
        try {
            Appointments.insert {
                it[id] = cmd.id; it[doctorId] = cmd.doctorId; it[clinicId] = cmd.clinicId; it[patientId] = cmd.patientId
                it[startsAt] = cmd.startsAt; it[endsAt] = cmd.endsAt; it[status] = "booked"
            }
            cmd.toAppointment()
        } catch (e: ExposedSQLException) {
            if (e.sqlState == "23P01" || e.sqlState == "23505") throw SlotUnavailable(cmd.slotId)  // exclusion / unique violation
            throw e
        }
    }
}
```

- **Exposed vs jOOQ vs plain JDBC vs Hibernate/JPA:**
  - Exposed is Kotlin-idiomatic.
  - **jOOQ** generates type-safe code **from your schema** and is excellent for complex SQL
    (window functions, CTEs).
  - JPA is mostly Spring (file 03).
  - **R2DBC** (reactive, non-blocking drivers) is an option, but with Kotlin + `Dispatchers.IO`
    (or virtual threads) blocking JDBC is fine and simpler.
- **Transactions belong around a use case** (book = check + insert + outbox event, all in one
  transaction), not around single queries.
- **Migrations** with Flyway (`V1__init.sql`, `V2__add_appointment_version.sql`): versioned,
  forward-only SQL files committed with the code (file 04).

---

## 7. Authentication (overview; details in file 05)

```kotlin
fun Application.configureSecurity() {
    val cfg by inject<AppConfig>()
    install(Authentication) {
        jwt("jwt") {
            realm = "medicalab"
            verifier(JWT.require(Algorithm.HMAC256(cfg.jwt.secret)).withIssuer(cfg.jwt.issuer).withAudience(cfg.jwt.audience).acceptLeeway(5).build())
            validate { cred -> cred.payload.subject?.let { JWTPrincipal(cred.payload) } }
            challenge { _, _ -> call.respond(HttpStatusCode.Unauthorized) }   // → StatusPages Problem
        }
    }
}
fun ApplicationCall.principalUserId(): UUID = UUID.fromString(principal<JWTPrincipal>()!!.subject)
fun ApplicationCall.principalRole(): String = principal<JWTPrincipal>()!!.payload.getClaim("role").asString()
```

### Rate limiting

```kotlin
install(RateLimit) {
    register(RateLimitName("otp")) { rateLimiter(limit = 3, refillPeriod = 10.minutes); requestKey { it.request.origin.remoteHost } }
}
routing { rateLimit(RateLimitName("otp")) { post("/v1/auth/otp") { … } } }
```

The built-in plugin is **in-memory per instance**. With several instances, use Redis-backed
limits (file 06) or a gateway.

---

## 8. Testing with testApplication

```kotlin
class ClinicRoutesTest {
    @Test fun `create clinic returns 201 with Location`() = testApplication {
        environment { config = MapApplicationConfig("jwt.secret" to "test-secret", /* … */) }
        application {
            install(Koin) { modules(testModule(fakeClinicRepository = InMemoryClinicRepository())) }
            module()                          // or install only the pieces under test
        }
        val client = createClient { install(ClientContentNegotiation) { json() } }

        val res = client.post("/v1/clinics") {
            bearerAuth(testToken(userId = "u1", role = "doctor"))
            contentType(ContentType.Application.Json)
            setBody(CreateClinicRequest("Nile Clinic", "12 Nile St", "Africa/Cairo"))
        }

        assertEquals(HttpStatusCode.Created, res.status)
        assertTrue(res.headers[HttpHeaders.Location]!!.startsWith("/v1/clinics/"))
    }

    @Test fun `invalid timezone returns 422 problem`() = testApplication {
        application { module() }
        val res = client.post("/v1/clinics") { bearerAuth(testToken()); contentType(ContentType.Application.Json); setBody("""{"name":"X","address":"Y","timezone":"Mars/Base"}""") }
        assertEquals(HttpStatusCode.UnprocessableEntity, res.status)
        assertContains(res.bodyAsText(), "VALIDATION_FAILED")
    }
}
```

- `testApplication` runs the whole pipeline **in memory** (no real port): fast route tests.
- **Repository tests against real PostgreSQL with Testcontainers** (an H2 "compatibility mode" lies
  about Postgres behavior: exclusion constraints, `timestamptz`, JSONB).
- The test pyramid from Phase 6 applies: domain unit tests > route tests > a few end-to-end tests.

---

## 9. Structuring a production Ktor app

```
medicalab-server/
├── src/main/kotlin/dev/medicalab/
│   ├── Application.kt                  module(), plugin configuration functions
│   ├── config/                         AppConfig, DI modules
│   ├── common/                         Problem, exceptions, pagination, time utilities
│   ├── auth/                           routes, service, token issuing, refresh repository
│   ├── clinics/                        ClinicRoutes.kt, ClinicService.kt, ClinicRepository.kt, dto/
│   ├── appointments/                   … (feature packages = vertical slices)
│   └── infra/                          db (Exposed tables), redis, fcm, outbox worker
├── src/main/resources/
│   ├── application.yaml, logback.xml
│   └── db/migration/V1__init.sql …
├── src/test/kotlin/…                   route tests, service tests, Testcontainers repo tests
├── Dockerfile                          (Phase 12 file 02)
└── build.gradle.kts
```

**Production checklist:**
- health endpoints (`/health/live`, `/health/ready` checking the DB),
- graceful shutdown (`shutdownGracePeriod`, `shutdownTimeout` so in-flight requests finish during
  deploys),
- config from environment variables (12-factor),
- secrets from a secret manager,
- structured JSON logs (Logstash encoder),
- metrics (Micrometer plugin → Prometheus),
- tracing (OpenTelemetry, Phase 12 file 04),
- CORS only for known web origins,
- request size limits,
- compression,
- timeouts on outbound HTTP clients.

---

## Pitfalls

1. Blocking JDBC calls directly in handlers on the event loop (use `Dispatchers.IO` /
   `newSuspendedTransaction`).
2. Huge connection pools (they make the DB slower).
3. Leaking stack traces in responses. Inconsistent error shapes.
4. Testing against H2 instead of real Postgres.
5. Secrets in `application.yaml` committed to git.
6. The in-memory rate limiter in a multi-instance deployment.
7. Business logic inside route lambdas (untestable). Keep routes thin.
8. Forgetting `ignoreUnknownKeys` compatibility rules in both directions.

---

## Interview questions

1. How does Ktor's pipeline and plugin model work?
2. How do coroutines change the server threading model compared to thread-per-request?
3. How do you produce a consistent error format in Ktor?
4. Why use a connection pool, and how big should it be?
5. How do you run blocking JDBC code safely in Ktor?
6. How do you test Ktor routes? Why Testcontainers over H2?
7. How do you structure configuration and secrets per environment?
8. What happens to in-flight requests during a deploy?

---

## Exercises

1. **MedicaLab API in Ktor.** Implement CRUD for clinics, plus the appointment booking flow (slots,
   book with an idempotency key, cancel) on PostgreSQL with Flyway migrations and Exposed.
2. **Error format.** Implement Problem Details for validation, not found, conflict (double
   booking via the exclusion constraint), unauthorized, forbidden, and 500. Verify with curl.
3. **Route tests.** Write `testApplication` tests for every endpoint (happy path + 2 error cases
   each) and Testcontainers tests for the repositories, including a concurrent double-booking test
   (two coroutines booking the same slot, exactly one succeeds).
4. **Call IDs end to end.** Make the Android app send `X-Request-Id` (OkHttp interceptor) and
   verify the same ID appears in the server logs.

---

## Resources (with what you'll learn there)

### Official documentation
- **Ktor Server docs**: https://ktor.io/docs/server-create-a-new-project.html
  - Project creation, engines, configuration (YAML/HOCON), modules, routing, and the full plugin
    list.
- **Ktor: Status pages**: https://ktor.io/docs/server-status-pages.html and **Request validation**: https://ktor.io/docs/server-request-validation.html
  - Exception-to-response mapping, and validating received bodies.
- **Ktor: Testing**: https://ktor.io/docs/server-testing.html
  - `testApplication`, configuring environments, custom clients, and testing authenticated routes.
- **Ktor: JWT authentication**: https://ktor.io/docs/server-jwt.html
  - Verifiers, validation, challenges, and JWKS-based verification with external providers.
- **Ktor samples**: https://github.com/ktorio/ktor-samples
  - Official runnable samples for most features.
- **Exposed docs**: https://www.jetbrains.com/help/exposed/home.html
  - DSL vs DAO, tables, transactions, coroutine support (`newSuspendedTransaction`), and
    migrations.
- **Koin for Ktor**: https://insert-koin.io/docs/reference/koin-ktor/ktor/
  - Installing Koin, injecting into routes, and testing with modules.
- **HikariCP "About Pool Sizing"**: https://github.com/brettwooldridge/HikariCP/wiki/About-Pool-Sizing
  - Why small pools outperform big ones, and the sizing formula. **A must-read.**
- **Flyway documentation**: https://documentation.red-gate.com/flyway
  - Versioned migrations, naming, repeatable migrations, and baselining.
- **Testcontainers for Java**: https://java.testcontainers.org/
  - Real PostgreSQL and Redis in tests, plus singleton container patterns for speed.

### Books and courses
- **Ktor in Action** (Manning, check current status) / JetBrains Academy Ktor tracks
  - End-to-end Ktor services: routing, auth, persistence, testing.
- **"Full-stack Kotlin"**: JetBrains tutorials "Creating HTTP APIs with Ktor" and "Integrating a
  database with Kotlin, Ktor, and Exposed" (ktor.io docs)
  - A step-by-step REST API with persistence.

### Articles and talks (search by exact title)
- **"Ktor 3.0 release"** and **"What's new in Ktor 3.x"**, JetBrains blog
  - kotlinx-io migration, SSE support, performance improvements, and the DI and HTMX plugins.
- **"The Twelve-Factor App"**: https://12factor.net/
  - Config in the environment, stateless processes, disposability, dev/prod parity, and logs as
    event streams. The baseline for cloud services.
- **"Building a backend in Kotlin with Ktor"**, KotlinConf talks (YouTube: KotlinConf channel)
  - Real-world Ktor architecture and lessons from JetBrains and community speakers.

---

## Checklist

- [ ] I built MedicaLab's CRUD and booking API in Ktor
- [ ] All errors follow one Problem Details format
- [ ] Every endpoint has route tests, and repositories have Testcontainers tests
- [ ] Request IDs flow from the app to the server logs
- [ ] I understand the pipeline, plugins, DI and connection pooling

## My notes

_Write your 5-line summary here after finishing the file._
