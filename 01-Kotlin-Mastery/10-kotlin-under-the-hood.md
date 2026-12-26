# Kotlin Under the Hood: Compiler, Bytecode, K2 and Interop

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** files 01–09

## Why it matters

Seniors debug problems that live *below* the source code:
- a `NoSuchMethodError` from a library version mismatch (your Material3 Slider crash),
- R8 removing a class that is only used through reflection,
- slow builds from annotation processing,
- Java callers that can't use your Kotlin API.

Knowing what the compiler produces turns these from mysteries into 10-minute fixes.

---

## 1. The compilation pipeline

```
.kt sources
   │
   ▼
Frontend (K2 / "FIR"): parse → resolve names and types → check (errors, warnings)
   │
   ▼
IR (intermediate representation) ── compiler plugins run here (Compose, serialization, Parcelize…)
   │
   ▼
Backends:  JVM bytecode (.class)  |  JS  |  Wasm  |  Native (LLVM → iOS/macOS binaries)
   │
   ▼  (Android only)
D8: .class → .dex      R8: shrink + optimize + obfuscate + dex (release builds)
   │
   ▼
APK / AAB → ART on device: interpreted / JIT / AOT (baseline profiles decide what gets AOT-compiled)
```

### K2 (Kotlin 2.0+)

The new frontend:
- up to ~2× faster compilation,
- smarter smart casts,
- consistent rules across JVM, JS and Native (important for KMP).

Compiler plugins had to be rewritten for K2. That's why the **Compose compiler moved into the
Kotlin repo** (the `org.jetbrains.kotlin.plugin.compose` Gradle plugin) and now ships with each
Kotlin version.

### Compiler plugins you use

| Plugin | What it generates |
|---|---|
| Compose | adds `$composer`/`$changed` params, groups, skipping logic, remembers lambdas |
| kotlinx.serialization | `$serializer` classes for `@Serializable` types (no reflection) |
| Parcelize | `Parcelable` implementations |
| all-open / no-arg | opens classes / adds constructors for Spring and JPA |
| Power-assert | rich assertion failure messages in tests |

### KSP vs kapt

- **kapt** runs *Java* annotation processors. It must generate Java stubs from Kotlin first, which
  is slow and loses Kotlin information (nullability, `internal`, default args).
- **KSP** reads Kotlin directly and is up to ~2× faster. Hilt/Dagger, Room and Moshi support KSP.
- Your Pro build still applies `kotlin-kapt` *and* KSP. Moving everything to KSP and removing kapt
  is a free build-speed win (check that every processor supports KSP first).

---

## 2. Reading bytecode: your most useful debugging habit

In Android Studio: **Tools → Kotlin → Show Kotlin Bytecode → Decompile**. Things to look at:

| Kotlin | JVM reality |
|---|---|
| top-level `fun f()` in `Utils.kt` | `public final class UtilsKt { public static final void f() }` (`@file:JvmName("Utils")` renames it) |
| `val name: String` | private field + `getName()` |
| `var x` | field + `getX()` + `setX()` |
| `const val` | `public static final` constant, **inlined into callers** |
| `object Foo` | class with a static `INSTANCE` field |
| `companion object` | static nested class `Companion` + static field `Companion` |
| default args | extra `f$default(…, int mask, Object)` method |
| `suspend fun` | extra `Continuation` param, returns `Object` |
| extension `fun String.x()` | static method `x(String $this$x)` |
| `internal fun f()` | public in bytecode, but name-mangled: `f$app_debug` |
| value class param | mangled method name: `load-2xA4b1c` |
| non-null parameter of a public function | `Intrinsics.checkNotNullParameter(param, "param")` at the start |

That last row is why Java callers passing `null` get an immediate, clear
`NullPointerException: Parameter specified as non-null is null`.

---

## 3. Binary compatibility: why the Slider crashed

**Source compatibility:** your code still *compiles* against the new version.
**Binary compatibility:** code *already compiled* against the old version still *runs* with the new
version.

`newdesign` was compiled against Material3 1.4, which has `Slider(…signature A…)`. Pro ran it with
Material3 1.5, where that function's JVM signature had changed (added parameters, so a different
`$default` method). The bytecode called a method that didn't exist, which threw `NoSuchMethodError`
at runtime, while everything compiled fine.

Changes that **break binary compatibility** even though source stays fine:
- adding a parameter (even with a default value),
- changing a parameter or return type (even `List` → `Collection`),
- changing `val` to `var` or the reverse (adds or removes a setter),
- moving a top-level function to another file (the class name changes: `AKt` → `BKt`),
- turning a class into a value class, or the reverse,
- changing an `inline` function's body (callers keep the old copy, which is a behavior mismatch
  rather than a crash),
- changing a `const val` (callers keep the old value).

**Defenses for library authors (like your `newdesign`):**
1. The **Binary Compatibility Validator** Gradle plugin dumps the public API into a `.api` file. CI
   fails when it changes unexpectedly.
2. Keep the old overload with `@Deprecated(level = DeprecationLevel.HIDDEN)` when adding
   parameters. It stays in bytecode for old callers but is hidden from new code.
3. Avoid exposing third-party types or overloads whose signatures change often (what you did by
   writing your own `StepTrack`).
4. Use **explicit API mode** so every public declaration is deliberate.
5. Since Kotlin 2.5, **`@IntroducedAt`** on a new optional parameter makes the compiler generate the
   hidden old overloads for you (instead of writing step 2 by hand).

```kotlin
// Adding a parameter compatibly
@Deprecated("Use the overload with state", level = DeprecationLevel.HIDDEN)
@Composable
fun BottomActionBar(buttonText: String, onClick: () -> Unit /* old params */) =
    BottomActionBar(buttonText = buttonText, onClick = onClick, state = null)
```

---

## 4. Java interop annotations

| Annotation | Effect |
|---|---|
| `@JvmStatic` | real static method for companion or object members |
| `@JvmField` | exposes a public field instead of getter/setter |
| `@JvmOverloads` | generates overloads for default arguments |
| `@JvmName("x")` | renames in bytecode (solves signature clashes, e.g. `List<String>` vs `List<Int>`) |
| `@Throws(IOException::class)` | declares checked exceptions for Java callers |
| `@JvmSuppressWildcards` / `@JvmWildcard` | controls `? extends` generation (needed with Dagger: `Set<@JvmSuppressWildcards Plugin>`) |
| `@JvmRecord` | compiles a data class to a Java record (JVM 16+) |

Why Dagger sometimes needs `@JvmSuppressWildcards`: Kotlin generates `List<? extends Foo>` for
parameters of covariant types (declaration-site variance from file 04). Dagger then looks for a
binding of `List<? extends Foo>` and fails.

---

## 5. Reflection and R8

- `kotlin-reflect` is a big library (~3 MB). Avoid it on Android. Use `::class.java`, `typeOf<T>()`
  and compile-time code generation (KSP, serialization) instead.
- R8 removes unused code and renames classes. Anything accessed **by name** at runtime needs keep
  rules:
  - Gson/Moshi-reflection models,
  - classes referenced in XML or the manifest (AAPT generates rules automatically),
  - JNI,
  - `Class.forName`.
- kotlinx.serialization generates serializers at compile time, so it needs few or no extra keep
  rules. That's one reason to prefer it over Gson.
- Obfuscated stack traces need the `mapping.txt` from that exact build. Upload it to your crash
  reporter (Phase 9).

---

## 6. Memory and performance details

- **Lambdas:** non-capturing ones are singletons. Capturing ones allocate per evaluation (file 02).
- **Boxing:** `Int?` and generics box. `IntArray` doesn't (file 01).
- **Ranges and loops:** `for (i in 0 until n)` and `for (i in list.indices)` compile to plain
  index loops, with no `IntRange` allocation. Chained calls like `(0 until n).map { }` allocate a
  range object and a result list. Prefer the `for` loop in hot paths, and check the decompiled
  bytecode when in doubt.
- **String templates** compile to `StringBuilder` / `StringConcatFactory`. They're cheap, but
  avoid building strings in tight loops or composable bodies.
- **`lazy`** allocates a holder plus a lock object. Fine for most properties, not for millions of
  objects.
- **`data class` `copy` in reducers** allocates a new object per update. Usually fine. Measure
  before micro-optimizing.

---

## 7. Kotlin versions and the ecosystem: staying current

- Kotlin follows a **language release** (2.0, 2.1, 2.2…) roughly every 6 months, plus tooling
  releases (2.x.20).
- Read **"What's new in Kotlin 2.x"** for every release. It takes 30 minutes and keeps you ahead.
- Track **KEEP** proposals for upcoming features, such as rich errors.
- Align versions: Kotlin ↔ Compose compiler (now bundled) ↔ KSP (since KSP 2.3 it has its own
  version numbers; check its minimum requirements) ↔ AGP.

---

## Pitfalls

1. Treating "it compiles" as "it's compatible" for library updates.
2. Keeping kapt around when KSP is available.
3. Adding `kotlin-reflect` for convenience on Android.
4. Missing R8 keep rules for reflection-based JSON. Release-only crashes are the classic symptom.
5. Changing a published library's `const val` or `inline` function and expecting consumers to pick
   it up without recompiling.
6. Exposing Kotlin APIs to Java without `@JvmStatic`/`@JvmOverloads`, which gives ugly
   `Companion.INSTANCE` calls.

---

## Interview questions

1. Walk through what happens from a `.kt` file to code running on ART.
2. What changed with the K2 compiler? Why did the Compose compiler move into the Kotlin repo?
3. KSP vs kapt: why is KSP faster?
4. What's the difference between source and binary compatibility? Give three changes that break
   binary compatibility only.
5. How would you add a parameter to a public library function without breaking existing apps?
6. Why do non-null Kotlin parameters fail fast when called from Java with `null`?
7. Why might a release build crash with a JSON parsing error when debug works?
8. What do `@JvmStatic`, `@JvmOverloads` and `@JvmName` do?

---

## Exercises

1. **Bytecode tour.** Decompile a file containing: a top-level function, a `const val`, a companion
   object, a default-argument function, an extension, an `internal` function and a value-class
   parameter. Annotate each JVM construct.
2. **Binary compatibility validator.** Add `org.jetbrains.kotlinx.binary-compatibility-validator` to
   a copy of `newdesign`, run `apiDump`, then add a parameter to a component and run `apiCheck`.
   Fix it with a hidden deprecated overload.
3. **kapt → KSP.** In a branch of MedicaProf Pro, check which processors still use kapt, migrate
   them to KSP, remove the kapt plugin and measure the build time difference.
4. **R8 experiment.** Build a release variant of a scratch app using Gson with a model class and no
   keep rules. Reproduce the crash, then fix it two ways: with keep rules, and by migrating to
   kotlinx.serialization.
5. **Post-mortem.** Write a half-page post-mortem of the Slider `NoSuchMethodError`: root cause,
   detection, fix, prevention (the validator plus avoiding volatile third-party overloads).

---

## Resources (with what you'll learn there)

### Official documentation
- **What's new in Kotlin**: https://kotlinlang.org/docs/whatsnew.html (read every release's page)
  - New language features (guards in `when`, context parameters, multi-dollar interpolation),
    compiler and Gradle plugin changes, and deprecations.
- **K2 compiler migration guide**: https://kotlinlang.org/docs/k2-compiler-migration-guide.html
  - What changed with the K2 frontend (smart casts, resolution changes), and how to migrate
    compiler plugins and build settings.
- **Calling Kotlin from Java**: https://kotlinlang.org/docs/java-to-kotlin-interop.html
  - How Kotlin compiles to the JVM: `@JvmStatic`, `@JvmOverloads`, `@JvmField`, `@JvmName`,
    `@file:JvmName`, properties as getters/setters, companion objects, and checked exceptions
    (`@Throws`).
- **Backward compatibility guidelines for library authors**: https://kotlinlang.org/docs/api-guidelines-backward-compatibility.html
  - Source vs binary vs behavioral compatibility, and changes that break binaries (default
    arguments, inline functions, data classes). Essential for `newdesign`.
- **Binary Compatibility Validator**: https://github.com/Kotlin/binary-compatibility-validator
  - Dumping the public API (`.api` files) and failing the build on accidental breaking changes.
    This plugin is now in maintenance mode. New work happens in the Kotlin Gradle plugin's built-in
    `abiValidation` (still experimental):
    https://kotlinlang.org/docs/gradle-binary-compatibility-validation.html
- **KSP (Kotlin Symbol Processing)**: https://kotlinlang.org/docs/ksp-overview.html
  - How annotation processors read Kotlin code without kapt stubs (Room, Moshi, Hilt via KSP),
    and why it's faster.
- **Shrink, obfuscate, and optimize your app (R8)**: https://developer.android.com/build/shrink-code
  - What R8 does to your Kotlin code (tree shaking, inlining, class merging, obfuscation), keep
    rules, and reading `mapping.txt`.

### Books
- **Kotlin in Action, 2nd ed.**, appendix and interop sections
  - How language features map to bytecode.
- **Effective Kotlin, 2nd ed.**, part "Efficiency"
  - The costs of lambdas, object creation, inline classes, and collection processing.

### Articles and tools (search by exact title)
- **Jake Wharton's blog**: https://jakewharton.com/ (series "D8 Optimizations", "R8 Optimization: …")
  - How D8 desugars Java 8+ features, and how R8 optimizes Kotlin idioms (null checks, lambdas,
    `when` over enums) at the bytecode level.
- **"Exploring Kotlin's hidden costs"**, Christophe Beyls (Medium, 2017)
  - The generated code behind common constructs. Verify against the current compiler.
- **IntelliJ/Android Studio "Show Kotlin Bytecode" → "Decompile"**
  - The fastest way to see what your Kotlin turns into. Use it while reading this file.
- **"Writing your first Kotlin compiler plugin"** / **"Compose compiler internals"** (KotlinConf talks, e.g., Kevin Most, Leland Richardson)
  - How compiler plugins (like Compose) transform code, which explains `@Composable`'s extra
    parameters.

---

## Checklist

- [ ] I can describe the pipeline from source to ART
- [ ] I can list 5 binary-incompatible changes and how to avoid them
- [ ] I ran the Binary Compatibility Validator on a copy of newdesign
- [ ] I wrote the Slider post-mortem
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
