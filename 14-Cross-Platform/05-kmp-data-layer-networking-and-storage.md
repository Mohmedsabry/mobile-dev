# The KMP Data Layer: Networking, Databases and Storage

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** file 01 (KMP), Phase 5 (data and networking), Phase 4 file 07 (offline-first)

## Why it matters

The **data layer** is the part of an app that's most valuable to share. Business rules, API
calls, caching, offline sync and data mapping are the same on Android and iOS, and they're where
the bugs hide. Writing them once means one set of tests and identical behavior on both platforms.

File 01 listed the KMP library stack. This file shows **how to build** a production data layer in
`commonMain`:
- Ktor client with auth and retries,
- kotlinx-serialization and kotlinx-datetime,
- Room KMP (or SQLDelight), DataStore KMP,
- secure storage,
- offline sync,
- and the error-handling rules that keep iOS from crashing.

---

## 1. The shared data stack

| Concern | KMP library | Android-only equivalent you may be replacing |
|---|---|---|
| HTTP | **Ktor client** (OkHttp engine on Android, **Darwin** engine on iOS) | Retrofit + OkHttp |
| JSON | **kotlinx-serialization** | Gson, Moshi |
| Date/time | **kotlinx-datetime** (+ `kotlin.time`) | `java.time` |
| Database | **Room KMP** (Room 2.7+) or **SQLDelight** | Room (Android) |
| Key-value | **DataStore KMP** (Preferences / typed), or multiplatform-settings | SharedPreferences, DataStore |
| Secure storage | `expect`/`actual` (Keystore / Keychain), or a library like KVault | EncryptedSharedPreferences / Tink |
| Logging | Kermit, Napier | Timber |
| DI | **Koin**, kotlin-inject, Metro | Hilt (Android only) |
| Paging | `androidx.paging` common artifacts | Paging 3 |
| Files | **okio** / kotlinx-io | `java.io` |

**Rule:** `commonMain` must not depend on `java.*`, `android.*` or `platform.*`. The compiler
enforces this. Platform-specific needs go behind interfaces implemented in `androidMain` /
`iosMain` (file 01).

---

## 2. Networking with Ktor client

```kotlin
// commonMain
fun createHttpClient(
    engine: HttpClientEngine,               // provided per platform (or auto-detected)
    tokenStore: TokenStore,
    config: ApiConfig,
): HttpClient = HttpClient(engine) {
    expectSuccess = true                    // non-2xx → exception (ClientRequestException / ServerResponseException)

    defaultRequest {
        url(config.baseUrl)
        header("Accept-Language", config.languageTag)   // "ar-EG", "fr-FR", "en"
    }
    install(ContentNegotiation) {
        json(Json {
            ignoreUnknownKeys = true        // the server can add fields safely
            explicitNulls = false
            isLenient = false
        })
    }
    install(HttpTimeout) {
        connectTimeoutMillis = 10_000
        requestTimeoutMillis = 30_000
    }
    install(HttpRequestRetry) {
        retryOnServerErrors(maxRetries = 2)
        retryOnException(maxRetries = 2, retryOnTimeout = true)
        exponentialDelay()
        // only safe for idempotent requests — use Idempotency-Key headers for POSTs (Phase 11)
    }
    install(Auth) {
        bearer {
            loadTokens { tokenStore.current()?.let { BearerTokens(it.access, it.refresh) } }
            refreshTokens {                 // called on 401; Ktor serializes concurrent refreshes
                val new = client.post("auth/refresh") {
                    markAsRefreshTokenRequest()
                    setBody(RefreshRequest(oldTokens?.refreshToken.orEmpty()))
                }.body<TokenResponse>()
                tokenStore.save(new)
                BearerTokens(new.access, new.refresh)
            }
            sendWithoutRequest { it.url.encodedPath.startsWith("/auth/").not() }
        }
    }
    install(Logging) {
        level = if (config.debug) LogLevel.HEADERS else LogLevel.NONE
        sanitizeHeader { it == HttpHeaders.Authorization }   // never log tokens
    }
}
```

```kotlin
// androidMain:  HttpClient engine → OkHttp (lets you reuse interceptors, certificate pinning, Chucker in debug)
actual fun platformEngine(): HttpClientEngine = OkHttp.create { config { /* pinning, timeouts */ } }
// iosMain:      Darwin engine (NSURLSession) → respects iOS networking, proxies and ATS
actual fun platformEngine(): HttpClientEngine = Darwin.create { configureRequest { setAllowsCellularAccess(true) } }
```

- If each platform has only **one** engine dependency, `HttpClient { }` without an engine picks it
  automatically. Explicit engines are clearer and easier to test.
- **Testing:** use Ktor's `MockEngine` in `commonTest` (file 06).
- **Certificate pinning:** OkHttp's `CertificatePinner` on Android. On iOS, use the Darwin engine's
  `handleChallenge` or NSURLSession delegate pinning (Phase 8 file 03).

### API layer shape

```kotlin
// commonMain
class AppointmentsApi(private val client: HttpClient) {
    suspend fun today(clinicId: String): List<AppointmentDto> =
        client.get("clinics/$clinicId/appointments") { parameter("date", "today") }.body()

    suspend fun cancel(id: String, idempotencyKey: String): AppointmentDto =
        client.post("appointments/$id/cancel") { header("Idempotency-Key", idempotencyKey) }.body()
}

@Serializable
data class AppointmentDto(
    val id: String,
    @SerialName("starts_at") val startsAt: Instant,      // ISO-8601 from the server
    val status: AppointmentStatusDto,
    val patient: PatientSummaryDto,
)

@Serializable
enum class AppointmentStatusDto {
    @SerialName("booked") BOOKED, @SerialName("cancelled") CANCELLED, @SerialName("done") DONE,
    UNKNOWN,                                              // safe fallback for new server values
}
```

- **DTOs ≠ domain models.** Map DTOs to domain models in the repository. Then server changes don't
  spread everywhere.
- **Unknown enum values:** an old app receiving a new status would crash on deserialization. Add a
  fallback (a custom serializer, or `coerceInputValues` with a default) and test it.
- **Sealed hierarchies** for polymorphic JSON: `@Serializable sealed interface` with a
  `classDiscriminator`. Plan for unknown types too.

---

## 3. Dates and times

```kotlin
// commonMain
class SlotFormatter(private val clock: Clock, private val timeZone: TimeZone) {   // inject both → testable
    fun isUpcoming(start: Instant) = start > clock.now()
    fun localTime(start: Instant): LocalDateTime = start.toLocalDateTime(timeZone)
}
// production: SlotFormatter(Clock.System, TimeZone.currentSystemDefault())
// clinic time: TimeZone.of("Africa/Cairo")
```

- Store and send **`Instant`** (UTC) for moments, and `LocalDate` / `LocalTime` for calendar
  concepts ("every day at 08:00"). This is the same rule as Phase 11 file 04 and Phase 2 file 07.
- `Instant` and `Clock` have been moving from kotlinx-datetime into the Kotlin standard library
  (`kotlin.time`). Check which one your versions use.
- **Formatting for display** (Arabic digits, localized month names): kotlinx-datetime has a format
  DSL, but locale-aware formatting is often best done per platform (`DateTimeFormatter` /
  `NSDateFormatter`) behind an interface, or in the UI layer.

---

## 4. Databases: Room KMP or SQLDelight

### Room KMP (Room 2.7+)
Good if your Android app already uses Room: most of the entities and DAOs move to `commonMain`
almost unchanged.

```kotlin
// commonMain
@Database(entities = [AppointmentEntity::class, OutboxEntity::class], version = 3)
@ConstructedBy(AppDatabaseConstructor::class)
abstract class AppDatabase : RoomDatabase() {
    abstract fun appointmentDao(): AppointmentDao
    abstract fun outboxDao(): OutboxDao
}

@Suppress("NO_ACTUAL_FOR_EXPECT")          // Room's KSP generates the actuals
expect object AppDatabaseConstructor : RoomDatabaseConstructor<AppDatabase>

@Dao
interface AppointmentDao {
    @Query("SELECT * FROM appointments WHERE clinicId = :clinicId ORDER BY startsAt")
    fun observeByClinic(clinicId: String): Flow<List<AppointmentEntity>>   // Flow or suspend in common code
    @Upsert suspend fun upsertAll(items: List<AppointmentEntity>)
}

fun buildDatabase(builder: RoomDatabase.Builder<AppDatabase>): AppDatabase = builder
    .setDriver(BundledSQLiteDriver())       // the same SQLite version on every platform
    .setQueryCoroutineContext(Dispatchers.IO)
    .addMigrations(MIGRATION_2_3)
    .build()
```

```kotlin
// androidMain
fun databaseBuilder(context: Context) = Room.databaseBuilder<AppDatabase>(
    context, context.getDatabasePath("medica.db").absolutePath)
// iosMain
fun databaseBuilder(): RoomDatabase.Builder<AppDatabase> {
    val dir = NSFileManager.defaultManager.URLForDirectory(NSDocumentDirectory, NSUserDomainMask, null, true, null)
    return Room.databaseBuilder<AppDatabase>(name = requireNotNull(dir?.path) + "/medica.db")
}
```

```kotlin
// build.gradle.kts of the shared module
dependencies {
    add("kspAndroid", libs.room.compiler)
    add("kspIosArm64", libs.room.compiler)
    add("kspIosSimulatorArm64", libs.room.compiler)
}
room { schemaDirectory("$projectDir/schemas") }   // export schemas and test migrations (Phase 5 file 03)
```

- In common code, DAO functions must be **suspend** or return **Flow**. Blocking DAOs aren't allowed
  outside Android.
- `BundledSQLiteDriver` ships its own SQLite, which gives consistent behavior (FTS, JSON functions)
  across OS versions, at a cost of about 1 MB.
- **Encryption at rest** (SQLCipher) is platform-specific. Check the current support for your
  driver, or encrypt sensitive columns yourself (Phase 8 file 02).

### SQLDelight
You write **SQL first** (`.sq` files), and it generates type-safe Kotlin.
- **Pros:** full control of SQL, mature on KMP for years, migrations as `.sqm` files verified at
  build time.
- **Cons:** a migration cost if you already use Room; a different mental model.
- Flows via `asFlow().mapToList(Dispatchers.IO)`.

**Choosing:** an existing Room app → Room KMP. A new project with SQL-heavy needs, or a team that
likes SQL → SQLDelight. Both are fine.

---

## 5. Key-value and secure storage

```kotlin
// commonMain
fun createDataStore(producePath: () -> String): DataStore<Preferences> =
    PreferenceDataStoreFactory.createWithPath(produceFile = { producePath().toPath() })   // okio Path
// androidMain: createDataStore { context.filesDir.resolve("settings.preferences_pb").absolutePath }
// iosMain:     createDataStore { documentDirectory() + "/settings.preferences_pb" }
```

- **One DataStore instance per file**, as a singleton from DI. Two instances for the same file
  corrupt the data.
- **DataStore isn't encrypted.** Keep tokens and secrets in secure storage:

```kotlin
// commonMain
interface SecureStore {
    suspend fun put(key: String, value: String)
    suspend fun get(key: String): String?
    suspend fun remove(key: String)
}
// androidMain: Keystore-backed (an AES-GCM key in AndroidKeyStore, values in DataStore/file) — Phase 8 file 02
// iosMain:     Keychain (SecItemAdd / SecItemCopyMatching) with kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly
```

- Choose the Keychain accessibility class carefully. `…ThisDeviceOnly` keeps tokens out of iCloud
  Keychain and out of backups restored to other devices.

---

## 6. Repositories, offline-first and sync in common code

```kotlin
// commonMain
class AppointmentRepository(
    private val api: AppointmentsApi,
    private val dao: AppointmentDao,
    private val outbox: OutboxDao,
    private val clock: Clock,
) {
    fun observeToday(clinicId: String): Flow<List<Appointment>> =
        dao.observeByClinic(clinicId).map { rows -> rows.map { it.toDomain() } }   // the DB is the source of truth

    suspend fun refresh(clinicId: String): Result<Unit> = runCatchingNonCancellation {
        val remote = api.today(clinicId)
        dao.upsertAll(remote.map { it.toEntity(fetchedAt = clock.now()) })
    }

    suspend fun cancel(id: String) {
        outbox.insert(OutboxEntity.cancel(id, idempotencyKey = uuid4()))   // write locally first
        dao.markCancelling(id)                                              // optimistic UI
        // a platform scheduler sends the outbox: WorkManager (Android) / BGTaskScheduler (iOS)
    }
}

// Don't catch CancellationException — that breaks structured concurrency (Phase 1 file 08)
suspend inline fun <T> runCatchingNonCancellation(block: () -> T): Result<T> =
    try { Result.success(block()) } catch (e: CancellationException) { throw e } catch (e: Throwable) { Result.failure(e) }
```

**Background sync is platform-specific:**
- `expect`/an interface `SyncScheduler` with **WorkManager** on Android and **BGTaskScheduler** (with
  background fetch limits) on iOS.
- iOS gives much less background time than Android, so design the sync to work mostly while the app
  is open, plus push-triggered refreshes.

The **logic** (outbox processing, conflict rules, retries with idempotency keys) stays in common code
and is tested once (Phase 4 file 07).

---

## 7. Errors and the Swift boundary (important)

- **Kotlin exceptions that cross into Swift crash the iOS app** unless they're declared.
  - For `suspend` functions called from Swift, only exceptions listed in **`@Throws(...)`** become
    Swift `Error`s. `CancellationException` is handled for you.
  - Any other exception **terminates the app**.
- **Better:** don't throw across the boundary at all. Return **sealed result types** from the
  public shared API:

```kotlin
sealed interface DataResult<out T> {
    data class Success<T>(val value: T) : DataResult<T>
    sealed interface Failure : DataResult<Nothing> {
        data object Offline : Failure
        data object Unauthorized : Failure
        data class Server(val code: Int, val message: String?) : Failure
        data class Validation(val fieldErrors: Map<String, String>) : Failure   // e.g. phone number errors
    }
}
```

- With **SKIE**, sealed interfaces become exhaustive Swift enums, and Flows become `AsyncSequence`s
  (file 01).
- **Map errors once** in the repository: Ktor exceptions → `Failure.Offline` / `Server` /
  `Unauthorized`. Never leak `ClientRequestException` to the UI layers on either platform.

---

## 8. DI in shared code

- **Koin** works everywhere and is the most common choice: modules in `commonMain`, plus platform
  modules for engines, database builders and secure storage.
- **kotlin-inject** and **Metro** do compile-time DI (generated code, errors at build time), which is
  closer to Hilt/Dagger in spirit.
- **Hilt stays on Android** if you like: the shared code exposes plain constructors or factory
  functions, and Hilt modules on Android call them. iOS wires them with Koin or by hand.

```kotlin
// commonMain
val dataModule = module {
    single { createHttpClient(get(), get(), get()) }
    single { AppointmentsApi(get()) }
    single { buildDatabase(get()) }
    single { get<AppDatabase>().appointmentDao() }
    single { AppointmentRepository(get(), get(), get(), Clock.System) }
}
expect val platformModule: Module   // engine, database builder, SecureStore, SyncScheduler
```

---

## Pitfalls

- `java.time`, Gson, Retrofit or `Context` leaking into the shared design (they block iOS).
- Throwing exceptions across the Swift boundary without `@Throws` (iOS crashes).
- Catching `CancellationException` in generic `runCatching`.
- Logging tokens with the Ktor `Logging` plugin.
- Retrying non-idempotent POSTs without idempotency keys.
- No fallback for unknown enum values from the server.
- Two DataStore instances for one file; tokens in DataStore without encryption.
- Blocking DAO functions in common code.
- Assuming iOS background sync works like WorkManager.

---

## Interview questions

1. Which libraries make up a typical KMP data layer, and what do they replace on Android?
2. How do you configure Ktor client engines per platform, and why?
3. How does Ktor's bearer auth refresh work?
4. Room KMP vs SQLDelight: how do you choose?
5. Why do Kotlin exceptions crash iOS apps, and how do you design the shared API to avoid it?
6. How do you store tokens securely in a KMP app?
7. How would you implement offline sync with shared logic but platform schedulers?
8. How do you make time-dependent shared code testable?

---

## Exercises

1. **Shared API client.** Create `:shared:network` with Ktor (OkHttp/Darwin engines), JSON
   configuration, auth refresh, retries and sanitized logging. Call one real MedicaLab endpoint from
   both apps.
2. **Room KMP.** Move the appointments entity and DAO to `commonMain` with `BundledSQLiteDriver`,
   schema export and one migration test. Run it on Android and the iOS simulator.
3. **Result types.** Design `DataResult` for the shared API, including validation errors (for
   example the phone validation errors from Pro's signup), and consume it from SwiftUI with SKIE as an
   exhaustive `switch`.
4. **Secure store.** Implement `SecureStore` with the Keystore on Android and the Keychain on iOS.
   Write a small contract test that runs on both.
5. **Outbox.** Implement a shared outbox for appointment cancellation, with idempotency keys, and
   platform schedulers (WorkManager and BGTaskScheduler).

---

## Resources (with what you'll learn there)

### Official documentation
- **Ktor client: Engines / Auth / Retry / Logging / Testing**: https://ktor.io/docs/client-engines.html and https://ktor.io/docs/client-bearer-auth.html
  - Engine choices per platform, bearer token refresh, retry policies, and `MockEngine`.
- **kotlinx.serialization guide**: https://github.com/Kotlin/kotlinx.serialization/blob/master/docs/serialization-guide.md
  - JSON configuration, polymorphism, custom serializers, and handling unknown values.
- **kotlinx-datetime**: https://github.com/Kotlin/kotlinx-datetime
  - `Instant`, `LocalDateTime`, time zones, formatting, and the move of `Instant`/`Clock` into
    `kotlin.time`.
- **Room (Kotlin Multiplatform)**: https://developer.android.com/kotlin/multiplatform/room
  - Setting up Room in KMP, database builders per platform, drivers, and KSP configuration.
- **SQLDelight**: https://sqldelight.github.io/sqldelight/
  - Multiplatform setup, drivers, migrations and coroutines extensions.
- **DataStore (Kotlin Multiplatform)**: https://developer.android.com/kotlin/multiplatform/datastore
  - Creating DataStore with okio paths on each platform.
- **Kotlin/Native: Interop with Swift/Objective-C (exceptions, @Throws)**: https://kotlinlang.org/docs/native-objc-interop.html#errors-and-exceptions
  - How Kotlin exceptions map to Swift errors, and why undeclared ones crash.
- **Koin for Kotlin Multiplatform**: https://insert-koin.io/docs/reference/koin-mp/kmp
  - Common and platform modules, and starting Koin on iOS.
- **Apple: Keychain services** and **BGTaskScheduler**: https://developer.apple.com/documentation/security/keychain_services and https://developer.apple.com/documentation/backgroundtasks/bgtaskscheduler
  - Secure storage and background tasks on iOS.

### Samples and articles (search by exact title)
- **"KMP-App-Template"** and **"kotlinconf-app"** (github.com/Kotlin)
  - Official sample apps with Ktor, serialization, storage, Koin and shared ViewModels.
- **"Confetti"** (github.com/joreilly/Confetti) and **"PeopleInSpace"** (John O'Reilly)
  - Real KMP apps covering many libraries and targets. Great for seeing how pieces fit.
- **"Room for KMP: getting started"** (Android Developers blog / Medium)
  - The announcement and a walkthrough of Room's multiplatform support.
- **"Error handling in Kotlin Multiplatform for iOS"** (Touchlab blog)
  - Patterns for `@Throws`, sealed results and crash-safe APIs.
- **Kermit** (Touchlab): https://kermit.touchlab.co/
  - Multiplatform logging with Crashlytics integration.

---

## Checklist

- [ ] My shared networking uses Ktor with per-platform engines, auth refresh, retries and safe logging
- [ ] I use kotlinx-serialization and kotlinx-datetime with safe defaults and injected clocks
- [ ] My database runs on both platforms (Room KMP or SQLDelight) with migrations tested
- [ ] Tokens live in platform secure storage; DataStore has one instance per file
- [ ] My public shared API returns sealed results instead of throwing across the Swift boundary
- [ ] Sync logic is shared, while scheduling is per platform

## My notes

_Write your 5-line summary here after finishing the file._
