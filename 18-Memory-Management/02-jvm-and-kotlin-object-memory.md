# JVM and Kotlin Object Memory

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** file 01, Phase 1 files 02 (inline, lambdas), 03 (value classes), 05 (collections) and 10 (Kotlin under the hood)

## Why it matters

Every `data class`, lambda, boxed `Int`, `HashMap` entry and `String` costs memory, and every
allocation costs time (and later, GC work). Seniors can estimate **how big** objects are, know
which Kotlin features **allocate hidden objects**, choose the right **reference type**
(strong/soft/weak/phantom), and pick memory-efficient collections. They also know that much of
the old advice ("never use enums on Android") is outdated.

---

## 1. Object layout: what an object really costs

Every object has a **header** plus its fields, **padded** to an alignment (8 bytes).

**ART (Android):**
- header = **8 bytes**: a 4-byte class pointer + a 4-byte lock word (monitor, hash code, GC state).
- References are **4 bytes** (32-bit compressed, because the ART heap fits under 4 GB).
- Arrays add a 4-byte length.

**HotSpot (server JVM, 64-bit, compressed class pointers):**
- header = **12 bytes** (8-byte mark word + 4-byte class pointer). Newer JDKs have "compact
  object headers" (8 bytes) as an option.
- References are 4 bytes with compressed oops (heaps < 32 GB).

**Examples (ART, approximate):**

| Object | Size |
|---|---|
| `java.lang.Object` | 8 B |
| `Integer` (boxed) | 8 + 4 = 12 → **16 B** |
| `Long` / `Double` (boxed) | 8 + 8 = **16 B** |
| `IntArray(1000)` | 8 + 4 + 4000 ≈ **4 KB** |
| `List<Int>` with 1000 elements (`ArrayList`) | array of 1000 refs (≈ 4 KB) + 1000 `Integer`s (~16 KB, except cached ones) ≈ **20 KB** |
| `HashMap<String, Int>` entry | `Node` (header + hash + key + value + next ≈ 24–32 B) + the boxed value + a table slot |
| `String` "Hello" | `String` object (~16–24 B) + characters (1 byte each when compressed to Latin-1, 2 bytes otherwise) |

- **Shallow size:** the object itself. **Retained size:** everything that would be freed if this
  object were collected (everything only it keeps alive). Heap dump tools show both (file 05).
- On HotSpot you can measure sizes with **JOL** (Java Object Layout). On Android, use the heap
  dump in the Memory Profiler.

---

## 2. Boxing: the hidden allocator

Primitives (`Int`, `Long`, `Double`, `Boolean`) are stored unboxed **only** when the compiler
knows the exact non-null type. They're **boxed** when:
- nullable: `Int?`,
- generic: `List<Int>`, `Map<String, Long>`, `T`,
- passed as `Any` or an interface,
- stored in most collections.

```kotlin
val a: Int = 5            // primitive int
val b: Int? = 5           // java.lang.Integer (boxed)
val list = listOf(1, 2)   // List<Integer>, each element boxed
```

- `Integer.valueOf` caches **-128..127**. Outside that range, every boxing allocates. That's also
  why `===` on boxed numbers is unreliable.
- **Fixes:** primitive arrays (`IntArray`, `LongArray`, `FloatArray`), and primitive collections:
  - **androidx.collection:** `IntList` / `MutableIntList`, `IntIntMap`, `IntObjectMap`,
    `ScatterMap`, `LongSparseArray`. Compose itself uses these internally, and the library is
    Kotlin Multiplatform.
  - Android's `SparseArray` / `SparseIntArray` (int keys, no boxing; slower lookups for big sizes).
  - `ArrayMap` / `ArraySet`: smaller than `HashMap` for small maps (< ~1000 items), slower for big ones.
- Compose: `mutableIntStateOf`, `mutableLongStateOf`, `mutableFloatStateOf` avoid boxing on every
  write, unlike `mutableStateOf<Int>` (file 08).

---

## 3. Kotlin features and their hidden allocations

| Feature | Allocation? |
|---|---|
| **Non-capturing lambda** (`{ x -> x * 2 }`) | one singleton instance, no allocation per call |
| **Capturing lambda** (uses local vars or `this`) | **a new object** each time the expression runs |
| Captured `var` modified in a lambda | wrapped in `Ref.IntRef` / `Ref.ObjectRef` (an extra object) |
| **`inline fun`** with lambda parameters (`map`, `filter`, `let`, `forEach`) | no lambda object: the code is inlined |
| **`value class`** (`@JvmInline value class PatientId(val raw: String)`) | no wrapper, **unless** used as nullable, generic, or through an interface (then it's boxed) |
| `data class` `copy()` | a new object each time (fine, but don't copy in a hot loop) |
| `by lazy { }` | a `Lazy` object + a lock object (use `LazyThreadSafetyMode.NONE` on the main thread to skip synchronization; it still allocates the holder) |
| `listOf(...).map { }.filter { }` | **an intermediate list per step** |
| `asSequence().map { }.filter { }.toList()` | no intermediate lists, but iterator and lambda objects; worth it for long chains on big collections |
| String templates `"$a $b"` | a `StringBuilder` and a new `String` each time |
| Varargs `fun f(vararg x: Int)` | a new array per call |
| Extension properties, `object`, `companion object` | no per-call allocation (singletons are created once) |
| Coroutines `suspend` calls | a continuation object per suspending call that actually suspends (state machine, Phase 1 file 10) |

**Rules of thumb:**
- In **hot paths** (drawing, scrolling, per-frame code, tight loops on large data), avoid capturing
  lambdas, boxing, intermediate collections and string building.
- Elsewhere, **readability wins**. ART allocates small objects very quickly (thread-local bump
  allocation). Optimize where the profiler shows a problem (file 09).

---

## 4. Strings

- **Immutable:** every `+`, `substring`, `replace`, `format` or template creates new strings.
- Build in loops with `buildString { }` / `StringBuilder`.
- **Compact strings:** modern ART and JDK store Latin-1 strings with 1 byte per character, and
  other strings (Arabic, emoji) with 2 bytes per UTF-16 unit. Arabic UI text uses more memory than
  English. That's usually irrelevant, except for huge texts.
- **Interning:** string literals are interned (shared). `String.intern()` on runtime strings
  is rarely worth it.
- **Large JSON as one String** (for example a 20 MB response) → `OutOfMemoryError` risk. Stream it
  instead: OkHttp `ResponseBody.source()` + kotlinx.serialization `decodeFromBufferedSource` or
  Moshi streaming (Phase 5).

---

## 5. Reference types

| Type | Collected when | Typical use |
|---|---|---|
| **Strong** (normal) | never while reachable | everything |
| **`SoftReference`** | the GC *may* clear it under memory pressure | old-style memory caches. **On Android, prefer `LruCache` with an explicit size**: ART clears soft references unpredictably, and they make the GC's job harder |
| **`WeakReference`** | at the next GC once only weakly reachable | caches keyed by objects (`WeakHashMap`), listeners that must not keep an owner alive, LeakCanary's detection |
| **`PhantomReference`** + `ReferenceQueue` | after the object is finalized, before memory is reclaimed | cleanup of native resources |
| **`java.lang.ref.Cleaner`** (API 33+ on Android, JDK 9+) | registers cleanup actions when an object becomes phantom reachable | replacing `finalize()` for native handles |

```kotlin
// WeakReference: don't keep an Activity alive from a long-lived object
class ProgressPublisher {
    private var listenerRef: WeakReference<(Int) -> Unit>? = null
    fun setListener(l: (Int) -> Unit) { listenerRef = WeakReference(l) }
    fun publish(p: Int) { listenerRef?.get()?.invoke(p) }
}
// Better: lifecycle-aware APIs (Flow collected with repeatOnLifecycle) that make this unnecessary.
```

**Warnings:**
- A `WeakReference` to a lambda that nothing else holds is collected **immediately**. A weak ref
  only works if someone else holds the object strongly.
- `finalize()` is **deprecated**. It delays collection by at least one GC cycle, runs on one
  finalizer thread (a slow finalizer blocks all others; there's a timeout crash on Android), and
  its order isn't defined. Use `Closeable` / `use { }` and `Cleaner` as a safety net.

---

## 6. Collections: choose for memory too

| Need | Memory-friendly choice |
|---|---|
| Many ints / longs / floats | `IntArray`, `MutableIntList`, `LongArray` |
| Int keys → objects | `IntObjectMap` / `SparseArray` |
| Small maps (< ~1000) | `ArrayMap` / `ScatterMap` |
| Read-only after build | `buildList { }`, `buildMap { }`, exact capacity (`ArrayList(n)`, `HashMap(n)`) |
| Large data that you only stream | `Sequence` / `Flow`, Paging 3 (don't load everything, Phase 5 file 05) |
| Huge lookup tables | a database (Room) or a memory-mapped file, not a giant `HashMap` |

- `HashMap` grows by doubling when 75% full. A map that grows to 1M entries temporarily needs the
  old and the new table at the same time.
- `ArrayList` keeps its capacity after removals. `trimToSize()` exists, but usually the answer is
  to not keep large lists alive.

---

## 7. Escape analysis and allocation elimination

- **HotSpot C2 / Graal** can prove that an object never escapes a method and **scalar-replace** it
  (no heap allocation at all). That's why small temporary objects are often free on servers.
- **ART's optimizing compiler** does some load/store elimination and can remove some
  allocations, but less aggressively. On Android, assume that allocations in hot loops are real.
- Don't depend on it: measure with an allocation profiler (file 09).

---

## 8. Old Android memory advice: what's still true

| Old advice | Today |
|---|---|
| "Never use enums, use `@IntDef`" | **Outdated.** R8 optimizes enums well (it can even unbox simple enums to ints). Use enums and sealed types for clarity |
| "Avoid getters/setters" | Outdated. ART and R8 inline them |
| "Use `SparseArray` instead of `HashMap<Int, …>`" | Still valid for memory, especially in hot or large structures. Today also consider `androidx.collection` maps |
| "Avoid `SoftReference` caches" | **Still true** on Android. Use `LruCache` |
| "Don't allocate in `onDraw`" | **Still true**, and the same applies to Compose draw and layout lambdas |
| "Avoid `Bitmap` leaks, call `recycle()`" | Since Android 8, bitmap pixels are freed by the GC (native allocation registry). `recycle()` is rarely needed (file 06) |

---

## Pitfalls

- `List<Int>` / `Map<Int, Long>` for large numeric data (boxing everywhere).
- `mutableStateOf<Int>` for frequently updated numbers (use `mutableIntStateOf`).
- Capturing lambdas created per item, per frame.
- Long `map/filter` chains on big lists in hot paths.
- Building a huge JSON or log `String` in memory.
- Relying on `SoftReference` for caches on Android.
- Using `finalize()` to free resources.
- Weak references to objects nobody else holds (collected immediately).
- Micro-optimizing cold code and making it unreadable.

---

## Interview questions

1. How big is a boxed `Integer` on ART, and why?
2. When does Kotlin box an `Int`?
3. Which lambdas allocate and which don't? What does `inline` change?
4. When is a `value class` boxed?
5. Strong vs soft vs weak vs phantom references: give one use for each.
6. Why is `SoftReference` a bad cache on Android?
7. Why is `finalize()` deprecated, and what replaces it?
8. `HashMap` vs `ArrayMap` vs `SparseArray`: when do you use each?
9. Is "avoid enums on Android" still good advice?

---

## Exercises

1. **Estimate, then measure.** Estimate the memory of 100,000 `Appointment` data class objects
   (id `String`, `Long` timestamp, `Int` status, 2 short strings). Create them in a test screen,
   take a heap dump, and compare the shallow and retained sizes.
2. **Boxing hunt.** Find 3 places in MedicaProf / Pro with `List<Int>`, `Map<Int, …>` or nullable
   primitives in hot paths. Replace them with primitive collections and measure the allocations.
3. **Lambda allocations.** In a microbenchmark, compare a capturing lambda in a loop vs an inline
   function vs a non-capturing lambda. Use `@Suppress`-free code, and look at the bytecode
   (Tools → Kotlin → Show Bytecode).
4. **Reference queue.** Write a small demo with `WeakReference` + `ReferenceQueue` that detects
   when an object is collected (the core of LeakCanary's `ObjectWatcher`).
5. **Streaming JSON.** Change one large API response parse in MedicaLab to streaming
   deserialization, and compare the peak memory.

---

## Resources (with what you'll learn there)

### Official documentation
- **Manage your app's memory**: https://developer.android.com/topic/performance/memory
  - Memory-efficient code: collections, avoiding allocation churn, `onTrimMemory`, and caches.
- **androidx.collection**: https://developer.android.com/jetpack/androidx/releases/collection
  - Primitive lists and maps (`IntList`, `IntIntMap`, `ScatterMap`), `ArrayMap`, `LruCache`, and the
    Kotlin Multiplatform versions.
- **Kotlin docs: Inline value classes** and **Inline functions**: https://kotlinlang.org/docs/inline-classes.html and https://kotlinlang.org/docs/inline-functions.html
  - When value classes are boxed, and how inlining removes lambda objects.
- **java.lang.ref package (Android API reference)**: https://developer.android.com/reference/java/lang/ref/package-summary
  - The exact semantics of soft, weak and phantom references, `ReferenceQueue` and `Cleaner`.
- **ART: Java heap and memory**: https://source.android.com/docs/core/runtime
  - ART's runtime design, heap spaces and memory features.

### Articles and tools (search by exact title)
- **"Java Object Layout (JOL)"**: https://github.com/openjdk/jol
  - Measure the real size and layout of objects on HotSpot. Great for building intuition.
- **"Java Objects Inside Out"** (Aleksey Shipilëv, shipilev.net)
  - The definitive article on object headers, field layout, alignment and compressed references.
- **"Kotlin's hidden costs"** (Christophe Beyls, Medium, 3-part series "Exploring Kotlin's hidden costs")
  - Bytecode-level look at lambdas, companion objects, delegated properties, ranges and varargs.
  (Some details changed in newer Kotlin versions, but the method is excellent.)
- **"Effective Java"** (Joshua Bloch), Item 6 "Avoid creating unnecessary objects", Item 8 "Avoid finalizers and cleaners", Item 61 "Prefer primitive types to boxed primitives"
  - Clear rules and the reasons behind them.
- **"Enums on Android: the new story"** / **"R8 optimizations: enum unboxing"** (Jake Wharton's blog "R8 Optimization" series, jakewharton.com)
  - How R8 removes the old cost of enums and other abstractions.
- **"Android performance patterns: The Magic of LRU Cache"** and **"Memory performance"** episodes (Colt McAnlis, Android Developers YouTube)
  - Short classic videos on allocation churn, caches, `ArrayMap` and `SparseArray`.

---

## Checklist

- [ ] I can estimate object sizes on ART and HotSpot
- [ ] I know when Kotlin boxes and when lambdas allocate
- [ ] I choose reference types and collections with memory in mind
- [ ] I stream large data instead of loading giant Strings or lists
- [ ] I know which old Android memory advice is outdated

## My notes

_Write your 5-line summary here after finishing the file._
