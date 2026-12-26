# Collections and Sequences

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** files 01–04

## Why it matters

You transform collections in almost every function: mapping DTOs, filtering lists, grouping
appointments by day. Choosing the wrong collection or chaining operations carelessly creates hidden
O(n²) loops and lots of garbage, especially in Compose, where code can run on every recomposition.

---

## 1. Read-only is not immutable

```kotlin
val list: List<Int> = mutableListOf(1, 2, 3)
(list as MutableList).add(4)          // works! `List` is just a read-only VIEW
```

- `List`, `Set`, `Map` are **read-only interfaces**. You can't modify *through them*, but someone
  else holding a `MutableList` reference can.
- `listOf()` returns a fixed-size list (`Arrays.asList`-like) or an immutable one, depending on
  size. Don't rely on that.
- For **real immutability** (and Compose stability), use `kotlinx.collections.immutable`:
  `persistentListOf()`, `toImmutableList()`, `ImmutableList<T>`.

### Defensive copies

If a class receives a `MutableList` and stores it, the caller can still change it later:

```kotlin
class Schedule(slots: List<Slot>) {
    val slots: List<Slot> = slots.toList()    // defensive copy
}
```

---

## 2. Choosing the right collection

| Need | Use | Lookup | Insert | Notes |
|---|---|---|---|---|
| Ordered, index access | `List` (`ArrayList`) | O(1) by index, O(n) by value | O(1) amortized at end | default choice |
| Uniqueness, fast "contains" | `Set` (`LinkedHashSet`) | O(1) | O(1) | `setOf()` keeps insertion order |
| Key → value | `Map` (`LinkedHashMap`) | O(1) | O(1) | `mapOf()` keeps insertion order |
| Sorted by key | `sortedMapOf()` / `TreeMap` | O(log n) | O(log n) | range queries (time slots!) |
| Queue / stack / both ends | `ArrayDeque` | O(1) at ends | O(1) at ends | prefer over `LinkedList` |
| Priority (smallest first) | `java.util.PriorityQueue` | O(1) peek | O(log n) | top-K, scheduling |
| Many ints / longs | `IntArray` / `LongArray` | O(1) | fixed size | no boxing |

**The classic bug:** `list.contains(x)` inside a loop over another list is O(n·m). Convert the
lookup list to a `Set` first:

```kotlin
// O(n·m)
val booked = allSlots.filter { slot -> bookedSlots.contains(slot) }

// O(n + m)
val bookedSet = bookedSlots.toHashSet()
val booked = allSlots.filter { it in bookedSet }
```

`hashSet`/`hashMap` need correct `equals`/`hashCode`, which data classes give you.

---

## 3. The operations you should know by heart

### Transform
`map`, `mapNotNull`, `mapIndexed`, `flatMap`, `flatten`, `zip`, `associate`, `associateBy`,
`associateWith`

```kotlin
val byId: Map<String, Doctor> = doctors.associateBy { it.id }               // id → doctor
val names: Map<Doctor, Int> = doctors.associateWith { it.name.length }     // doctor → value
val clinics: List<Clinic> = doctors.flatMap { it.clinics }
```

### Filter
`filter`, `filterNot`, `filterIsInstance<T>()`, `filterNotNull`, `partition`, `take`, `drop`,
`takeWhile`, `distinct`, `distinctBy`

```kotlin
val (active, inactive) = clinics.partition { it.isActive }   // one pass, two lists
```

### Group and aggregate
`groupBy`, `groupingBy { }.eachCount()`, `fold`, `reduce`, `sumOf`, `maxByOrNull`, `minOfOrNull`,
`count`, `chunked`, `windowed`

```kotlin
val byDay: Map<LocalDate, List<Appointment>> = appointments.groupBy { it.date }
val countPerSpecialty: Map<String, Int> = doctors.groupingBy { it.specialty }.eachCount()
val totalMinutes = appointments.sumOf { it.durationMinutes }
val rows = schedules.chunked(2)                   // what DoctorProfileScreen does for day cards
```

### Search
`first`/`firstOrNull`, `find`, `any`, `all`, `none`, `indexOfFirst`, `binarySearch` (sorted lists
only)

### Sort
`sorted`, `sortedBy`, `sortedByDescending`, `sortedWith(compareBy({ it.date }, { it.time }))`

All `sorted*` functions are **stable** (TimSort): equal elements keep their order. That's useful for
multi-key sorts done in two steps.

### Build
`buildList { }`, `buildMap { }`, `buildSet { }`: build with mutable operations, get a read-only
result:

```kotlin
val rows = buildList {
    add(Row.Header)
    if (showBanner) add(Row.Banner)
    addAll(items.map(Row::Item))
}
```

---

## 4. Eager collections vs lazy sequences

Collection operations are **eager**: every step creates a new intermediate list.

```kotlin
val result = (1..1_000_000)
    .map { it * 2 }          // creates a 1,000,000-element list
    .filter { it % 3 == 0 }  // creates another list
    .take(10)                // finally takes 10
```

**Sequences are lazy.** Each element goes through the whole chain one at a time, and nothing runs
until a terminal operation (`toList`, `first`, `sum`…):

```kotlin
val result = (1..1_000_000).asSequence()
    .map { it * 2 }
    .filter { it % 3 == 0 }
    .take(10)
    .toList()                // processes only ~15 elements, no intermediate lists
```

Order of evaluation:

```
Eager:    map(1), map(2), map(3) … then filter(2), filter(4) …
Lazy:     map(1)→filter(2)→✗, map(2)→filter(4)→✗, map(3)→filter(6)→✓ …
```

### When to use sequences

| Use a sequence | Stay with lists |
|---|---|
| Large collections (thousands+) with 2+ chained steps | small collections (most UI lists) |
| Short-circuiting (`first`, `take`, `any`) on big data | a single operation |
| Infinite or generated data (`generateSequence`, `sequence { yield() }`) | you need random/index access |
| Reading lines of a big file (`useLines`) | `sorted` and `groupBy` (they consume everything anyway) |

For small lists, sequences can be *slower* (iterator and lambda overhead). Measure before you
optimize.

### Generators

```kotlin
val fibonacci = sequence {
    var a = 0L; var b = 1L
    while (true) { yield(a); val t = a + b; a = b; b = t }
}
fibonacci.take(10).toList()

// Every 30-minute slot between 9:00 and 17:00
val slots = generateSequence(LocalTime.of(9, 0)) { it.plusMinutes(30) }
    .takeWhile { it < LocalTime.of(17, 0) }
    .toList()
```

`sequence { }` uses **coroutine machinery** (suspending `yield`) but runs synchronously. It's a
nice preview of file 07.

---

## 5. Performance details

- `list.size` and `list[i]` are O(1) for `ArrayList`. `LinkedList.get(i)` is O(n), so avoid
  `LinkedList`.
- `first { }` stops at the first match. `filter { }.first()` processes everything, so use the
  former.
- `count { }` instead of `filter { }.size`.
- `any { }` instead of `filter { }.isNotEmpty()`.
- `sumOf` instead of `map { }.sum()`.
- `maxByOrNull` instead of `sortedBy { }.last()` (O(n) instead of O(n log n)).
- `mapNotNull` instead of `map { }.filterNotNull()`.
- `asReversed()` gives a view without copying. `reversed()` copies.
- In **Compose**, don't do heavy collection work in the composable body. It reruns on recomposition.
  Do it in the ViewModel, or `remember(input) { input.groupBy { … } }`.

---

## 6. Maps: the API people misuse

```kotlin
val counts = mutableMapOf<String, Int>()
counts[key] = (counts[key] ?: 0) + 1           // verbose
counts.merge(key, 1, Int::plus)                // ✅ Java 8 merge
val list = map.getOrPut(key) { mutableListOf() }  // ✅ create if absent

map.getValue(key)          // throws NoSuchElementException with a clear message if missing
map[key]                   // returns null if missing
map.withDefault { 0 }      // only affects getValue(), NOT get() — surprising!
```

`map.entries`, `keys` and `values` are views, so modifying the map changes them.

---

## Pitfalls

1. Casting `List` to `MutableList`: read-only isn't immutable.
2. O(n²) `contains` inside loops. Use a `Set`.
3. Heavy collection processing inside composables without `remember`.
4. Using `LinkedList`. Use `ArrayDeque` or `ArrayList`.
5. Sequences on tiny lists "for performance": measure first.
6. Forgetting that a sequence is re-evaluated every time you iterate it. Call `toList()` once if
   you reuse it.
7. `withDefault` only applies to `getValue`.

---

## Interview questions

1. What's the difference between read-only and immutable collections in Kotlin?
2. When are sequences faster than lists? When slower? Explain the evaluation order.
3. How would you find free appointment slots given all slots and booked slots, efficiently?
4. `groupBy` vs `groupingBy`: when would you use each?
5. Why is `filter { }.first()` worse than `first { }`?
6. Which collection would you use for a priority-based task scheduler, and why?
7. Why might a `List<Doctor>` parameter make a composable unstable?

---

## Exercises

1. **Free slots.** Given `List<Slot>` for a doctor's day and `List<Slot>` booked, return free slots
   grouped by morning/afternoon in O(n + m). Write tests.
2. **Benchmark.** With a simple timer (or a JMH/kotlinx-benchmark setup), compare list vs sequence
   for 10, 1,000 and 1,000,000 elements on `map → filter → take(10)`. Record the numbers in your
   notes.
3. **Refactor.** Find 3 places in your apps that use `filter{}.size`, `map{}.sum()`,
   `sortedBy{}.first()` or `contains` in loops. Replace them.
4. **Immutable UI state.** In a scratch Compose project, add `kotlinx-collections-immutable`, change
   a state's `List<T>` to `ImmutableList<T>`, and check the Compose compiler report (Phase 3 shows
   how).
5. **Generator.** Write a `sequence { }` that yields appointment reminders (24 h, 1 h, 10 min
   before) for a list of appointments, sorted by time.

---

## Resources (with what you'll learn there)

### Official documentation
- **Collections overview**: https://kotlinlang.org/docs/collections-overview.html
  - Read-only vs mutable interfaces (`List` vs `MutableList`), the collection type hierarchy, and
    which default implementations are used (`ArrayList`, `LinkedHashMap`, `LinkedHashSet`).
- **Collection operations**: https://kotlinlang.org/docs/collection-operations.html (and the linked pages on transformations, filtering, grouping, ordering, aggregates)
  - `map`/`filter`/`flatMap`, `associateBy`/`groupBy`/`partition`, `fold`/`reduce`,
    `windowed`/`chunked`, `zip`, and `sortedWith(compareBy(...))`.
- **Sequences**: https://kotlinlang.org/docs/sequences.html
  - Lazy, element-by-element evaluation, when sequences beat collections (multi-step chains on
    big data, `first`/`take` short-circuiting), and when they're slower (small collections).
- **kotlinx.collections.immutable**: https://github.com/Kotlin/kotlinx.collections.immutable
  - Truly immutable and persistent collections (`persistentListOf`, `toImmutableList`). They
    matter for Compose stability (Phase 3, file 03).

### Books
- **Effective Kotlin, 2nd ed.** (Marcin Moskała)
  - Items "Prefer Sequence for big collections with more than one processing step", "Limit the
    number of operations", "Consider Arrays with primitives for performance-critical processing",
    and "Consider using mutable collections" (locally).
- **Functional Kotlin** (Marcin Moskała)
  - A full tour of collection processing functions with exercises.

### Articles (search by exact title)
- **"Kotlin Sequences: when to use them"** / **"Collections vs Sequences"**, kt.academy and Android Developers Medium
  - Benchmarks and mental models for eager vs lazy evaluation.
- **"Read-only is not immutable"**, Kotlin collections discussions (Roman Elizarov's posts on mutability)
  - Why a `List` you receive might still change underneath, and when that matters.
- **"Compose stability and immutable collections"**, Android Developers docs: https://developer.android.com/develop/ui/compose/performance/stability/fix
  - Why `List<T>` parameters make composables unstable, and fixes (immutable collections, the
    stability configuration file).

---

## Checklist

- [ ] I can pick the right collection type for a problem and justify the complexity
- [ ] I benchmarked lists vs sequences and wrote down the results
- [ ] I fixed at least 3 inefficient collection chains in real code
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
