# Kotlin's Type System and Null Safety

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** everyday Kotlin

## Why it matters

Most Kotlin developers use `?`, `!!` and `?:` without knowing the type system behind them. That gap
shows up as:
- `!!` crashes in production (your patient app has ~27 `!!` uses, Pro ~11).
- Platform types from Java libraries that silently become `null`.
- `when` expressions that stop being exhaustive after someone adds a case.
- Generic code that won't compile (that part comes in file 04).

After this file you'll be able to read any Kotlin type and say exactly what values it allows.

---

## 1. Types vs classes

A **class** is a declaration. A **type** is what the compiler checks. One class can produce many
types:

| Class | Types it produces |
|---|---|
| `String` | `String`, `String?` |
| `List<T>` | `List<Int>`, `List<String?>`, `List<*>`, `List<out Number>`, … |

So `String` and `String?` are **different types** from the **same class**. `String` is a subtype
of `String?`: every `String` value is also a valid `String?` value, but not the other way round.

```kotlin
val a: String = "hi"
val b: String? = a        // OK: String is a subtype of String?
val c: String = b         // ❌ compile error: String? is not a subtype of String
```

### The top and bottom of the hierarchy

```
                 Any?            ← top type: every value, including null
               /      \
            Any        Nothing?  ← (Nothing? contains only null)
       /  |  |  \         |
  String Int  ...  (all non-null types)
       \  |  |  /
          Nothing           ← bottom type: no values at all
```

- **`Any`**: the root of all non-null types (like Java's `Object`, minus nullability).
- **`Any?`**: anything at all, including `null`. An unconstrained generic `T` has an upper bound of `Any?`.
- **`Nothing`**: a type with *no values*. A function returning `Nothing` never returns normally. It
  either throws or loops forever.
- **`Unit`**: a type with exactly *one* value (`Unit`). It means "returns, but nothing useful". It
  is *not* the same as `Nothing`.

### Why `Nothing` is useful

`Nothing` is a subtype of every type, so an expression of type `Nothing` fits anywhere:

```kotlin
fun fail(message: String): Nothing = throw IllegalStateException(message)

val name: String = user?.name ?: fail("User has no name")   // compiles: Nothing fits String
val age: Int = parse(input) ?: return                        // `return` is also of type Nothing
val id = requireNotNull(args.doctorId) { "doctorId missing" } // smart-cast to non-null afterwards
```

`TODO()` also returns `Nothing`. That's why `fun load(): User = TODO()` compiles.

---

## 2. Null safety in depth

### The operators

| Operator | Meaning | Type result |
|---|---|---|
| `a?.b` | safe call: `null` if `a` is `null` | `B?` |
| `a ?: b` | Elvis: `a` if not null, else `b` | common supertype |
| `a!!` | assert not null, otherwise throw `NullPointerException` | `A` (non-null) |
| `a as? T` | safe cast: `null` if not a `T` | `T?` |
| `a?.let { }` | run a block only when not null | result of the block, or `null` |

### Smart casts: how the compiler "learns"

After a check, the compiler narrows the type *if it can prove the value can't change in between*:

```kotlin
fun greet(name: String?) {
    if (name == null) return
    println(name.length)        // smart cast: name is String here
}
```

Smart casts **don't** work when the value can change between the check and the use:

```kotlin
class Screen { var title: String? = null }

fun render(screen: Screen) {
    if (screen.title != null) {
        println(screen.title.length)   // ❌ "Smart cast impossible: mutable property
    }                                  //    could have been changed"
}
```

They fail on: `var` properties of other classes, `open` properties, properties with custom getters,
properties declared in another module, and local `var`s captured and modified in a lambda.

**Fix: copy to a local `val`** (the idiomatic way):

```kotlin
fun render(screen: Screen) {
    val title = screen.title ?: return
    println(title.length)
}
```

Since **Kotlin 2.0 (K2)**, smart casts are smarter. They work through `||` checks, after
`is` checks combined into local variables, in `catch`/`finally` and for inline lambdas:

```kotlin
// K2: works
val isCat = animal is Cat
if (isCat) animal.purr()
```

### `!!`: when, if ever?

`!!` says "I promise this isn't null, and crash if I'm wrong". The crash message only gives a line
number, no context. Rules:

1. **Never** use it on data from the network, a database, intents or navigation arguments. Those
   can always be null in some edge case (process death, an older API version, a malformed payload).
2. Prefer `requireNotNull(x) { "why it must exist" }` for arguments, or
   `checkNotNull(x) { "..." }` for state. They throw with a *message*.
3. Prefer modeling instead: if a value is always present after loading, make the UI state a sealed
   type where the loaded state has a non-null property.

```kotlin
// ❌ Fragile
val doctor = state.doctor!!

// ✅ Explicit failure with context
val doctor = checkNotNull(state.doctor) { "Doctor must be loaded before booking" }

// ✅✅ Best: make the invalid state unrepresentable
sealed interface DoctorUiState {
    data object Loading : DoctorUiState
    data class Loaded(val doctor: Doctor) : DoctorUiState   // never null here
    data class Error(val message: String) : DoctorUiState
}
```

### Platform types: the hole in null safety

Java code has no nullability in its types. Kotlin shows Java types as **platform types**, written
`String!` in IDE hints. The compiler lets you treat them as nullable or non-null, and **you** take
the risk:

```kotlin
// Java: public String getName() { return null; }
val n: String = javaObj.name     // compiles; throws NPE immediately at this assignment
val m = javaObj.name             // type String! — NPE later, far from the cause
val safe: String? = javaObj.name // ✅ treat as nullable
```

Rules:
- Declare an explicit type (`String?`) when you assign from Java APIs. Don't let platform types
  spread through your code.
- Many Android and Java libraries have nullability annotations (`@Nullable`, `@NonNull`,
  JSpecify). Kotlin respects them and turns them into proper types.
- Android SDK classes like `Intent.getStringExtra()` return `String?` because they're annotated.

### `lateinit` vs nullable vs `by lazy`

| | `lateinit var x: T` | `var x: T? = null` | `val x by lazy { }` |
|---|---|---|---|
| Allowed types | non-null, non-primitive | any | any |
| Access before set | throws `UninitializedPropertyAccessException` | returns `null` | computes on first access |
| Can change later | yes | yes | no |
| Check if set | `::x.isInitialized` | `x != null` | n/a |
| Typical use | DI field injection, test setup | genuinely optional values | expensive values used later |

```kotlin
@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    @Inject lateinit var accessibilityRepository: AccessibilityRepository  // set by Hilt
}
```

---

## 3. `when`, sealed types and exhaustiveness

A `when` used as an **expression** (its result is used) must be **exhaustive**. With `enum`,
`sealed` types and `Boolean`, the compiler checks that every case is covered, so you don't need
`else`:

```kotlin
enum class TextSize(val scale: Float) { Small(0.9f), Normal(1f), Large(1.15f), ExtraLarge(1.3f) }

fun TextSize.label(): String = when (this) {
    TextSize.Small -> "Small"
    TextSize.Normal -> "Normal"
    TextSize.Large -> "Large"
    TextSize.ExtraLarge -> "Extra large"
}   // no else → adding a new enum entry breaks compilation here. That's GOOD.
```

**Pitfall:** adding `else ->` "just in case" removes that safety. A new case silently falls into
`else`. Avoid `else` on sealed types and enums unless you truly mean "every other case".

Since Kotlin 1.7, `when` *statements* (result unused) on sealed/enum subjects must also be
exhaustive.

### Guard conditions in `when` (stable in Kotlin 2.2, preview in 2.1)

```kotlin
when (state) {
    is DoctorUiState.Loaded if state.doctor.clinics.isEmpty() -> showNoClinics()
    is DoctorUiState.Loaded -> showDoctor(state.doctor)
    DoctorUiState.Loading -> showShimmer()
    is DoctorUiState.Error -> showError(state.message)
}
```

---

## 4. Type inference and explicit types

Kotlin infers types locally:

```kotlin
val count = 3                      // Int
val names = listOf("a", "b")       // List<String>
val mixed = listOf(1, "a")         // List<Any>  (common supertype — often a bug!)
val maybe = if (flag) 1 else null  // Int?
```

When to write types explicitly anyway:
- **Public APIs** (functions, properties). It documents the API and prevents accidental changes. For
  example, returning `ArrayList` by accident instead of `List`.
- **When inference gives a too-wide type** (`List<Any>`) or a platform type.
- Library code: enable **explicit API mode** (`kotlin { explicitApi() }`) for design-system modules
  like `newdesign`. It forces visibility modifiers and return types on public declarations.

---

## 5. Equality

| | Meaning | Java equivalent |
|---|---|---|
| `a == b` | structural: calls `a?.equals(b) ?: (b === null)` | `Objects.equals(a, b)` |
| `a === b` | referential: same object | `a == b` |

`==` is null-safe. Data classes generate `equals`/`hashCode` from **primary constructor
properties only**:

```kotlin
data class Slot(val start: String, val end: String) {
    var booked: Boolean = false            // NOT part of equals/hashCode!
}
Slot("09:00", "10:00").apply { booked = true } == Slot("09:00", "10:00")   // true (surprise)
```

Floating point: `0.1 + 0.2 == 0.3` is `false`. Use a tolerance or `BigDecimal` for money.

---

## 6. Numbers, boxing and the `Int` vs `Int?` difference

- `Int` compiles to a JVM primitive `int` where possible: fast, no allocation.
- `Int?`, `List<Int>` and generic `T` use the boxed `java.lang.Integer`. That costs an allocation and
  an extra pointer hop.
- Boxed identity: `===` on boxed Ints is only true for cached values (−128..127), so **never** use
  `===` on numbers.

```kotlin
val a: Int? = 1000
val b: Int? = 1000
println(a == b)   // true
println(a === b)  // false (two different Integer objects)
```

For hot paths (algorithms, large arrays), use `IntArray` / `LongArray` instead of `List<Int>`.

No implicit widening: `val l: Long = 1` works because of the literal, but `val l: Long = someInt`
does not. You need `someInt.toLong()`. This prevents silent precision bugs.

---

## 7. Type aliases and value classes (preview)

```kotlin
typealias DoctorId = String          // just another name — no type safety
@JvmInline value class PatientId(val raw: String)   // a real new type, zero-cost in most cases
```

With a typealias you can still pass a `ClinicId` where a `DoctorId` is expected, because both are
just `String`. With a value class you can't. Value classes are covered in depth in file 03.

---

## Pitfalls

1. **`!!` on navigation arguments**: they're null after process death if you saved them wrong.
2. **Smart cast fails on `var` properties**: copy to a local `val`.
3. **`else` branch on sealed `when`**: you lose the compiler's help when a case is added.
4. **Platform types leaking**: always give an explicit nullable type at the Java boundary.
5. **Data class properties in the body** are ignored by `equals`/`hashCode`/`copy`/`toString`.
6. **`listOf(1, "a")` becomes `List<Any>`**: check inferred types in hints (IntelliJ: *Settings →
   Editor → Inlay Hints → Types*).
7. **`lateinit` on something that may legitimately be absent**: use a nullable type instead.

---

## Interview questions

1. What is the difference between `Unit`, `Nothing` and `Any?`? Give a use for each.
2. Why can't the compiler smart-cast a `var` property of another class? How do you work around it?
3. What are platform types? How do they break null safety and how do you defend against them?
4. When would you use `lateinit`, a nullable property or `by lazy`?
5. Why is `else` on a `when` over a sealed type considered a code smell?
6. What does `a == b` compile to? When are `==` and `===` different for `Int?`?
7. Which properties participate in a data class's `equals`?
8. Why is `fun fail(): Nothing = throw ...` useful in an Elvis expression?

---

## Exercises

1. **Audit `!!` in your apps.** Run `grep -rn '!!' --include=*.kt app/src/main` in both repos. For
   each hit, classify it as safe, replace with `requireNotNull` / `checkNotNull`, or remodel the
   state. Fix at least 5.
2. **Model a screen state.** Rewrite one screen's state (for example doctor profile, currently
   `isLoading + error + clinics list`) as a sealed interface where the loaded state can't have null
   data. Update the UI `when`. Notice how many null checks disappear.
3. **Platform type hunt.** Find 3 places where your code calls a Java API (Android SDK, OkHttp,
   java.time) and check the inferred types. Add explicit types where needed.
4. **Nothing in practice.** Write `fun unreachable(reason: String): Nothing` and use it in 3 places
   where you currently throw manually.
5. **Equality surprise.** Write a unit test proving that a data class with a body property ignores
   it in `equals`, and another proving `Int?` identity fails above 127.

---

## Resources (with what you'll learn there)

### Official documentation
- **Null safety**: https://kotlinlang.org/docs/null-safety.html
  - Nullable vs non-null types, safe calls `?.`, Elvis `?:`, `!!`, safe casts `as?`, and
    collections of nullable types (`filterNotNull`).
- **Type checks and casts**: https://kotlinlang.org/docs/typecasts.html
  - `is`/`!is`, **smart casts** and exactly when the compiler can or can't apply them (`var`
    properties, custom getters, other modules), unsafe vs safe casts.
- **Equality**: https://kotlinlang.org/docs/equality.html
  - Structural `==` (calls `equals`) vs referential `===`, and floating-point equality edge cases
    (`-0.0`, `NaN`).
- **Java interop: null safety and platform types**: https://kotlinlang.org/docs/java-interop.html#null-safety-and-platform-types
  - What `String!` means, how nullability annotations (`@Nullable`, JSpecify) change the Kotlin
    type, and why platform types cause NPEs at the boundary.
- **Nothing, Unit and Any** (Kotlin hierarchy, in "Basic types" and "Exceptions"): https://kotlinlang.org/docs/exceptions.html#the-nothing-type
  - `Nothing` as the bottom type (`throw`, `TODO()`, `error()`), and why it makes `?: return`
    type-check.

### Books
- **Kotlin in Action, 2nd ed.** (Aigner, Elizarov, Isakova, Jemerov), chapters 7–8
  - The type system explained from the language designers' side: nullability, platform types,
    primitive vs boxed types, `Any`/`Unit`/`Nothing`, and read-only vs mutable collections.
- **Effective Kotlin, 2nd ed.** (Marcin Moskała)
  - Items "Eliminate platform types as soon as possible", "Handle nulls properly", "Prefer
    `null` or `Failure` result when the lack of result is possible", and "Use `!!` sparingly".

### Articles and talks (search by exact title)
- **"Kotlin 2.0 and the K2 compiler"** / **"What's new in Kotlin 2.0"** (KotlinConf 2024 keynote and JetBrains blog)
  - The K2 compiler's smarter smart casts (local variables, `||` checks, inline lambdas) and why
    some code that didn't compile before now does.
- **"Null is not the enemy"** / **"Kotlin's nullability is not Optional"**, Jake Wharton and others (search titles; also "Java Optional vs Kotlin nullable" discussions)
  - Why Kotlin models absence in the type system instead of a wrapper, and when an explicit
    result type is still better.
- **JSpecify**: https://jspecify.dev/
  - The standard Java nullness annotations that Kotlin understands, increasingly used by Spring
    and Android libraries.

---

## Checklist

- [ ] I can draw the Kotlin type hierarchy including `Any?`, `Nothing` and `Nothing?`
- [ ] I can explain when smart casts fail and fix them
- [ ] I replaced at least 5 `!!` in my real code
- [ ] I modeled one screen state as a sealed type
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
