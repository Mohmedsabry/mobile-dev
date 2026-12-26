# Design Patterns in Kotlin

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** file 01, Phase 1

## Why it matters

Design patterns are **named solutions to recurring problems**. Knowing them helps you:
- recognize structure in code you read (Retrofit is a proxy, OkHttp interceptors are a chain of
  responsibility, Compose `Modifier` is a decorator chain),
- communicate in reviews ("let's use a strategy here"),
- avoid reinventing things badly.

Kotlin's features (first-class functions, `object`, delegation, sealed classes, default args)
make many classic patterns **one-liners or unnecessary**. Knowing which ones is part of mastery.

---

## 1. Creational patterns

### Factory

Hides which concrete type gets created.

```kotlin
sealed interface PaymentMethod { … }

// Factory function (Kotlin-idiomatic: a function, or companion `invoke`/`from`)
fun PaymentMethod(dto: PaymentMethodDto): PaymentMethod = when (dto.type) {
    "card" -> Card(dto.last4!!, dto.brand!!)
    "wallet" -> Wallet(dto.phone!!)
    else -> Unknown(dto.type)
}
```

Kotlin conventions:
- top-level factory functions named like the type (`MutableStateFlow(0)`, `CoroutineScope(…)`),
- companion `from()`/`of()`,
- `ViewModelProvider.Factory` (Android).

**Abstract Factory** creates families of related objects (light/dark component sets). It's rare
in apps.

### Builder

In Java, builders avoid telescoping constructors. In Kotlin, **named + default arguments** and
**`copy`** usually replace them:

```kotlin
data class SearchQuery(val text: String = "", val specialty: String? = null, val city: String? = null, val page: Int = 1)
val q = SearchQuery(text = "cardio", city = "Cairo")
```

Builders are still useful for **DSLs** (`buildList { }`, `buildString { }`, Ktor/Gradle config),
for step-by-step construction with validation, and for Java interop (`OkHttpClient.Builder()`,
`Retrofit.Builder()`).

```kotlin
val request = buildRequest {          // type-safe builder with lambda with receiver
    url("https://api.medicaprof.com/doctors")
    header("Accept-Language", "ar")
}
```

### Singleton

```kotlin
object Analytics { fun log(event: String) { … } }     // thread-safe, lazily initialized by the JVM
```

The problem with singletons is **global state + hidden dependencies**:
- tests can't replace them,
- state leaks between tests,
- callers don't declare they depend on them.

Prefer **DI-scoped singletons** (`@Singleton` in Hilt): one instance, but injected through
constructors, so tests can swap in fakes. Keep `object` for stateless utilities and constants.

### Prototype
Clone an existing object. In Kotlin that's `data class copy()`. You use it every day for UI state:
`state.copy(isLoading = false)`.

---

## 2. Structural patterns

### Adapter
Converts one interface into another that clients expect.
- **Mappers** (`AppointmentDto.toDomain()`) are adapters between layers.
- `RecyclerView.Adapter` adapts data to views.
- Retrofit **CallAdapter** / **Converter** adapt calls to `suspend`/`Flow` and JSON to objects.
- Wrapping a callback API in `suspendCancellableCoroutine` or `callbackFlow` adapts callbacks to
  coroutines.

### Decorator
Adds behavior by wrapping an object with the **same interface**.

```kotlin
class CachingDoctorRepository(private val delegate: DoctorRepository, private val cache: Cache) :
    DoctorRepository by delegate {                         // Kotlin delegation: forward everything…
    override suspend fun doctor(id: String): Doctor =      // …override only what you decorate
        cache.get(id) ?: delegate.doctor(id).also { cache.put(id, it) }
}
```

Examples you already use:
- OkHttp **interceptors** (logging, auth headers),
- Compose **Modifier** chains,
- `BufferedInputStream(FileInputStream(f))`.

### Facade
Gives a simple interface over a complex subsystem. A `MediaUploader` hiding compression, chunking,
retries and progress is one, and so is `WorkManager` over JobScheduler/AlarmManager. Repositories
often act as facades over API + DB + cache.

### Proxy
Same interface, controls access: lazy loading, remote calls, access checks, caching.
**Retrofit** generates a dynamic proxy that turns interface method calls into HTTP requests.
`by lazy` is a tiny virtual proxy.

### Composite
Treats individual objects and groups uniformly (trees). The **Compose UI tree**, the View
hierarchy and nested menus are composites.

### Bridge / Flyweight (know the names)
- **Bridge** separates an abstraction from its implementation (for example `Shape` × `Renderer`).
- **Flyweight** shares immutable instances: string interning, cached `Typeface`s, `Color`
  constants.

---

## 3. Behavioral patterns

### Strategy
Interchangeable algorithms behind one interface. In Kotlin, **a function type is a strategy**:

```kotlin
// Classic
interface SortStrategy { fun sort(doctors: List<Doctor>): List<Doctor> }

// Kotlin: function values
enum class DoctorSort(val comparator: Comparator<Doctor>) {
    Rating(compareByDescending { it.rating }),
    Price(compareBy { it.fee }),
    Distance(compareBy { it.distanceKm }),
}
val sorted = doctors.sortedWith(selectedSort.comparator)
```

Good for:
- sorting and filtering options,
- pricing rules,
- retry policies,
- feature-flagged behavior.

### Observer
Subscribers get notified when a subject changes. **Flow/StateFlow**, `LiveData`, Compose
`State`, listeners and broadcast receivers are all observers. Modern Android is built on it.
Watch out for **lifecycle-aware subscription** (`collectAsStateWithLifecycle`,
`repeatOnLifecycle`) to avoid leaks.

### State
An object changes behavior when its internal state changes. In Kotlin this means **sealed
classes + a reducer**:

```kotlin
sealed interface BookingState {
    data object SelectingSlot : BookingState
    data class Confirming(val slot: Slot) : BookingState
    data class Paying(val slot: Slot, val amount: Money) : BookingState
    data class Booked(val appointmentId: AppointmentId) : BookingState
    data class Failed(val reason: BookingError, val previous: BookingState) : BookingState
}

sealed interface BookingEvent {
    data class SlotPicked(val slot: Slot) : BookingEvent
    data object Confirmed : BookingEvent
    data class PaymentSucceeded(val id: AppointmentId) : BookingEvent
    data class PaymentFailed(val error: BookingError) : BookingEvent
    data object Back : BookingEvent
}

fun reduce(state: BookingState, event: BookingEvent): BookingState = when (state) {
    is BookingState.SelectingSlot -> when (event) {
        is BookingEvent.SlotPicked -> BookingState.Confirming(event.slot)
        else -> state                                   // invalid events ignored
    }
    is BookingState.Confirming -> when (event) {
        BookingEvent.Confirmed -> BookingState.Paying(state.slot, priceOf(state.slot))
        BookingEvent.Back -> BookingState.SelectingSlot
        else -> state
    }
    is BookingState.Paying -> when (event) {
        is BookingEvent.PaymentSucceeded -> BookingState.Booked(event.id)
        is BookingEvent.PaymentFailed -> BookingState.Failed(event.error, state)
        else -> state
    }
    is BookingState.Booked -> state
    is BookingState.Failed -> if (event == BookingEvent.Back) state.previous else state
}
```

Benefits:
- **impossible states are unrepresentable** (no `slot == null && isPaying == true`),
- transitions are a **pure function** you can unit test exhaustively.

### Command
Encapsulates a request as an object, which enables undo/redo, queues, logging and retries. The
**outbox** pattern (file 07) stores commands like `CreateNote(id, text)` to send later. UI
**events/intents** in MVI are commands.

### Template Method
A base class defines an algorithm skeleton, and subclasses fill in steps (`Activity` lifecycle
callbacks, `Worker.doWork()`). In Kotlin, prefer passing **functions** (higher-order functions)
over inheritance:

```kotlin
suspend fun <T> withRetry(times: Int = 3, block: suspend () -> T): T { … }   // skeleton + hole
```

### Chain of Responsibility
A request passes along a chain of handlers. Each one handles it or passes it on. **OkHttp
interceptors** are the textbook example:

```kotlin
class AuthInterceptor(private val tokens: TokenStore) : Interceptor {
    override fun intercept(chain: Interceptor.Chain): Response {
        val request = chain.request().newBuilder()
            .header("Authorization", "Bearer ${tokens.access}")
            .build()
        return chain.proceed(request)     // pass to the next handler
    }
}
```

Touch event dispatch (child → parent) and Compose pointer event consumption follow this pattern
too.

### Visitor, Mediator, Memento, Iterator (know them)
- **Visitor:** operations over a closed type hierarchy. In Kotlin, sealed + `when` usually replaces
  it.
- **Mediator:** components communicate through a central object. A ViewModel mediates between
  screen components.
- **Memento:** save and restore state snapshots. `SavedStateHandle` and `rememberSaveable` are
  mementos.
- **Iterator:** `Iterator`/`Sequence`. Kotlin's `sequence { yield() }` builds one with coroutines.

---

## 4. Patterns Kotlin makes trivial

| Classic pattern | Kotlin feature |
|---|---|
| Singleton | `object` |
| Builder | named/default args, `copy`, DSL builders |
| Prototype | `copy()` |
| Strategy / Command / Template method | function types and lambdas |
| Decorator / Delegation | `class X(d: I) : I by d` |
| Observer | Flow / StateFlow |
| State | sealed classes + `when` |
| Visitor | sealed + exhaustive `when` |
| Iterator | `sequence { }` |
| Lazy proxy | `by lazy` |
| Null object | nullable types + `?:`, or a `data object Empty` subtype |

---

## 5. Android architecture patterns

| Pattern | What it is | Where it lives |
|---|---|---|
| **Repository** | single entry point to data. Hides sources (API, DB, cache), owns the source of truth | data layer (file 04) |
| **Mapper** | converts between models (DTO ↔ entity ↔ domain ↔ UI) | data/UI boundaries |
| **Use case / interactor** | one business operation reusable across ViewModels | domain layer (optional) |
| **State holder / reducer** | turns events into new immutable state | ViewModel or plain class (file 03) |
| **Service locator** | a registry you ask for dependencies (`ServiceLocator.get<Repo>()`) | Koin-style, legacy code. Hides dependencies; prefer constructor injection |
| **Unit of work / transaction** | group DB writes atomically | Room `@Transaction`, `withTransaction` |

---

## 6. Anti-patterns

- **God object:** a 1,000-line ViewModel or `Utils` that everyone depends on.
- **Service locator everywhere:** hidden dependencies, runtime crashes instead of compile errors.
- **Premature abstraction / pattern-itis:** factories of strategies of builders for a feature with
  one variant. Patterns should **emerge** from real needs.
- **Anemic domain model:** data classes with no behavior, and all rules scattered in ViewModels.
  Put rules like `appointment.canCancel(now)` on the model.
- **Singleton with mutable state:** global state, test pollution, race conditions.
- **Event bus for everything** (old EventBus/Otto): invisible control flow. Flows with clear
  owners are better.
- **Golden hammer:** using the pattern you just learned everywhere.

---

## Pitfalls

1. Implementing Java-style builders in Kotlin.
2. `object` singletons with state that tests can't reset.
3. Inheritance-based template methods where a function parameter would do.
4. Strategy interfaces with one implementation (YAGNI).
5. State machines as multiple booleans instead of sealed classes.
6. Repositories that are pure pass-through to the API (no source of truth, no mapping).

---

## Interview questions

1. Which classic patterns does Kotlin make unnecessary, and which language features replace them?
2. Explain decorator vs proxy vs adapter with Android examples.
3. How do OkHttp interceptors implement chain of responsibility?
4. Why are singletons problematic? What's the alternative?
5. Model a booking flow as a state machine. How do you test it?
6. What's the difference between a service locator and dependency injection?
7. What's an anemic domain model?
8. Which patterns does Retrofit use internally?

---

## Exercises

1. **Booking state machine.** Implement the `BookingState` reducer above with your real booking
   steps. Write a unit test for every valid transition and for ignored invalid events.
2. **Strategy refactor.** Find a `when`-heavy function (sorting, filtering, formatting by type)
   and refactor it to an enum-with-lambdas or map of strategies. Compare readability honestly.
3. **Name the patterns.** Find five patterns already used in MedicaProf or Pro (repositories,
   interceptors, mappers, Modifier chains, observers). Write where and why.
4. **Decorator with `by`.** Write a `LoggingRepository` decorator using Kotlin delegation that logs
   timing for every call. Inject it only in debug builds via Hilt.

---

## Resources (with what you'll learn there)

### Books
- **Design Patterns: Elements of Reusable Object-Oriented Software** (Gamma, Helm, Johnson,
  Vlissides, "Gang of Four", 1994)
  - The original 23 patterns with intent, motivation, structure and consequences.
  - Dense: use it as a reference.
- **Head First Design Patterns, 2nd ed.** (Freeman & Robson)
  - A friendly, visual introduction to the main patterns with OO principles. Good first read.
- **Kotlin Design Patterns and Best Practices, 3rd ed.** (Alexey Soshin, Packt)
  - Each GoF pattern rewritten in idiomatic Kotlin, plus functional and concurrency patterns with
    coroutines.

### Online references
- **Refactoring Guru: Design Patterns**: https://refactoring.guru/design-patterns
  - An illustrated explanation of every GoF pattern: problem, solution, structure, pros and cons,
    and relationships between patterns. Has Kotlin examples.
- **Kotlin docs: Delegation**: https://kotlinlang.org/docs/delegation.html
  - Class delegation (`by`) as a built-in decorator/composition tool, and overriding delegated
    members.
- **Kotlin docs: Type-safe builders**: https://kotlinlang.org/docs/type-safe-builders.html
  - Building DSLs with lambdas with receivers and `@DslMarker`.
- **OkHttp interceptors**: https://lysine.dev/okhttp/features/interceptors/
  - Application vs network interceptors, and the chain. A real-world chain of responsibility.

### Articles and talks (search by exact title)
- **"Design Patterns in Kotlin"**, Dbacinski (GitHub: dbacinski/Design-Patterns-In-Kotlin)
  - Short idiomatic Kotlin implementations of each pattern side by side. Great quick reference.
- **"Replacing design patterns with Kotlin features"**, *ProAndroidDev* (Medium)
  - How lambdas, delegation, sealed classes and objects simplify classic patterns.
- **"Finite state machines in Android with Kotlin sealed classes"**, *ProAndroidDev* (Medium)
  - Modeling screen flows as FSMs, reducer testing, and Tinder's StateMachine library as an
    example.
- **"Service Locator is an Anti-Pattern"**, Mark Seemann (blog.ploeh.dk)
  - Why hidden dependencies hurt maintainability. The canonical argument for constructor injection.

---

## Checklist

- [ ] I can implement each main pattern idiomatically in Kotlin
- [ ] I built and tested a booking state machine
- [ ] I identified patterns in my own apps
- [ ] I can explain why singletons and service locators are risky
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
