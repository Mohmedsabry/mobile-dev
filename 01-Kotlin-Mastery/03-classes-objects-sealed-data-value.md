# Classes in Depth: Data, Sealed, Value, Objects, Enums

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01–02

## Why it matters

Modeling is the most important design skill. The right class kind makes invalid states impossible,
gives free equality and copying, and lets the compiler check your `when`s. The wrong one gives
mutable shared state, broken `equals` and Compose recomposition storms.

---

## 1. Class basics most people half-know

### Final by default

Kotlin classes and members are `final` unless marked `open`. That's deliberate ("design for
inheritance or prohibit it"). Consequences:
- Mocking frameworks need special support (MockK handles it; Mockito needs `mockito-inline`).
- Spring and Hibernate need the `kotlin-allopen` / `kotlin-spring` / `kotlin-jpa` compiler plugins.

### Constructors and initialization order

```kotlin
class Clinic(val name: String, rawHours: String) {   // primary constructor
    val hours: List<String> = rawHours.split(",")     // property initializer
    init { require(name.isNotBlank()) { "Clinic name required" } }  // init block
    val isOpenLate = hours.any { it > "18:00" }       // runs AFTER the init above
    constructor(name: String) : this(name, "")       // secondary must delegate to primary
}
```

Property initializers and `init` blocks run **top to bottom**, in source order. Reading a property
declared *below* the current line gives its default value (`null`/`0`), even for non-null types.
The compiler
blocks a direct read, but not one hidden inside a function call. That's a classic NPE trap:

```kotlin
class Broken {
    // init { println(text.length) }   // ❌ compile error: variable 'text' must be initialized
    init { printLength() }             // compiles, then crashes with an NPE: `text` is still null
    val text = "hello"
    private fun printLength() = println(text.length)
}
```

### Calling open members from constructors

If a base class constructor calls an `open` function overridden in a subclass, the override runs
**before** the subclass's properties are initialized. Never call open members from `init`.

### Visibility

| Modifier | Visible to |
|---|---|
| `public` (default) | everyone |
| `internal` | the same **module** (Gradle module): great for hiding implementation in `newdesign` |
| `protected` | subclasses (not the whole package like in Java) |
| `private` | the class, or the file for top-level declarations |

`internal` names are mangled in bytecode (`foo$moduleName`). Java can technically call them, but
they're ugly to call. That's intentional.

---

## 2. Data classes

```kotlin
data class Doctor(val id: String, val name: String, val specialty: String)
```

The compiler generates `equals`, `hashCode`, `toString`, `copy` and `componentN()` from the
**primary constructor properties only**.

### Rules and advice

1. **Make all properties `val`.** A mutable data class used as a `HashMap` key or in a `Set` breaks
   when it mutates, because its hash changes and the entry becomes unreachable.
2. **`copy` is shallow:** `copy()` of a class holding a `MutableList` shares the same list.
3. **Destructuring is positional:** `val (id, name) = doctor` breaks silently if someone reorders
   the constructor. Avoid destructuring on data classes with many fields. Use it for `Pair`/`Map.Entry`.
4. **`toString` leaks data**, and that matters for medical apps. `Patient(name=..., diagnosis=...)`
   ends up in logs and crash reports. Override `toString` for sensitive classes, or never log them.
5. **Private constructor + `copy`:** `copy` used to bypass a private constructor's validation.
   Kotlin 2.0.20+ warns about it and the `@ConsistentCopyVisibility` annotation aligns them. Know
   this if you validate in factories.

### Data classes in Compose

UI state classes are usually data classes. For Compose to treat them as **stable**, all properties
must be stable types (`val`s of primitives, `String`, other stable classes, immutable
collections). A `List<Doctor>` property makes it *unstable* (List could be a MutableList), unless
you use kotlinx `ImmutableList`, annotate with `@Immutable`, or rely on strong skipping mode.
Phase 3 covers this.

---

## 3. Sealed classes and interfaces

A sealed hierarchy is a **closed set** of subtypes known at compile time (same module and package).
It's the tool for modeling "one of these" states:

```kotlin
sealed interface BookingResult {
    data class Success(val appointmentId: String) : BookingResult
    data class SlotTaken(val alternatives: List<Slot>) : BookingResult
    data object NetworkError : BookingResult
    data class Unknown(val cause: Throwable) : BookingResult
}

fun BookingResult.message(): String = when (this) {     // exhaustive, no else
    is BookingResult.Success -> "Booked!"
    is BookingResult.SlotTaken -> "Slot taken. ${alternatives.size} alternatives"
    BookingResult.NetworkError -> "Check your connection"
    is BookingResult.Unknown -> "Something went wrong"
}
```

### Sealed class vs sealed interface vs enum

| | `enum class` | `sealed class` | `sealed interface` |
|---|---|---|---|
| Instances | fixed set of **singletons** | subclasses with their own data | same |
| Per-case data | same properties for all | different per subtype | different per subtype |
| A type in several hierarchies | no | no (single inheritance) | **yes** |
| `values()`/`entries` | yes | no | no |
| Shared state in the base | constructor params | yes (constructor) | no state |

Prefer **sealed interface** by default (more flexible). Use a sealed class when subtypes need shared
constructor state. Use an enum when cases carry no per-instance data and you need to iterate
over them (`TextSize.entries`).

### `data object` (Kotlin 1.9+)

Use `data object` for cases without data. You get a readable `toString` ("NetworkError" instead of
`NetworkError@1a2b3c`) and proper `equals`/`hashCode`.

### Modeling state machines

Sealed types plus a pure function give you a testable state machine:

```kotlin
sealed interface AuthState {
    data object LoggedOut : AuthState
    data class EnteringOtp(val phone: String, val attemptsLeft: Int) : AuthState
    data class LoggedIn(val userId: String) : AuthState
}

sealed interface AuthEvent {
    data class OtpRequested(val phone: String) : AuthEvent
    data class OtpFailed(val reason: String) : AuthEvent
    data class OtpVerified(val userId: String) : AuthEvent
    data object Logout : AuthEvent
}

fun reduce(state: AuthState, event: AuthEvent): AuthState = when (state) {
    AuthState.LoggedOut -> when (event) {
        is AuthEvent.OtpRequested -> AuthState.EnteringOtp(event.phone, attemptsLeft = 3)
        else -> state
    }
    is AuthState.EnteringOtp -> when (event) {
        is AuthEvent.OtpVerified -> AuthState.LoggedIn(event.userId)
        is AuthEvent.OtpFailed ->
            if (state.attemptsLeft <= 1) AuthState.LoggedOut
            else state.copy(attemptsLeft = state.attemptsLeft - 1)
        else -> state
    }
    is AuthState.LoggedIn -> if (event is AuthEvent.Logout) AuthState.LoggedOut else state
}
```

Every transition is a pure function, so you can unit test it in milliseconds.

---

## 4. Value classes (inline classes)

```kotlin
@JvmInline
value class PatientId(val raw: String)

@JvmInline
value class Minutes(val value: Int) {
    init { require(value >= 0) }
    operator fun plus(other: Minutes) = Minutes(value + other.value)
}

fun loadPatient(id: PatientId) { /* … */ }
loadPatient(PatientId("p-1"))          // ✅
loadPatient(DoctorId("d-1"))           // ❌ compile error — type safety!
```

At runtime, a value class is (usually) **just the underlying value**: no wrapper allocation.

### When it IS boxed

It gets boxed (wrapped in a real object) when used:
- as a **nullable** type (`PatientId?`; there's an exception when the underlying type is non-null
  and not primitive, but don't rely on it),
- as a **generic** type argument (`List<PatientId>`),
- as an interface type (`val x: Comparable<*> = id`),
- in Java interop.

### Name mangling

Functions taking value classes get mangled JVM names (`loadPatient-abc123`), because otherwise
`fun f(id: PatientId)` and `fun f(raw: String)` would clash. Java can't call them easily.
`@JvmName` can fix that.

### When to use

- IDs (`PatientId`, `ClinicUuid`) so you can never mix them up.
- Units (`Minutes`, `Kilograms`) so you can never add kg to cm.
- Validated primitives (`Email`). Validate in `init`, or use a factory returning a `Result`.

---

## 5. Objects and companion objects

```kotlin
object AppConfig { const val TIMEOUT_MS = 30_000 }   // a lazy, thread-safe singleton

class DoctorRepository {
    companion object {
        private const val TAG = "DoctorRepo"
        fun create(): DoctorRepository = DoctorRepository()   // factory
    }
}
```

- An `object` is created lazily on first access, thread-safely (JVM class initialization).
- A companion object is a real object, so `DoctorRepository.Companion`. Use `@JvmStatic` and
  `@JvmField` for Java-friendly access.
- `const val` is only for primitives and `String` known at compile time. The value is **inlined**
  into callers. If a library changes a `const`, consumers keep the old value until they recompile.
- **Singletons and tests:** global `object`s with state make tests depend on each other. Prefer DI
  singletons (`@Singleton`), which tests can replace.

### Object expressions (anonymous objects)

```kotlin
val callback = object : TextWatcher { /* … */ }
```

Unlike Java anonymous classes, these can capture and **modify** local variables, and they can
implement several interfaces.

---

## 6. Enums in depth

```kotlin
enum class AppointmentStatus(val canCancel: Boolean) {
    Pending(true), Confirmed(true), Completed(false), Cancelled(false);

    fun next(): AppointmentStatus? = when (this) {
        Pending -> Confirmed
        Confirmed -> Completed
        Completed, Cancelled -> null
    }
}

AppointmentStatus.entries        // Kotlin 1.9+: prefer over values() (no array copy each call)
AppointmentStatus.valueOf("Pending")
enumValueOf<AppointmentStatus>("Pending")
```

**Persisting enums:** don't store `ordinal` in a database or DataStore. Reordering cases corrupts
data. Store `name`, or better a stable explicit code, and parse with a fallback:

```kotlin
val size = TextSize.entries.firstOrNull { it.name == stored } ?: TextSize.Normal
```

That's exactly what the accessibility DataStore repository should do.

---

## 7. Interfaces, abstract classes and delegation preview

- **Interfaces** can have default method implementations and abstract properties, but no state.
- **Abstract classes** can hold state and constructor logic. Use them sparingly, because they lock
  in single inheritance.
- **`by` delegation** (`class Logged(repo: Repo) : Repo by repo`) gives composition over
  inheritance. See file 06.

### Nested vs inner classes

```kotlin
class Outer {
    class Nested         // no reference to Outer (like Java's static nested class)
    inner class Inner    // holds a reference to Outer → can leak an Activity!
}
```

Kotlin's default (nested, no outer reference) is the leak-safe one. Java's default was the
opposite.

---

## Pitfalls

1. Mutable (`var`) properties in data classes used as map keys or in `Set`s.
2. Storing enum `ordinal`s.
3. `toString` of data classes leaking personal health data into logs and crash reports.
4. `else` branches on sealed `when`s.
5. Initialization order: reading properties declared below an `init` block.
6. Expecting value classes to never box: they do in generics and nullables.
7. Global `object`s holding mutable state make tests flaky.
8. `inner` classes inside Activities or ViewModels leak them.

---

## Interview questions

1. What does `data class` generate, and from which properties?
2. Sealed class vs sealed interface vs enum: when do you use each?
3. What is a value class? When is it boxed? Why are function names mangled?
4. How is an `object` initialized? Is it thread-safe?
5. Why is `const val` different from `val` for library authors?
6. Why must you never persist an enum's `ordinal`?
7. What's the difference between `class Nested` and `inner class Inner`?
8. Model a booking flow with a sealed interface and a pure reducer.

---

## Exercises

1. **IDs as value classes.** In a scratch module, introduce `DoctorId`, `ClinicUuid`, `PatientId`
   value classes. Try passing the wrong one and see the compile errors. Then check the bytecode for
   boxing in `List<DoctorId>`.
2. **State machine.** Implement the `AuthState` reducer above (or your real phone-verification
   flow) and write 10 unit tests covering every transition.
3. **Safe enum persistence.** Check how `DataStoreAccessibilityRepository` stores `TextSize`. If it
   uses `name`, add a test that unknown values fall back to `Normal`.
4. **toString audit.** Find data classes in your apps holding patient data. Override `toString` to
   redact sensitive fields, or confirm they're never logged.
5. **Init-order trap.** Reproduce the init-order NPE in a test and explain it in a comment.

---

## Resources (with what you'll learn there)

### Official documentation
- **Classes and inheritance**: https://kotlinlang.org/docs/classes.html and https://kotlinlang.org/docs/inheritance.html
  - Primary/secondary constructors, init order, `open`/`final` defaults, abstract classes, and
    overriding rules.
- **Data classes**: https://kotlinlang.org/docs/data-classes.html
  - What the compiler generates (`equals`, `hashCode`, `toString`, `copy`, `componentN`), which
    properties are included (only the primary constructor), and the requirements.
- **Sealed classes and interfaces**: https://kotlinlang.org/docs/sealed-classes.html
  - Restricted hierarchies, **exhaustive `when`**, sealed interfaces vs classes, and the
    same-package/module rules.
- **Inline value classes**: https://kotlinlang.org/docs/inline-classes.html
  - Type-safe wrappers without allocation (`@JvmInline value class DoctorId(val v: String)`), when
    boxing happens, and name mangling for Java.
- **Object declarations and expressions**: https://kotlinlang.org/docs/object-declarations.html
  - Singletons, companion objects, `data object`, and anonymous objects.
- **Enum classes**: https://kotlinlang.org/docs/enum-classes.html
  - `entries` (prefer it over `values()`), enums with properties/abstract methods, and when to
    prefer sealed types.

### Books
- **Effective Kotlin, 2nd ed.** (Marcin Moskała)
  - Items "Use data modifier to represent a bundle of data", "Use sealed classes and interfaces
    to express restricted hierarchies", "Respect the contract of equals/hashCode", and "Make
    invalid states unrepresentable".
- **Kotlin in Action, 2nd ed.**, chapter 4 (classes, objects, interfaces)
  - Visibility modifiers, inner vs nested classes, delegation, and `object` uses.

### Talks and articles (search by exact title)
- **"Domain Modeling Made Functional"**, Scott Wlaschin (talk + book)
  - It's F#, but the ideas map perfectly to Kotlin sealed types: model states and choices as
    types so invalid combinations can't compile.
- **"Making illegal states unrepresentable"** (Yaron Minsky's original phrase; many Kotlin adaptations on Medium/ProAndroidDev)
  - Replacing `isLoading + error + data` flag combinations with one sealed `UiState`.
- **"Data classes in Kotlin: the good, the bad, and the copy()"** / **"Why data classes break binary compatibility"**, Jake Wharton ("Public API challenges in Kotlin", jakewharton.com, 2019)
  - Why public data classes are risky in libraries (adding a property changes `copy` and
    `componentN`).

---

## Checklist

- [ ] I can choose between enum, sealed class, sealed interface and data object with reasons
- [ ] I implemented and tested a state machine with a pure reducer
- [ ] I used value classes for IDs and know when they box
- [ ] I know the initialization order rules
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
