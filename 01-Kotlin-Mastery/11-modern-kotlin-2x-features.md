# Modern Kotlin 2.x: K2 and the New Language Features

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** files 01–10 of this phase

## Why it matters

Kotlin changes every 6 months. Kotlin 2.0 (2024) shipped the **K2 compiler**, and the 2.x releases
since then added features that change how idiomatic Kotlin looks: context parameters, guard
conditions in `when`, multi-dollar string interpolation, non-local `break`/`continue`, explicit
backing fields, a standard `Uuid`, `kotlin.time.Instant`, and more.

Seniors are expected to know **what's new, what's stable, and what's still experimental**, and to
upgrade codebases safely. This file is a map of the modern features plus an upgrade playbook.

> Versions move fast. This file was checked against the docs for **Kotlin 2.5.0** (2 December 2026). **Always check the "What's
> new" page for your Kotlin version** to see whether a feature is stable, beta or experimental.

---

## 1. The K2 compiler (Kotlin 2.0)

- A **new compiler frontend** (FIR, the "Frontend Intermediate Representation") that replaced the
  old one. It unifies the frontend for JVM, Native, JS and Wasm.
- **Faster compilation** (JetBrains reported large speedups on big projects), and a foundation for
  the new language features below.
- **Smarter smart casts:**

```kotlin
// K2 understands more cases than K1
fun describe(any: Any) {
    val isString = any is String
    if (isString) println(any.length)                 // K2: smart cast through a local Boolean

    if (any is Appointment || any is Booking) {        // both implement `interface HasId { val id: String }`
        any.id                                         // K2: smart cast to the common supertype, HasId
    }
}

class Screen { var listener: Listener? = null }
fun Screen.fire() {
    val l = listener ?: return
    l.onEvent()                                        // same as before: local vals are always safe
}
```

- **Compose compiler** moved into the Kotlin repository with 2.0. Its version now **equals the
  Kotlin version** (the `org.jetbrains.kotlin.plugin.compose` Gradle plugin). No more separate
  compatibility table.
- **KSP2** and **kapt with K2:** kapt is in maintenance mode. Migrate annotation processors to
  **KSP** (Room, Moshi, Hilt all support KSP), and use KSP2 for the new compiler (file 10).
- **Compiler plugins** written for K1 needed porting. Before upgrading, check that every plugin you
  use (Compose, serialization, Parcelize, Hilt via KSP, Detekt rules, custom plugins) supports your
  target Kotlin version.

---

## 2. Context parameters (replacing context receivers)

**Context receivers** (`context(LoggingContext)`, experimental since 1.6.20) were replaced by
**context parameters**, a redesigned feature: preview in Kotlin 2.2, **stable since 2.4** (except
explicit context arguments and callable references).

```kotlin
interface Logger { fun log(msg: String) }
interface Transaction { fun execute(sql: String) }

context(logger: Logger, tx: Transaction)
fun cancelAppointment(id: String) {
    logger.log("Cancelling $id")
    tx.execute("UPDATE appointments SET status = 'cancelled' WHERE id = '$id'")   // (use real parameters in practice!)
}

// Callers provide contexts implicitly from the scope:
with(consoleLogger) {
    with(transaction) {
        cancelAppointment("a1")
    }
}
// Or without receivers: context(consoleLogger, transaction) { cancelAppointment("a1") }
// Context parameters can be anonymous: context(_: Logger), read with contextOf<Logger>()
```

- **Use cases:** passing cross-cutting dependencies (logger, transaction, coroutine-like scopes,
  a `Raise` context in Arrow) without adding them to every function signature, and DSLs where a
  function only makes sense inside a scope.
- **Don't overuse:** hidden dependencies make code harder to read. Explicit constructor injection
  is still the default for app code.
- **Migration:** code using old context receivers must be rewritten. Check the compiler's migration
  warnings.

---

## 3. Smaller features you'll see in new code

### Guard conditions in `when` (2.1 preview, stable since 2.2)
```kotlin
when (state) {
    is UiState.Error if state.retryable -> showRetry()
    is UiState.Error -> showFatal()
    is UiState.Content if state.items.isEmpty() -> showEmpty()
    is UiState.Content -> showList(state.items)
    UiState.Loading -> showShimmer()
}
```
Keeps sealed `when` exhaustive while adding extra conditions (no nested `if` needed).

### Non-local `break` and `continue` (2.1 preview, stable since 2.2)
```kotlin
for (clinic in clinics) {
    clinic.doctors.forEach { doctor ->
        if (doctor.isOnLeave) continue          // continues the outer for loop, from inside an inline lambda
        if (doctor.id == target) break
    }
}
```

### Multi-dollar string interpolation (2.1 preview, stable since 2.2)
```kotlin
val schema = $$"""{ "$schema": "https://json-schema.org/draft/2020-12/schema", "title": "$${title}" }"""
// with $$, a single $ is a literal character, and $$name interpolates
```
Useful for JSON schemas, templates, and shell scripts inside strings.

### Explicit backing fields (2.3 experimental, stable since 2.4)
```kotlin
class AppointmentsViewModel {
    val items: StateFlow<List<Appointment>>
        field = MutableStateFlow(emptyList())   // inside the class `items` is MutableStateFlow; outside it's StateFlow

    fun load(list: List<Appointment>) { items.value = list }
}
```
Removes the `_items` / `items` boilerplate pattern. On Kotlin 2.3 it still needs a compiler flag.

### `kotlin.uuid.Uuid` (2.0.20 experimental, stable since 2.4)
`Uuid.random()`, `Uuid.parse()` in the standard library, available in common code (useful for
idempotency keys and offline IDs, Phase 14 file 05). `generateV4()` and `generateV7()` are still
experimental.

### `kotlin.time.Instant` and `Clock` (2.1.20 experimental, stable since 2.3)
Moved from kotlinx-datetime into the standard library. kotlinx-datetime keeps calendar types
(`LocalDate`, time zones).

### Other additions to know about
- **`@SubclassOptInRequired`**: library authors can require opt-in to extend an interface.
- **`enumEntries<T>()`** and `entries` (instead of `values()`, which allocates an array each call).
- **`data object`** for singletons in sealed hierarchies with a nice `toString()`.
- **Data-flow-based `when` exhaustiveness** (stable since 2.3): cases you already ruled out earlier
  don't need a branch.
- **Unused return value checker** (2.3 experimental, stable and on by default since 2.5): warns when
  you ignore a result from code marked for checking.
- **Name-based destructuring** (2.3.20 experimental, stable since 2.5): `(val email, val username) = user`
  matches by property name. The old `val (a, b) = user` still matches by position.
- **`@IntroducedAt`** (stable since 2.5): keeps binary compatibility when you add optional parameters
  (file 10).
- **Still experimental in 2.5:** collection literals, full value classes (more than one property),
  and companion blocks and extensions.
- **Rich errors / union types for errors** were discussed for future Kotlin versions. Follow the
  KotlinConf keynotes for what's coming.

---

## 4. Tooling changes around Kotlin 2.x

- **Gradle:** the `compilerOptions { }` DSL replaced `kotlinOptions { }`. `jvmToolchain(17/21)` sets
  the JDK.
- **Build reports and Kotlin daemon settings** help measure compile time (Phase 9 file 01).
- **Kotlin Notebook, Power-assert plugin** (`assert(x == y)` with detailed failure messages, nice for
  tests), and the **all-open / no-arg / Lombok** plugins (for Spring/JPA, Phase 11 file 03).
- **Kotlin LSP / IDE:** the K2 mode in IntelliJ and Android Studio (the IDE uses K2 analysis too).
- **Swift export, Wasm and KMP** news usually comes with each Kotlin release (Phase 14).

---

## 5. Upgrading Kotlin safely (playbook)

1. **Read "What's new" and the compatibility guide** for every version you skip.
2. **Check plugins and libraries:** Compose, serialization, KSP version (since KSP 2.3 its version
   is independent, but it has minimum Kotlin, Gradle and AGP versions), Hilt/Dagger, Room, detekt, ktlint, kover, any compiler plugins, and for KMP the
   Xcode compatibility.
3. **Upgrade in a branch** with the version catalog: Kotlin + Compose and serialization
   plugins (same version as Kotlin) + a compatible KSP + coroutines together.
4. **Treat new warnings as errors gradually.** K2 reports some issues that K1 missed (deprecated
   patterns, unsafe casts).
5. **Run the full test suite, screenshot tests and a release build with R8.** Check APK size and a
   quick startup benchmark (Phase 7 file 03), because inlining and code generation can change.
6. **Roll out to internal testers first** (Phase 9 file 03).
7. **Adopt new language features deliberately:** agree as a team on which stable features to use
   (a short ADR or a style guide update), and avoid experimental features in shared library APIs.

---

## Pitfalls

- Upgrading Kotlin without checking KSP / Compose / plugin versions (cryptic build failures).
- Staying on kapt forever (slow builds, maintenance mode).
- Using experimental features in public APIs of libraries or shared KMP modules.
- Rewriting working code just to use new syntax.
- Overusing context parameters to hide dependencies.
- Assuming a feature is stable because a blog post used it (check the version and status).

---

## Interview questions

1. What is K2, and what did it change for developers?
2. Why is the Compose compiler version now tied to the Kotlin version?
3. What are context parameters, and how do they differ from context receivers?
4. Give examples of guard conditions in `when` and non-local `break`/`continue`.
5. What problem do explicit backing fields solve?
6. How would you plan a Kotlin upgrade in a large Android or KMP codebase?
7. Why migrate from kapt to KSP?

---

## Exercises

1. **Upgrade audit.** List MedicaProf / Pro's Kotlin, KSP, Compose compiler and plugin versions, and
   write a table of what needs to change to reach the latest stable Kotlin.
2. **kapt → KSP.** Find any remaining kapt processors in Pro and migrate one module. Measure the build
   time before and after.
3. **Guard conditions.** Refactor one big `when` over a `UiState` with nested `if`s to use guard
   conditions, keeping it exhaustive.
4. **Context parameters spike.** Rewrite a small logging/transaction helper with context parameters
   in a sample project, and write down whether it's clearer than explicit parameters.
5. **Style guide.** Write a one-page team guide: which Kotlin 2.x features we use, which we avoid,
   and why.

---

## Resources (with what you'll learn there)

### Official documentation
- **What's new in Kotlin** (one page per release): https://kotlinlang.org/docs/whatsnew25.html, https://kotlinlang.org/docs/whatsnew24.html, and older ones back to https://kotlinlang.org/docs/whatsnew20.html
  - Every new feature, its stability level, and migration notes.
- **K2 compiler migration guide**: https://kotlinlang.org/docs/k2-compiler-migration-guide.html
  - Behavior changes in K2, smart cast improvements, and how to migrate plugins and builds.
- **Kotlin components stability**: https://kotlinlang.org/docs/components-stability.html
  - What "experimental", "alpha", "beta" and "stable" mean for features and tools.
- **Context parameters**: https://kotlinlang.org/docs/context-parameters.html and the design document at https://github.com/Kotlin/KEEP (search "context parameters")
  - Syntax, how contexts are resolved, and the differences from context receivers.
- **Kotlin evolution and roadmap**: https://kotlinlang.org/docs/roadmap.html and https://kotlinlang.org/docs/kotlin-evolution-principles.html
  - What JetBrains is working on and how language changes are introduced.
- **Compose compiler Gradle plugin**: https://developer.android.com/develop/ui/compose/compiler
  - Setting up the Compose compiler that ships with Kotlin 2.x.
- **Migrate from kapt to KSP**: https://developer.android.com/build/migrate-to-ksp
  - Step-by-step migration of annotation processors.

### Talks and articles (search by exact title)
- **KotlinConf keynotes** (2024, 2025, 2026; YouTube "KotlinConf keynote")
  - The big announcements: K2, new language features, KMP and tooling news.
- **"Talking Kotlin"** podcast and the **Kotlin blog** (blog.jetbrains.com/kotlin)
  - Release announcements and the reasoning behind features.
- **"Kotlin 2.0 smart cast improvements"** (Kotlin blog / community posts)
  - Concrete examples of what K2's smart casts now handle.

---

## Checklist

- [ ] I can explain K2 and its practical effects (speed, smart casts, Compose compiler, plugins)
- [ ] I know context parameters and when (not) to use them
- [ ] I can use guard conditions, non-local break/continue and multi-dollar strings
- [ ] I check feature stability before adopting new syntax
- [ ] I can plan and run a safe Kotlin upgrade, including kapt → KSP

## My notes

_Write your 5-line summary here after finishing the file._
