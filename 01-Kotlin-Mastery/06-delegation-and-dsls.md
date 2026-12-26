# Delegation and DSLs

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** files 02–04

## Why it matters

`by viewModels()`, `by remember { mutableStateOf() }`, `by lazy`, Gradle's Kotlin DSL and Compose
itself are all delegation or DSLs. Understanding them lets you:
- write your own property delegates (for example a type-safe DataStore preference),
- build readable configuration APIs,
- prefer composition over inheritance with class delegation.

---

## 1. Class delegation (`by` on interfaces)

"Favor composition over inheritance" usually means boilerplate: implement every method and forward
it. Kotlin generates the forwarding for you:

```kotlin
interface DoctorRepository {
    suspend fun getDoctor(id: String): Doctor
    suspend fun search(query: String): List<Doctor>
}

class LoggingDoctorRepository(
    private val delegate: DoctorRepository,
    private val logger: Logger,
) : DoctorRepository by delegate {               // every method forwards to `delegate`…

    override suspend fun search(query: String): List<Doctor> {   // …except the ones you override
        logger.d("search: $query")
        return delegate.search(query)
    }
}
```

This is the **Decorator pattern** in one line. Uses: logging, caching, metrics, feature flags
around repositories, fakes in tests that override only one method.

**Gotcha:** inside the delegate, calls to its *own* methods go to the delegate's versions, not your
overrides. Delegation isn't inheritance: there's no "virtual" call back into the wrapper.

---

## 2. Property delegation: the protocol

`val x: T by D` means: reads call `D.getValue(thisRef, property)`, and (for `var`) writes call
`D.setValue(thisRef, property, value)`.

```kotlin
import kotlin.reflect.KProperty

class Trimmed {
    private var value = ""
    operator fun getValue(thisRef: Any?, property: KProperty<*>): String = value
    operator fun setValue(thisRef: Any?, property: KProperty<*>, newValue: String) {
        value = newValue.trim()
    }
}

class Form { var name: String by Trimmed() }

val f = Form(); f.name = "  Sara  "; println(f.name)   // "Sara"
```

The standard interfaces `ReadOnlyProperty<T, V>` and `ReadWriteProperty<T, V>` give you the
signatures, so you don't have to remember the `operator` functions.

### Built-in delegates

```kotlin
val config by lazy { loadConfig() }                         // computed once, thread-safe by default
val fast by lazy(LazyThreadSafetyMode.NONE) { compute() }   // single-thread (UI): no lock overhead

var theme by Delegates.observable("light") { _, old, new -> println("$old → $new") }
var age by Delegates.vetoable(0) { _, _, new -> new >= 0 }   // reject invalid values

class User(map: Map<String, Any?>) {                         // properties read from a map
    val name: String by map
    val age: Int by map
}

var oldName by this::newName                                 // delegate to another property (renames)
```

`lazy` modes:
- `SYNCHRONIZED` (default) uses a lock.
- `PUBLICATION` lets several threads compute, but the first result wins.
- `NONE` has no locking. Use it for main-thread-only code.

### Android delegates you already use

| Delegate | What it does |
|---|---|
| `by viewModels()` | lazily gets the ViewModel from the `ViewModelStore` |
| `by remember { mutableStateOf(x) }` | `MutableState` has `getValue`/`setValue` extensions → the property reads/writes `.value` (and registers the snapshot read) |
| `by collectAsStateWithLifecycle()` | `State<T>` read-only delegate |
| `by navArgs()` | lazy argument parsing |
| `val Context.dataStore by preferencesDataStore("name")` | a file-level singleton delegate |

That's why `var x by remember { mutableStateOf(0) }` needs the imports
`androidx.compose.runtime.getValue` and `setValue`: they're extension operator functions.

### `provideDelegate`: run code when the delegate is created

```kotlin
class PrefKey<T>(private val default: T) {
    operator fun provideDelegate(thisRef: Any?, prop: KProperty<*>): ReadOnlyProperty<Any?, T> {
        require(prop.name.isNotBlank())                    // validate at declaration time
        return ReadOnlyProperty { _, _ -> default }
    }
}
```

Used for registering keys, validating names, and similar "on declaration" work.

---

## 3. Writing a useful delegate: a typed setting

```kotlin
class SettingsStore(private val prefs: SharedPreferences) {

    var hapticsEnabled: Boolean by boolean("haptics", default = true)
    var textSize: TextSize by enum("text_size", default = TextSize.Normal)

    private fun boolean(key: String, default: Boolean) = object : ReadWriteProperty<Any, Boolean> {
        override fun getValue(thisRef: Any, property: KProperty<*>) = prefs.getBoolean(key, default)
        override fun setValue(thisRef: Any, property: KProperty<*>, value: Boolean) {
            prefs.edit().putBoolean(key, value).apply()
        }
    }

    private inline fun <reified E : Enum<E>> enum(key: String, default: E) =
        object : ReadWriteProperty<Any, E> {
            override fun getValue(thisRef: Any, property: KProperty<*>): E =
                prefs.getString(key, null)?.let { stored ->
                    enumValues<E>().firstOrNull { it.name == stored }
                } ?: default
            override fun setValue(thisRef: Any, property: KProperty<*>, value: E) {
                prefs.edit().putString(key, value.name).apply()
            }
        }
}
```

This brings together files 02 (`inline reified`), 03 (enum persistence by name) and this one. For
DataStore (async, Flow-based) you'd expose `Flow` and `suspend` setters instead: delegates are
synchronous.

---

## 4. Building DSLs

A Kotlin DSL is just normal code that uses:
1. **Lambdas with receiver** (`Builder.() -> Unit`)
2. **Trailing lambdas** (`html { }`)
3. **Extension functions and infix functions** (`"a" to "b"`)
4. **Operator overloading** (`+"text"`, `invoke`)
5. **`@DslMarker`** to prevent scope leaks

### Example: a form-validation DSL

```kotlin
@DslMarker
annotation class ValidationDsl

@ValidationDsl
class FieldRules(private val value: String) {
    val errors = mutableListOf<String>()
    fun notBlank(message: String = "Required") { if (value.isBlank()) errors += message }
    fun maxLength(max: Int) { if (value.length > max) errors += "Max $max characters" }
    fun matches(regex: Regex, message: String) { if (!regex.matches(value)) errors += message }
}

@ValidationDsl
class FormValidator {
    val result = mutableMapOf<String, List<String>>()
    fun field(name: String, value: String, rules: FieldRules.() -> Unit) {
        result[name] = FieldRules(value).apply(rules).errors
    }
}

fun validate(block: FormValidator.() -> Unit): Map<String, List<String>> =
    FormValidator().apply(block).result.filterValues { it.isNotEmpty() }

// Usage — reads like a spec
val errors = validate {
    field("firstName", form.firstName) { notBlank(); maxLength(50) }
    field("email", form.email) {
        notBlank()
        matches(Regex(".+@.+\\..+"), "Invalid email")
    }
}
```

### Why `@DslMarker` matters

Without it, inside `field { }` you could accidentally call `field(...)` from the *outer*
`FormValidator`, because outer receivers are still in scope. Nested builders then silently attach to
the wrong parent. `@DslMarker` makes the compiler reject implicit access to outer receivers of the
same DSL. Compose uses this idea too (`@LayoutScopeMarker` on `RowScope` and `ColumnScope`), which
is why `Modifier.weight()` from an outer `Row` isn't available inside a nested `Column`.

### Compose *is* a DSL

```kotlin
Column {                         // ColumnScope.() -> Unit receiver
    Text("Title")
    Row { Text("A"); Text("B") } // RowScope receiver: weight(), align() available
}
```

The difference: Compose's compiler plugin turns `@Composable` lambdas into calls that record into
the composition instead of building an object tree (see Phase 3).

### Gradle Kotlin DSL

`android { defaultConfig { minSdk = 26 } }` is the same pattern: `android` is an extension function
taking `ApplicationExtension.() -> Unit`.

---

## 5. Operator overloading (used carefully)

```kotlin
@JvmInline value class Minutes(val value: Int) {
    operator fun plus(other: Minutes) = Minutes(value + other.value)
    operator fun compareTo(other: Minutes) = value.compareTo(other.value)
}
operator fun Minutes.times(n: Int) = Minutes(value * n)

val total = Minutes(30) + Minutes(15) * 2      // Minutes(60)
if (total > Minutes(45)) { /* … */ }
```

Common operators: `plus`, `minus`, `times`, `div`, `rem`, `compareTo`, `contains` (`in`), `get`/`set`
(`[]`), `invoke` (`()`), `rangeTo` (`..`), `rangeUntil` (`..<`), `iterator`, `componentN`.

**Rule:** only overload when the meaning is obvious to every reader. `+` on durations, yes. `+` on
`Doctor` objects to "book an appointment", no.

---

## Pitfalls

1. Assuming class delegation routes the delegate's internal calls through your overrides.
2. `lazy` with the default `SYNCHRONIZED` mode in hot, main-thread-only code (small lock cost).
   Usually negligible, but know it exists.
3. `lazy` capturing a Context or View, which leaks it for the object's lifetime.
4. DSLs without `@DslMarker`: nested builders attach to the wrong parent.
5. Clever operator overloading that makes code unreadable.
6. Delegating to a mutable map (`by map`) and expecting type safety. It's a runtime cast.

---

## Interview questions

1. How does `class A(b: B) : B by b` work? What's the difference from inheritance?
2. What do `getValue`/`setValue` receive? Why does `by remember { mutableStateOf() }` need imports?
3. Explain the `lazy` thread-safety modes.
4. What does `@DslMarker` prevent? Give an example of the bug it prevents.
5. What language features make Kotlin DSLs possible?
6. When is operator overloading a bad idea?

---

## Exercises

1. **Decorator.** Write a `CachingDoctorRepository : DoctorRepository by delegate` that caches
   `getDoctor` results in memory for 5 minutes. Unit-test it with a fake delegate and a fake clock.
2. **Typed preferences.** Implement the `SettingsStore` above with `boolean`, `int`, `string` and
   `enum` delegates, plus Robolectric or fake-SharedPreferences tests.
3. **Validation DSL.** Build the form-validation DSL with `@DslMarker` and use it for the Edit
   Personal Info form rules (name, birth date, zip code). Then remove `@DslMarker` and write the bug
   it prevents.
4. **Mini Compose clone.** Write a tiny `ui { column { text("a"); row { text("b") } } }` DSL that
   prints an indented tree. Notice how scopes restrict which functions are available.
5. **Read decompiled code** for `var x by remember { mutableStateOf(0) }` and find the
   `getValue`/`setValue` calls.

---

## Resources (with what you'll learn there)

### Official documentation
- **Delegation**: https://kotlinlang.org/docs/delegation.html
  - Class delegation with `by` (implementing an interface by forwarding to an object), overriding
    selected members, and how it replaces inheritance.
- **Delegated properties**: https://kotlinlang.org/docs/delegated-properties.html
  - `lazy` (and its thread-safety modes), `observable`/`vetoable`, `Delegates.notNull`, map-backed
    properties, `getValue`/`setValue` operator conventions, `provideDelegate`, and local
    delegated properties.
- **Type-safe builders**: https://kotlinlang.org/docs/type-safe-builders.html
  - Lambdas with receivers, `@DslMarker` to prevent scope leaks, and building HTML/Gradle-like
    DSLs.
- **Operator overloading**: https://kotlinlang.org/docs/operator-overloading.html
  - `plus`, `get`/`set`, `invoke`, `contains`, `rangeTo`, `compareTo`, and the conventions DSLs
    rely on.

### Books
- **Kotlin in Action, 2nd ed.**, chapters on conventions/delegated properties and DSLs
  - How `by lazy` and `by mutableStateOf` compile, and step-by-step DSL construction (including
    `@DslMarker`).
- **Effective Kotlin, 2nd ed.**, items "Consider defining a DSL for complex object creation" and "Use property delegation to extract common property patterns"
  - When DSLs help, and when they hurt readability.

### Source reading and articles
- **Compose `SnapshotState.kt`** (androidx source, `getValue`/`setValue` extensions for `State`/`MutableState`): https://cs.android.com/ (search "SnapshotState.kt")
  - The real reason `var x by mutableStateOf(0)` works: operator extension functions on `State`.
- **Gradle Kotlin DSL primer**: https://docs.gradle.org/current/userguide/kotlin_dsl.html
  - A production DSL you use daily: extensions, accessors, and configuration blocks.
- **"Kotlin delegates in Android development"** / **"Property delegates for SharedPreferences/SavedStateHandle"**, ProAndroidDev articles
  - Practical delegates (`savedStateHandle.saveable`, preference delegates) and their pitfalls.
- **"Building DSLs in Kotlin"**, KotlinConf talks (e.g., "Kotlin DSLs in 2023" / Ktor routing DSL talks)
  - How library authors design DSLs (Ktor routing, Gradle, kotlinx.html).

---

## Checklist

- [ ] I built a decorator with class delegation and tested it
- [ ] I wrote custom property delegates with ReadWriteProperty
- [ ] I built a DSL with @DslMarker and can explain the bug it prevents
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
