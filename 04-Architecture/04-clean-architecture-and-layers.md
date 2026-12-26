# Clean Architecture and Layering

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01–03

## Why it matters

Layers decide where code goes, which decides:
- what you can test without a device,
- what breaks when the backend changes its JSON,
- whether two developers can work in parallel.

Your two apps are a live comparison (Pro is mostly package-by-feature, the patient app more
mixed). Seniors are expected to explain the trade-offs, not just draw the Clean Architecture
circle.

---

## 1. Google's recommended architecture

```
┌──────────────────────────────────────────────┐
│ UI layer: composables + ViewModels (state)   │
└──────────────────┬───────────────────────────┘
                   │ depends on
┌──────────────────▼───────────────────────────┐
│ Domain layer (OPTIONAL): use cases           │
└──────────────────┬───────────────────────────┘
                   │
┌──────────────────▼───────────────────────────┐
│ Data layer: repositories + data sources      │
│   (API, Room, DataStore, files)              │
└──────────────────────────────────────────────┘
```

- **Data layer:** owns app data and business rules about data (caching, merging, conflict
  resolution). Repositories are the public API, and data sources (`AppointmentRemoteDataSource`,
  `AppointmentDao`) are internal details.
- **Domain layer:** optional. Use cases encapsulate business logic **reused by several
  ViewModels**, or complex enough to deserve isolation.
- **UI layer:** displays data and handles user interaction (file 03).

Dependencies point **downward**: UI → domain → data. Data never knows about the UI.

---

## 2. Uncle Bob's Clean Architecture

```
        ┌─────────────────────────────────┐
        │ Frameworks & drivers            │  (Android, Retrofit, Room, Compose)
        │   ┌─────────────────────────┐   │
        │   │ Interface adapters      │   │  (ViewModels, repositories impl, mappers)
        │   │   ┌─────────────────┐   │   │
        │   │   │ Use cases       │   │   │  (application business rules)
        │   │   │  ┌───────────┐  │   │   │
        │   │   │  │ Entities  │  │   │   │  (enterprise business rules)
        │   │   │  └───────────┘  │   │   │
        │   │   └─────────────────┘   │   │
        │   └─────────────────────────┘   │
        └─────────────────────────────────┘
```

**The Dependency Rule:** source code dependencies point **inward only**. Inner circles know
nothing about outer ones. The domain defines interfaces (`AppointmentRepository`), and the outer
data layer implements them. That's dependency inversion (file 01).

### How it differs from Google's version

| | Clean Architecture (strict) | Google's guide |
|---|---|---|
| Center | Domain (entities + use cases) | Data layer is the foundation |
| Repository interfaces | owned by domain | often a concrete class in data. Interfaces when needed |
| Domain layer | mandatory | optional |
| Domain module | pure Kotlin, no Android | can depend on data |

Many teams use a hybrid: repository **interfaces in domain** (or a `:core:data` API module),
implementations in data, and use cases only where they add value.

---

## 3. Repositories done right

A repository is **not** a pass-through to Retrofit. Its responsibilities:

1. **Expose data** to the rest of the app as domain models (`Flow<List<Appointment>>`).
2. **Own the single source of truth**: usually the local DB for offline-capable data (file 07).
3. **Resolve conflicts** between sources (cache vs network).
4. **Hide sources**: callers don't know if data came from network, DB or memory.
5. **Contain data business logic**: caching policy, pagination, deduplication.

```kotlin
class AppointmentRepositoryImpl @Inject constructor(
    private val api: AppointmentApi,
    private val dao: AppointmentDao,
    @IoDispatcher private val io: CoroutineDispatcher,
) : AppointmentRepository {

    override fun observeUpcoming(): Flow<List<Appointment>> =
        dao.observeUpcoming().map { entities -> entities.map { it.toDomain() } }   // DB is the source of truth

    override suspend fun refresh(): Result<Unit> = withContext(io) {
        runCatching {
            val remote = api.upcoming()                       // DTOs
            dao.replaceUpcoming(remote.map { it.toEntity() }) // write to the SSOT; observers update automatically
        }
    }
}
```

### Three model types and mappers

| Model | Lives in | Shape driven by |
|---|---|---|
| **DTO** (`AppointmentDto`) | data/remote | the backend JSON (nullable fields, snake_case, strings for dates) |
| **Entity** (`AppointmentEntity`) | data/local | the DB schema |
| **Domain** (`Appointment`) | domain | the business: non-null, typed (`Instant`, `AppointmentId`, enums) |
| **UI model** (`AppointmentUi`) | ui | display: formatted strings, stable types |

```kotlin
fun AppointmentDto.toDomain(): Appointment = Appointment(
    id = AppointmentId(id ?: error("Appointment without id")),
    start = Instant.parse(startsAt),
    status = AppointmentStatus.fromApi(status),     // unknown values → Unknown, not a crash
    doctor = doctor.toDomain(),
)
```

Is this "too many models"? For small apps, you can skip entities or UI models. But **never let
DTOs leak into the UI**: a backend rename should break only the mapper.

---

## 4. Use cases: when they help and when they're boilerplate

```kotlin
class GetBookableSlotsUseCase @Inject constructor(
    private val schedule: ScheduleRepository,
    private val appointments: AppointmentRepository,
    private val clock: Clock,
) {
    suspend operator fun invoke(doctorId: DoctorId, date: LocalDate): List<Slot> {
        val workingHours = schedule.workingHours(doctorId, date)
        val booked = appointments.bookedSlots(doctorId, date)
        val now = clock.instant()
        return workingHours.slots(duration = 30.minutes)
            .filterNot { it in booked }
            .filter { it.start > now + 1.hours }          // business rule: book at least 1h ahead
    }
}
```

✅ **Useful when:**
- logic combines several repositories,
- it's reused by several ViewModels (booking from doctor profile and from search),
- it contains business rules worth testing alone,
- it moves heavy logic off a ViewModel.

❌ **Boilerplate when:** `class GetDoctorUseCase(repo) { operator fun invoke(id) = repo.doctor(id) }`.
That's a middle man (file 01) and adds a file and an indirection for nothing.

A pragmatic rule: **allow ViewModels to call repositories directly**, and add use cases when one
of the "useful" conditions appears. Some teams enforce "always use cases" for consistency. That's
a valid team decision, but know the cost.

Conventions:
- name them as **verb + noun + UseCase**,
- one public `operator fun invoke`,
- stateless,
- inject a `Clock` instead of calling `Instant.now()`, which makes them testable.

---

## 5. Error handling across layers

### Where errors come from
- **Network:** no connection, timeout, 4xx/5xx, malformed JSON.
- **Database:** constraint violations, migrations, disk full.
- **Domain/validation:** "slot already taken", "invalid phone".
- **Programming errors:** bugs (`IllegalStateException`). These should crash or be reported, not
  be shown as "Something went wrong".

### A typed error model

```kotlin
sealed interface DataError {
    sealed interface Network : DataError {
        data object NoConnection : Network
        data object Timeout : Network
        data object Unauthorized : Network                  // → logout flow
        data class Server(val code: Int) : Network
        data class Api(val code: String, val message: String?) : Network   // backend business error
    }
    sealed interface Local : DataError { data object DiskFull : Local }
}

sealed interface BookingError {
    data object SlotTaken : BookingError
    data object TooLate : BookingError
    data class Data(val error: DataError) : BookingError
}
```

### Results vs exceptions

```kotlin
// Kotlin's Result<T> (Throwable-based) or your own typed Result:
sealed interface Outcome<out T, out E> {
    data class Success<T>(val value: T) : Outcome<T, Nothing>
    data class Failure<E>(val error: E) : Outcome<Nothing, E>
}
```

Guidelines:
- **Catch exceptions at the boundary** (the data source/repository) and convert them to typed
  errors. Inner layers work with values.
- **Don't swallow `CancellationException`.** `runCatching` catches it too, which breaks
  structured concurrency. Rethrow it:

  ```kotlin
  suspend inline fun <T> safeCall(block: () -> T): Outcome<T, DataError> = try {
      Outcome.Success(block())
  } catch (e: CancellationException) { throw e }
    catch (e: IOException) { Outcome.Failure(DataError.Network.NoConnection) }
    catch (e: HttpException) { Outcome.Failure(e.toDataError()) }
  ```

- **Map errors to UI messages in the UI layer** (`BookingError.toUiText()`), not in the data
  layer.
- Programming errors (`IllegalStateException`, NPE) shouldn't be converted to user messages
  silently. Let them crash in debug and report them to Crashlytics.
- Libraries like **Arrow** (`Either`, `Raise`) give a complete typed-error toolkit. Kotlin 2.x is
  also exploring "rich errors" (union error types) for the language. Watch that space.

---

## 6. Package by feature vs package by layer

```
Package by layer                          Package by feature
com.app                                   com.app
├── ui/                                   ├── clinics/
│   ├── clinics/                          │   ├── data/   (ClinicApi, ClinicRepositoryImpl, dto)
│   └── appointments/                     │   ├── domain/ (Clinic, GetClinicsUseCase)
├── data/                                 │   └── presentation/ (ClinicsScreen, ClinicsViewModel)
│   ├── clinics/                          ├── appointments/
│   └── appointments/                     │   └── …
└── domain/                               └── core/ (network, database, designsystem, common)
```

| | By layer | By feature |
|---|---|---|
| Finding everything about "clinics" | 3 places | 1 folder |
| Deleting a feature | hunt in every layer | delete a folder |
| Visibility | everything must be public across packages | `internal` inside the feature (with modules) |
| Shared concepts | natural | goes in `core` |
| Scales to modules | poorly | directly maps to feature modules (file 06) |

**Package by feature, with layers inside each feature**, is the modern consensus. Pro's structure
(`clinics/presentation/components`, `create_clinic/presentation`) follows it. That's a good
example to point to in interviews.

---

## 7. Enforcing the rules

Architecture decays without enforcement:
- **Modules** (file 06): the compiler enforces dependencies. A `:core:domain` module without
  Android dependencies physically can't import Retrofit.
- **Konsist** (Kotlin architecture linter): tests like "classes ending with `ViewModel` must not
  depend on `..data.remote..`".
- **Detekt** custom rules, **Lint** checks.
- **ArchUnit** (JVM) for Java/Kotlin bytecode rules.
- **Code review checklists** and ADRs (Phase 15).

```kotlin
// Konsist example (runs as a unit test)
@Test fun `presentation does not depend on data`() {
    Konsist.scopeFromProject().assertArchitecture {
        val presentation = Layer("Presentation", "..presentation..")
        val domain = Layer("Domain", "..domain..")
        val data = Layer("Data", "..data..")
        presentation.dependsOn(domain)
        data.dependsOn(domain)
        domain.dependsOnNothing()
    }
}
```

---

## Pitfalls

1. DTOs used directly in Compose UI.
2. Pass-through use cases for every repository method.
3. Repositories that are only Retrofit wrappers (no SSOT, no mapping, no error handling).
4. `runCatching` swallowing `CancellationException`.
5. Error messages (strings) created in the data layer.
6. Domain code depending on Android (`Context`, `Uri`, `Log`).
7. `Instant.now()` and `UUID.randomUUID()` scattered in business logic (untestable). Inject `Clock`
   and ID generators.
8. Architecture rules that exist only in someone's head.

---

## Interview questions

1. Describe Google's recommended architecture. Why is the domain layer optional?
2. What's the Dependency Rule? How does dependency inversion enable it?
3. What are a repository's responsibilities?
4. Why separate DTOs, entities, domain and UI models? When is that overkill?
5. When does a use case add value?
6. How do you handle errors across layers? Exceptions or Result types?
7. Why must you rethrow `CancellationException`?
8. Package by feature vs package by layer?
9. How do you enforce architecture rules automatically?

---

## Exercises

1. **Dependency graph.** Draw the dependencies of one MedicaProf feature (UI → ViewModel →
   repository → API/DB). Mark every violation (DTO in UI, Context in ViewModel, etc.).
2. **Error model.** Design `DataError` + one feature error type. Apply it to one feature end to
   end, including `toUiText()` mappings in EN/AR/FR.
3. **Konsist.** Add a Konsist test to Pro enforcing "presentation doesn't import data.remote".
   See what fails.
4. **ADR.** Write an ADR: "Package by feature for the patient app", with context, options,
   decision, and consequences.
5. **Use case audit.** List the use cases in one app and mark each as "adds value" or
   "pass-through". Propose removing or merging the pass-through ones.

---

## Resources (with what you'll learn there)

### Official documentation
- **Guide to app architecture**: https://developer.android.com/topic/architecture
  - The layers and principles (separation of concerns, driving UI from data models, SSOT, UDF).
- **Data layer**: https://developer.android.com/topic/architecture/data-layer
  - Repositories, data sources, SSOT, threading, error handling, caching policies, and testing.
- **Domain layer**: https://developer.android.com/topic/architecture/domain-layer
  - Use cases: naming, dependencies, lifecycle, threading, combining repositories, when to skip
    them.
- **Offline-first app** (also the data layer's preferred pattern): https://developer.android.com/topic/architecture/data-layer/offline-first
  - The local DB as SSOT, and read/write strategies (file 07).
- **Konsist**: https://docs.konsist.lemonappdev.com/
  - Architecture assertions and declaration checks for Kotlin, run as unit tests.

### Books
- **Clean Architecture** (Robert C. Martin, 2017)
  - The Dependency Rule, boundaries, component principles (REP, CCP, CRP), and "the database is a
    detail".
- **Domain-Driven Design Distilled** (Vaughn Vernon)
  - Bounded contexts, ubiquitous language, aggregates. A short intro to DDD concepts that inform
    domain layers.
- **Get Your Hands Dirty on Clean Architecture, 2nd ed.** (Tom Hombergs)
  - Hexagonal (ports and adapters) architecture with practical code and enforcement.
  - JVM-based and applicable to Kotlin.

### Articles and talks (search by exact title)
- **"The Clean Architecture"**, Robert C. Martin, blog.cleancoder.com (2012)
  - The original article with the concentric circle diagram and the Dependency Rule.
- **"Hexagonal architecture"**, Alistair Cockburn (alistair.cockburn.us)
  - Ports and adapters: the idea Clean Architecture builds on.
- **"Rethinking the Android domain layer"** / **"Use cases in Android: are they worth it?"**,
  *ProAndroidDev* (Medium)
  - The debate about pass-through use cases, with practical guidelines.
- **"Kotlin and Exceptions"**, Roman Elizarov (elizarov.medium.com)
  - When to use exceptions vs result values in Kotlin, from the former Kotlin project lead.
  - Essential reading on Kotlin error handling philosophy.
- **"Error handling in Android with sealed classes"**, *ProAndroidDev* (Medium)
  - Typed errors from network to UI, mapping, and testing.
- **"Package by feature, not layer"**, Philip Hauer (phauer.com)
  - Clear arguments and diagrams for feature packaging.

---

## Checklist

- [ ] I can explain Google's layers and Clean Architecture's Dependency Rule
- [ ] I designed and applied a typed error model
- [ ] I audited use cases and removed pass-through ones (or justified them)
- [ ] I added an automated architecture rule
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
