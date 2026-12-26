# Functions, Lambdas, `inline` and `reified`

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** file 01

## Why it matters

Compose is built on lambdas (`content: @Composable () -> Unit`, `onClick: () -> Unit`). Coroutines
are built on suspend lambdas. The standard library (`let`, `apply`, `map`, `filter`) is built on
`inline` functions. If you understand how lambdas compile, you can:
- avoid hidden allocations in hot paths,
- explain why `return` works inside `forEach` but not inside `Runnable { }`,
- write your own `inline reified` helpers (like `hiltViewModel<T>()` and `getSystemService<T>()`).

---

## 1. Functions are values

```kotlin
// Function types
val onClick: () -> Unit = { println("clicked") }
val formatter: (Int) -> String = { "$it min" }
val validator: (String, Int) -> Boolean = { text, max -> text.length <= max }
val nullableFn: (() -> Unit)? = null              // a nullable function
val returnsNullable: () -> Unit? = { null }        // a function returning Unit?
```

Ways to get a function value:

```kotlin
fun isAdult(age: Int) = age >= 18

val a: (Int) -> Boolean = ::isAdult              // function reference
val b: (Int) -> Boolean = { it >= 18 }           // lambda
val c: (Int) -> Boolean = fun(age: Int) = age >= 18   // anonymous function
val d: (String) -> Int = String::length          // unbound member reference
val e: () -> Int = "hello"::length               // bound reference (receiver fixed)
```

### Function types with receiver

`String.() -> Unit` is a function where `this` is a `String`. This is the foundation of DSLs and of
`apply`, `with` and `buildString`:

```kotlin
val shout: String.() -> String = { uppercase() + "!" }   // `this` is the String
"hi".shout()           // "HI!"
shout("hi")            // also valid

fun buildGreeting(block: StringBuilder.() -> Unit): String =
    StringBuilder().apply(block).toString()

val text = buildGreeting {
    append("Hello, ")    // `this` is StringBuilder
    append("doctor")
}
```

Compose uses receivers everywhere: `RowScope.() -> Unit` is why `Modifier.weight()` is only
available inside a `Row`.

---

## 2. Default and named arguments, `@JvmOverloads`

```kotlin
fun PrimaryButton(
    text: String,
    onClick: () -> Unit,
    enabled: Boolean = true,
    height: Dp = 50.dp,
)

PrimaryButton(text = "Save", onClick = ::save, height = 56.dp)   // skip `enabled`
```

How defaults compile: the compiler generates one extra **synthetic** method
`PrimaryButton$default(..., int mask, Object marker)`. A bitmask says which arguments were
omitted, and the defaults are computed inside.

**Binary compatibility consequence** (you hit this with Material3!): adding a parameter, even one
with a default, changes the JVM signature. Code compiled against the old version calls a method
that no longer exists, which gives `NoSuchMethodError` at runtime. Libraries add an overload or keep
a hidden deprecated version for compatibility.

`@JvmOverloads` generates real Java overloads for each trailing default, for Java callers and
custom Views.

---

## 3. Lambdas and closures

A lambda can **capture** variables from its surrounding scope:

```kotlin
fun counter(): () -> Int {
    var count = 0                // captured and MUTATED
    return { ++count }
}
val next = counter()
next(); next()                   // 1, 2
```

How it compiles:
- A captured `val` is copied into a field of the lambda object.
- A captured **mutated `var`** is wrapped in a `Ref.IntRef` (a small heap object) so both the
  function and the lambda see the same value. That's an extra allocation.

A non-inline lambda compiles to:
- **No captures**: a singleton instance, so no allocation per call.
- **With captures**: a new object every time the lambda expression is evaluated.

Since Kotlin 2.0, lambdas compile with `invokedynamic` (`LambdaMetafactory`) by default instead of
generated classes, which means smaller APKs. The capture rules are the same.

**Why this matters in Compose:** a lambda that captures an unstable value is a new instance each
time, which can defeat skipping. With *strong skipping mode* (default since Kotlin 2.0.20), the
Compose compiler automatically `remember`s lambdas based on their captures, so this matters less
than it used to. See Phase 3.

---

## 4. `inline` functions: what they really do

```kotlin
inline fun <T> measure(label: String, block: () -> T): T {
    val start = System.nanoTime()
    val result = block()
    println("$label took ${System.nanoTime() - start} ns")
    return result
}

val users = measure("load") { repository.load() }
```

With `inline`, the compiler **copies the function body and the lambda body into the call site**.
No lambda object is created, and no virtual call is made. The call above becomes roughly:

```kotlin
val start = System.nanoTime()
val result = repository.load()
println("load took ${System.nanoTime() - start} ns")
val users = result
```

### Benefits
1. **No allocation** for the lambda. That's why `map`, `filter`, `let` and `forEach` cost nothing
   extra.
2. **Non-local returns**: `return` inside the lambda returns from the *enclosing* function.
3. **`reified` type parameters** (section 6).
4. Inside the inlined lambda you can call `suspend` functions if the caller is suspend. That's why
   `forEach { delay(100) }` works in a coroutine.

### Costs
- Bigger bytecode at every call site. Only inline small functions that take lambdas.
- An inline function can't be recursive.
- A **public** inline function can only use public API. Its body is copied into *other* modules,
  so it can't touch `private` or `internal` members (`@PublishedApi internal` is the escape hatch).
- Changing an inline function's body requires recompiling callers. That matters for libraries:
  inline bodies are frozen into consumers.

### Non-local return

```kotlin
fun findFirstAdult(ages: List<Int>): Int? {
    ages.forEach {
        if (it >= 18) return it       // returns from findFirstAdult — allowed because forEach is inline
    }
    return null
}

fun process(items: List<Int>) {
    items.forEach {
        if (it < 0) return@forEach    // label: skip just this element (like `continue`)
        println(it)
    }
}
```

### `noinline` and `crossinline`

```kotlin
inline fun runTwice(
    first: () -> Unit,
    noinline second: () -> Unit,        // not inlined: can be stored or passed on
) {
    first()
    handler.post(second)                 // storing requires a real object → noinline
}

inline fun runOnMain(crossinline block: () -> Unit) {
    handler.post { block() }             // block runs inside ANOTHER lambda (a Runnable)
}                                         // crossinline = inlined, but non-local return forbidden
```

| Modifier | Inlined? | Non-local `return`? | Can be stored or passed on? |
|---|---|---|---|
| (default in an inline fn) | yes | yes | no |
| `crossinline` | yes | **no** | only inside another lambda |
| `noinline` | no | no | yes |

Why does `crossinline` exist? `return` inside `block` would try to return from the outer function,
but by the time the `Runnable` runs, that function has already finished. The compiler forbids it.

---

## 5. Scope functions: choose by intent

| Function | Object as | Returns | Typical intent |
|---|---|---|---|
| `let` | `it` | lambda result | null-check and transform: `x?.let { use(it) }` |
| `run` | `this` | lambda result | compute something using an object's members |
| `with(x)` | `this` | lambda result | "with this object, do several things" (not an extension) |
| `apply` | `this` | the object | configure: `Intent().apply { putExtra(...) }` |
| `also` | `it` | the object | side effect in a chain: `.also { log(it) }` |

All five are `inline`, so they cost nothing at runtime. The cost is **readability**. Pitfalls:
- Nested scope functions with `this`/`it` shadowing make code unreadable. Name the parameter:
  `user?.let { u -> ... }`.
- `x?.let { } ?: run { }` is not an if/else. If the `let` block returns `null`, the `run` block runs
  too. Prefer a plain `if (x != null)` when you mean an if/else.

---

## 6. `reified` type parameters

The JVM erases generics: at runtime `List<String>` is just `List`. So this doesn't compile:

```kotlin
fun <T> isOfType(value: Any): Boolean = value is T   // ❌ Cannot check for erased type T
```

An `inline` function's body is copied to the call site, where `T` is known. `reified` lets you use
`T` as a real class:

```kotlin
inline fun <reified T> Any.isOfType(): Boolean = this is T

inline fun <reified T : Any> Context.systemService(): T =
    getSystemService(T::class.java)          // T::class works

inline fun <reified T> Gson.fromJson(json: String): T =
    fromJson(json, object : TypeToken<T>() {}.type)   // keeps full generic type
```

Real examples you already use: `hiltViewModel<T>()`, `navArgs<T>()`, `getSystemService<T>()`,
`filterIsInstance<T>()` and `typeOf<T>()` (kotlinx.serialization's `serializer<T>()`).

Limits: `reified` only works in `inline` functions, and you can't call it from Java.

---

## 7. Extension functions: static dispatch

```kotlin
fun String.isValidEmail(): Boolean = contains("@") && contains(".")
```

This compiles to a **static method** `isValidEmail(String receiver)`. Consequences:
- Extensions **can't access private members** of the class.
- Extensions are **resolved statically** by the *declared* type, not the runtime type:

```kotlin
open class Shape
class Circle : Shape()
fun Shape.name() = "shape"
fun Circle.name() = "circle"

val s: Shape = Circle()
println(s.name())    // "shape" — no polymorphism for extensions!
```

- If a member and an extension have the same signature, **the member always wins**.
- Extension *properties* can't have backing fields: `val String.firstChar get() = this[0]`.

Use extensions to add behaviour without inheritance (`Modifier.shimmer()`, `Context.openSettings()`).
Don't use them to hide core logic that belongs in the class.

---

## 8. Higher-order function design

When you design APIs that take lambdas:
- Put the lambda **last** so trailing-lambda syntax works.
- Use **SAM conversions** for Java interfaces, and `fun interface` for your own single-method
  interfaces (it also gives a readable type name and room to evolve):

```kotlin
fun interface Validator { fun validate(input: String): Boolean }
val notEmpty = Validator { it.isNotBlank() }
```

- Prefer `(T) -> Unit` callbacks for UI events. That's the standard Compose shape.
- If a lambda is called many times in a hot loop and the function is small, make the function
  `inline`.

---

## 9. Tail recursion and local functions

```kotlin
tailrec fun gcd(a: Int, b: Int): Int = if (b == 0) a else gcd(b, a % b)   // compiled to a loop
```

`tailrec` only works when the recursive call is the very last operation. Local functions (functions
inside functions) are useful for helpers that need the outer function's parameters. They compile to
a lambda-like object if they capture variables.

---

## Pitfalls

1. Large `inline` functions copied into many call sites bloat the APK.
2. `return` inside a non-inline lambda is a compile error. Use `return@label`.
3. Mixing `?.let { } ?: run { }` as an if/else breaks when the `let` block returns null.
4. Expecting polymorphism from extension functions.
5. Adding a default parameter to a public library function breaks binary compatibility for already
   compiled callers.
6. A captured `var` modified from a lambda allocates a `Ref` and isn't thread-safe.

---

## Interview questions

1. What does `inline` do at the bytecode level? What are its costs?
2. Explain `noinline` and `crossinline` with an example where each is required.
3. Why can't you use `T::class` in a normal generic function? How does `reified` fix it?
4. How are extension functions compiled? Why don't they support polymorphism?
5. What's the difference between `let`, `apply`, `also`, `run` and `with`? When does
   `?.let {} ?: run {}` misbehave?
6. How does a lambda that captures a mutable local variable work?
7. Why did adding a parameter to `Slider` in Material3 crash apps compiled against an older version?
8. What's a function type with receiver? Where does Compose use it?

---

## Exercises

1. **Bytecode reading.** In Android Studio, open a file using `measure { }`, then go to *Tools →
   Kotlin → Show Kotlin Bytecode → Decompile*. Compare an `inline` and a non-inline version. Write
   down what changed.
2. **Write `inline reified` helpers** for your app:
   - `inline fun <reified T : Enum<T>> String.toEnumOrNull(): T?`
   - `inline fun <reified T> Bundle.parcelableCompat(key: String): T?` (it handles the API 33
     change)
3. **DSL starter.** Write a tiny `html { body { p("text") } }` builder with function types with
   receiver (you'll extend it in file 06).
4. **Scope-function cleanup.** Find 3 places in your apps with nested `let`/`apply`/`run`. Rewrite
   them for readability.
5. **Non-local return quiz.** Write 5 snippets mixing `forEach`, `return`, `return@forEach` and a
   non-inline lambda. Predict the output, then run them.

---

## Resources (with what you'll learn there)

### Official documentation
- **Higher-order functions and lambdas**: https://kotlinlang.org/docs/lambdas.html
  - Function types, lambda syntax, trailing lambdas, `it`, function references (`::foo`),
    anonymous functions, closures, and receivers (`A.() -> B`).
- **Inline functions**: https://kotlinlang.org/docs/inline-functions.html
  - How inlining removes lambda allocations, non-local returns, `noinline`, `crossinline`,
    `reified` type parameters, and inline properties.
- **Scope functions**: https://kotlinlang.org/docs/scope-functions.html
  - `let`/`run`/`with`/`apply`/`also`: the comparison table (receiver vs argument, return value)
    and guidance on when to use each.
- **Extensions**: https://kotlinlang.org/docs/extensions.html
  - Extensions are resolved **statically**, nullable receivers, extension properties, and
    companion extensions.
- **Backward compatibility guidelines for library authors**: https://kotlinlang.org/docs/api-guidelines-backward-compatibility.html
  - Why changing a public `inline` function's body or default arguments can break binary
    compatibility (the code is copied into callers). It's directly relevant to `newdesign`.

### Books
- **Effective Kotlin, 2nd ed.** (Marcin Moskała)
  - Items "Use inline modifier for functions with parameters of functional types", "Consider
    using inline value classes", "Avoid unnecessary object creation", and the function-type
    chapters.
- **Functional Kotlin** (Marcin Moskała)
  - Function types, lambdas, collection processing, and scope functions in depth.

### Articles (search by exact title)
- **"Exploring Kotlin's hidden costs"** (Parts 1–3), Christophe Beyls (Medium, 2017)
  - What the compiler generates for lambdas, companion objects, varargs, delegated properties
    and ranges. Older, so compare with today's compiler output (Show Kotlin Bytecode → Decompile).
- **"Inline functions in Kotlin: when and why"** / **"Kotlin reified type parameters"**, kt.academy (Marcin Moskała's blog)
  - Practical examples of `reified` (`inline fun <reified T> Gson.fromJson()`), and when inlining
    hurts (code size).
- **"Mastering Kotlin scope functions"**, Android Developers / kt.academy articles
  - Readability rules: avoid nesting, prefer `?.let` for null checks, `apply` for configuration.

---

## Checklist

- [ ] I can explain inline, noinline and crossinline with code
- [ ] I wrote two `reified` helpers used in a real project
- [ ] I read decompiled bytecode for an inline and a non-inline function
- [ ] I know why extensions are statically dispatched
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
