# Generics and Variance

> **Status:** ✅ Written in full · **Time:** ~6 hours (the hardest Kotlin topic) · **Prerequisites:** files 01–03

## Why it matters

Variance (`in`, `out`, `*`) is the topic most Kotlin developers avoid. But it's everywhere:
- `List<out E>` is why you can pass a `List<Doctor>` where a `List<Person>` is expected.
- `Flow<out T>`, `StateFlow<out T>` and `Comparator<in T>` are all variance.
- Every time the compiler says *"Type mismatch: inferred type is X but Y was expected"* on generic
  code, variance is the cause.

Once you understand it, you can design reusable APIs (repositories, mappers, result types) that are
both type-safe and flexible.

---

## 1. Generic basics

```kotlin
class Box<T>(val value: T)                              // generic class
fun <T> List<T>.secondOrNull(): T? = getOrNull(1)       // generic function
interface Mapper<I, O> { fun map(input: I): O }        // multiple type parameters
```

### Upper bounds

```kotlin
fun <T : Comparable<T>> maxOf(a: T, b: T): T = if (a > b) a else b

// Several bounds: where clause
fun <T> sortAndPrint(items: List<T>) where T : Comparable<T>, T : CharSequence { /* … */ }
```

**Default upper bound is `Any?`**, so `T` can be nullable. If you need non-null, write `T : Any`:

```kotlin
fun <T> firstOrThrow(list: List<T>): T = list.first()     // T may be String? → can return null!
fun <T : Any> requireValue(x: T?): T = x ?: error("null") // T is guaranteed non-null
```

### Definitely non-null types (`T & Any`)

When overriding Java generic methods or writing utilities, `T & Any` means "T, but not null":

```kotlin
fun <T> elvisLike(x: T, fallback: T & Any): T & Any = x ?: fallback
```

---

## 2. Type erasure

At runtime, the JVM doesn't know type arguments: `List<String>` and `List<Int>` are both just `List`.

```kotlin
fun check(x: Any) {
    if (x is List<String>) { }    // ❌ Cannot check for instance of erased type
    if (x is List<*>) { }         // ✅ star projection: "a list of something"
}
```

Workarounds:
1. `inline fun <reified T>` (file 02).
2. Pass a `Class<T>` / `KClass<T>` / `KType` explicitly.
3. Use `typeOf<T>()`, which keeps nested generics: `typeOf<List<String>>()`.

kotlinx.serialization (`serializer<List<Doctor>>()`) and Gson's `TypeToken` exist because of
erasure.

---

## 3. Variance: the core idea

**Question:** if `Doctor` is a subtype of `Person`, is `List<Doctor>` a subtype of `List<Person>`?

It depends on what the container lets you *do*:

- **Reading only (producer):** if you can only *take things out*, a box of Doctors is a fine box
  of Persons. Everything you take out is a Person. → **covariant** (`out`).
- **Writing only (consumer):** if you can only *put things in*, a consumer of Persons can accept
  Doctors. → **contravariant** (`in`).
- **Both reading and writing:** a `MutableList<Doctor>` used as a `MutableList<Person>` would let
  someone add a `Patient` to a doctors list. That's unsafe → **invariant**.

```kotlin
open class Person(val name: String)
class Doctor(name: String) : Person(name)
class Patient(name: String) : Person(name)

val doctors: MutableList<Doctor> = mutableListOf(Doctor("Sara"))
val people: MutableList<Person> = doctors        // ❌ if this were allowed…
people.add(Patient("Ali"))                       // …a Patient would be in the doctors list
val d: Doctor = doctors[1]                       // 💥 ClassCastException
```

That's exactly why Java arrays (covariant *and* writable) throw `ArrayStoreException` at runtime.
Kotlin catches it at compile time.

### The mnemonic: **PECS** (Producer `out`, Consumer `in`)

| Variance | Keyword | Subtyping | The type parameter appears… | Examples |
|---|---|---|---|---|
| Covariant | `out T` | `Box<Doctor>` is a `Box<Person>` | only in **out**-positions (return types) | `List<out E>`, `Flow<out T>`, `Result<out T>` |
| Contravariant | `in T` | `Box<Person>` is a `Box<Doctor>` | only in **in**-positions (parameters) | `Comparator<in T>`, `(T) -> Unit` params |
| Invariant | `T` | no relation | anywhere | `MutableList<E>`, `MutableStateFlow<T>` |

---

## 4. Declaration-site variance

You declare variance once, on the class or interface:

```kotlin
interface Source<out T> {          // producer
    fun next(): T                  // ✅ T in out-position
    // fun push(item: T)          // ❌ T in in-position → compile error
}

interface Sink<in T> {             // consumer
    fun accept(item: T)            // ✅
    // fun last(): T              // ❌
}

val doctorSource: Source<Doctor> = TODO()
val personSource: Source<Person> = doctorSource   // ✅ covariance

val personSink: Sink<Person> = TODO()
val doctorSink: Sink<Doctor> = personSink         // ✅ contravariance
```

### Real Kotlin APIs

```kotlin
public interface List<out E> : Collection<E>             // read-only → covariant
public interface MutableList<E> : List<E>, MutableCollection<E>   // invariant
public interface Flow<out T>                               // only emits → covariant
public interface StateFlow<out T> : SharedFlow<T>          // read-only → covariant
public interface MutableStateFlow<T> : StateFlow<T>, MutableSharedFlow<T>  // invariant
```

This is why the common ViewModel pattern works:

```kotlin
private val _state = MutableStateFlow(UiState())           // invariant, private
val state: StateFlow<UiState> = _state.asStateFlow()       // covariant, public read-only
```

### Function types are variant too

`(P) -> R` is declared as `Function1<in P, out R>`: parameters are contravariant, results are
covariant.

```kotlin
val handlePerson: (Person) -> Unit = { println(it.name) }
val handleDoctor: (Doctor) -> Unit = handlePerson           // ✅ a Person handler accepts Doctors

val makeDoctor: () -> Doctor = { Doctor("Sara") }
val makePerson: () -> Person = makeDoctor                   // ✅ a Doctor is a Person
```

### `@UnsafeVariance`

`List<out E>` has `fun contains(element: E): Boolean`, with `E` in an in-position. It's allowed with
`@UnsafeVariance` because `contains` only *reads* the argument. Use it only when you can prove the
value is never stored.

---

## 5. Use-site variance (type projections)

When a class is invariant (like `MutableList` or `Array`), you can restrict it **at the use site**:

```kotlin
// Copy from any list of Persons-or-subtypes into a list that accepts Persons-or-supertypes
fun <T> copy(from: MutableList<out T>, to: MutableList<in T>) {
    from.forEach { to.add(it) }
    // from.add(...)   ❌ projected to `out` → can't add
}

val doctors = mutableListOf(Doctor("Sara"))
val anything = mutableListOf<Any>()
copy(from = doctors, to = anything)        // T = Doctor; to: MutableList<in Doctor> accepts MutableList<Any>
```

`MutableList<out T>` here means "I'll only read from it". It works like Java's `? extends T`.
`MutableList<in T>` works like `? super T`.

---

## 6. Star projection `*`

`Foo<*>` means "a `Foo` of *some* specific type that I don't know":
- For `Foo<out T : Bound>`, `Foo<*>` reads as `Foo<out Bound>`: you can read `Bound`.
- For `Foo<in T>`, `Foo<*>` acts like `Foo<in Nothing>`: you can't write anything.
- For invariant `Foo<T>`, it's both: read as `Any?`, write nothing.

```kotlin
fun printAll(list: List<*>) = list.forEach { println(it) }   // items are Any?

fun isEmptyContainer(x: Any) = x is Collection<*> && x.isEmpty()
```

`List<*>` vs `List<Any?>`: `List<Any?>` is a list that *holds anything*. `List<*>` is a list of *some
unknown* type. With mutable lists the difference is real: `MutableList<Any?>` accepts any value,
`MutableList<*>` accepts none.

---

## 7. Designing generic APIs: worked examples

### A result type

```kotlin
sealed interface Outcome<out T> {
    data class Success<out T>(val value: T) : Outcome<T>
    data class Failure(val error: AppError) : Outcome<Nothing>   // Nothing is a subtype of every T
}

fun loadDoctor(): Outcome<Doctor> = Outcome.Failure(AppError.Network)   // ✅ thanks to `out` + Nothing

inline fun <T, R> Outcome<T>.map(transform: (T) -> R): Outcome<R> = when (this) {
    is Outcome.Success -> Outcome.Success(transform(value))
    is Outcome.Failure -> this
}
```

Why `Outcome<Nothing>` for failure? `Nothing` is a subtype of everything, and `Outcome` is
covariant, so `Outcome<Nothing>` is a subtype of `Outcome<Doctor>`, `Outcome<List<Clinic>>` and so
on. One `Failure` type works for all. Kotlin's `emptyList()` returns `List<Nothing>` for the same
reason.

### A generic repository interface

```kotlin
interface ReadRepository<out T, in ID> {
    fun observe(id: ID): Flow<T?>
    suspend fun get(id: ID): T?
}

// Now a ReadRepository<Doctor, String> can be used where ReadRepository<Person, String> is expected.
```

### A comparator that works for subtypes

```kotlin
val byName: Comparator<Person> = compareBy { it.name }
val sortedDoctors = doctors.sortedWith(byName)    // ✅ sortedWith takes Comparator<in T>
```

---

## 8. Generics and Compose / Android examples

- `LazyColumn { items(items: List<T>, key: ((T) -> Any)?) }` is a generic inline function.
- `remember<T>`, `mutableStateOf<T>`, `State<out T>` (covariant!), `MutableState<T>`
  (invariant).
- `collectAsStateWithLifecycle(): State<T>` on a `StateFlow<T>`.
- `ViewModelProvider.Factory.create(modelClass: Class<T>)` passes a `Class` because of erasure.
- Hilt's `@Binds` must match types exactly. Variance mismatches cause binding errors.

---

## Pitfalls

1. Forgetting that `T` is nullable by default (`T : Any` when you need non-null).
2. Exposing `MutableStateFlow`/`MutableList` publicly. Expose the covariant read-only interface.
3. Trying `is List<String>`. Use reified types or check elements.
4. Confusing `List<*>` with `List<Any?>` for mutable collections.
5. Overusing `@UnsafeVariance`. It turns compile errors into runtime crashes.
6. Over-generic code: three type parameters for code used in one place. Generics should remove
   duplication you actually have.

---

## Interview questions

1. Why isn't `MutableList<Doctor>` a subtype of `MutableList<Person>`, while `List<Doctor>` is?
2. Explain `in` and `out` with a real API example of each.
3. What's the difference between declaration-site and use-site variance? What are the Java
   equivalents?
4. What does `List<*>` mean? How is it different from `List<Any?>`?
5. Why can `Outcome.Failure` be `Outcome<Nothing>`? Why does `emptyList()` work for any type?
6. Why is `Function1<in P, out R>` contravariant in P and covariant in R?
7. What's type erasure? Name three ways to work around it.
8. What's the default upper bound of a type parameter?

---

## Exercises

1. **Variance by hand.** Write `Producer<out T>`, `Consumer<in T>` and `Storage<T>` with
   `Person`/`Doctor` and write the assignments that compile and the ones that don't (comment out
   the failing ones with the compiler error).
2. **Result type.** Implement `Outcome<out T>` with `map`, `flatMap`, `getOrElse`, `onSuccess`,
   `onFailure` and `fold`, plus unit tests. Use it in one repository of a scratch project.
3. **Copy function.** Implement `fun <T> copy(from: List<T>, to: MutableList<in T>)` and prove you
   can copy `List<Doctor>` into `MutableList<Any>`.
4. **Find variance in your code.** Search your apps for public `MutableStateFlow` or `MutableList`
   properties. Make them private and expose read-only types.
5. **Erasure.** Write `inline fun <reified T> List<*>.allAre(): Boolean` and test it with mixed
   lists.

---

## Resources (with what you'll learn there)

### Official documentation
- **Generics: in, out, where**: https://kotlinlang.org/docs/generics.html
  - Declaration-site variance (`out T` producer, `in T` consumer), use-site variance (type
    projections), star projections `*`, generic constraints with `where`, type erasure, and
    definitely non-nullable types (`T & Any`).
- **Inline functions: reified type parameters**: https://kotlinlang.org/docs/inline-functions.html#reified-type-parameters
  - How `reified` works around erasure (`is T`, `T::class`), and its limits.

### Books
- **Kotlin in Action, 2nd ed.**, the chapter on generics
  - **The best explanation of variance**: subtyping vs subclassing, why `List<String>` is a
    `List<Any>` but `MutableList<String>` isn't, and the "in/out positions" rule.
- **Effective Java, 3rd ed.** (Joshua Bloch), items 26–33, especially item 31 "Use bounded wildcards to increase API flexibility"
  - The Java side of the same theory: **PECS** (Producer Extends, Consumer Super) = Kotlin's
    `out`/`in`. Helps when reading Java APIs and platform types.
- **Effective Kotlin, 2nd ed.**, items on generics ("Use generics when implementing common algorithms", "Consider variance for generic types")
  - Practical API design with variance.

### Articles (search by exact title)
- **"Kotlin Generics and Variance (Compared to Java)"**, Philipp Hauer (phauer.com, 2017)
  - Side-by-side Java wildcards and Kotlin variance, with clear diagrams.
- **"Covariance and contravariance in Kotlin"** / **"Variance in Kotlin explained with Compose"**, ProAndroidDev / kt.academy articles
  - Why `Flow<out T>`, `Comparable<in T>`, and `(in P) -> out R` function types are declared the
    way they are.
- **"Variance, Wildcards, and the Kotlin type system"**, Jake Wharton's talks and blog posts on public API design (jakewharton.com)
  - Choosing variance for library APIs so consumers aren't forced into casts.

---

## Checklist

- [ ] I can explain covariance and contravariance with Person/Doctor without notes
- [ ] I implemented `Outcome<out T>` with `Nothing` for failures
- [ ] I can explain why StateFlow is covariant and MutableStateFlow isn't
- [ ] I fixed public mutable state in real code
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
