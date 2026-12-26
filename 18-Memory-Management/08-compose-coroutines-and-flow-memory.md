# Memory in Compose, Coroutines and Flow

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** Phase 3 files 02 (state, side effects) and 03 (stability, performance), Phase 1 files 07–09 (coroutines, Flow), files 02 and 05

## Why it matters

Modern Android code is mostly Compose and coroutines, and both have their own memory behavior:
- Recomposition can **allocate on every frame**. Allocation churn during scroll and animation
  causes GC work and jank.
- `remember`, state holders and `rememberSaveable` decide **how long** objects live.
- Coroutines and Flow can keep objects alive (leaks, file 05), buffer unlimited data, or keep
  **upstream work and caches** running when nobody is watching.

This file shows where the memory goes and how to keep it small, with patterns you can apply in
MedicaProf / Pro today.

---

## 1. Allocation churn in Compose

**Where allocations happen during recomposition:**
- New objects created in the composable body: lists, `Modifier` chains, data class copies, lambdas
  (capturing), strings, formatted dates.
- Boxing of state values (`mutableStateOf<Int>`).
- Work in **layout and draw phases** that runs every frame during animations: `Modifier.drawBehind
  { }` blocks that create `Path`, `Paint` or `Brush` objects each time.

**Patterns:**

```kotlin
// ❌ allocates a new list and formatter on every recomposition
@Composable
fun AppointmentHeader(appointments: List<Appointment>) {
    val upcoming = appointments.filter { it.isUpcoming }.sortedBy { it.start }
    val formatter = DateTimeFormatter.ofPattern("HH:mm")
    Text("${upcoming.size} · ${formatter.format(upcoming.first().start)}")
}

// ✅ compute in the ViewModel (once per data change), or remember with keys
@Composable
fun AppointmentHeader(state: HeaderUiState) {           // precomputed, stable UI model
    Text(state.label)
}
// or:
val upcoming = remember(appointments) { appointments.filter { it.isUpcoming }.sortedBy { it.start } }
```

```kotlin
// ❌ new Path every frame while animating
Modifier.drawBehind {
    val path = Path().apply { /* … */ }
    drawPath(path, color)
}
// ✅ cache objects across frames
Modifier.drawWithCache {
    val path = Path().apply { /* depends on size only */ }
    onDrawBehind { drawPath(path, color) }
}
```

- **Primitive state:** `mutableIntStateOf`, `mutableFloatStateOf`, `mutableLongStateOf`,
  `mutableDoubleStateOf`, and `animateFloatAsState` instead of boxed generic state for values that
  change often.
- **Defer reads** to layout/draw with lambda modifiers (`Modifier.offset { }`,
  `graphicsLayer { }`). Fewer recompositions means fewer allocations (Phase 3 file 03).
- **Strong skipping** (default in recent Compose compilers) makes more composables skippable, and
  automatically remembers lambdas in composables. That reduces lambda allocations, but you still
  need stable, immutable UI models.
- **Formatting:** create `DateTimeFormatter` / `NumberFormat` once (static, or `remember(locale)`).

---

## 2. Lifetimes in Compose: what lives how long

| API | Lives as long as | Memory note |
|---|---|---|
| `remember { }` | the composable stays in the composition | freed when it leaves. In a `LazyColumn` item, that's when the item scrolls away (plus the reuse pool) |
| `remember(key) { }` | until the key changes | the old value becomes garbage |
| `rememberSaveable { }` | configuration changes and **process death** (saved in the `Bundle`) | **Bundle limit**: keep it tiny (ids, text input). Large data → `TransactionTooLargeException` (about a 1 MB transaction limit shared by the process) |
| `retain` / `rememberRetained`-style APIs | configuration changes, not process death | for non-serializable objects; newer Compose runtime APIs, check your version |
| `ViewModel` | the navigation destination / activity, across configuration changes | the right home for screen state and caches |
| Application-scoped singletons | the whole process | must be bounded caches only |

**`LazyColumn` memory:**
- Only visible items (plus a small prefetch window) are composed. Items that scroll away are
  disposed or **reused** (Compose keeps a small pool of reusable item compositions per
  `contentType`).
- Use `contentType` so reuse works between similar items.
- Use stable `key`s so state and images don't reload when the list changes.
- **Don't keep the whole list in memory** if it's huge: page it (Paging 3 `LazyPagingItems`,
  Phase 5 file 05). Paging also **drops pages** far from the viewport (`PagingConfig.maxSize`).

**Saved state size:** `SavedStateHandle` and `rememberSaveable` end up in the saved instance state.
Large lists or bitmaps there crash with `TransactionTooLargeException` when the app goes to the
background. Save **ids and queries**, and reload the data.

---

## 3. Coroutines: memory costs and retention

- A coroutine is **cheap**: a few hundred bytes for its object and the continuation state for each
  suspension. 100,000 coroutines are fine. 100,000 threads are not.
- **But a coroutine keeps everything it references alive** until it completes or is cancelled: the
  captured `this`, local variables across suspension points, and the results it holds.
- **Cancellation is how memory is released.** Use scopes tied to lifecycles: `viewModelScope`
  (cleared in `onCleared`), `lifecycleScope`, composition scopes (`rememberCoroutineScope`,
  `LaunchedEffect`), and WorkManager for work that must outlive the UI.
- **`GlobalScope`** never cancels. Anything it references can live forever (file 05).
- **Long-lived application scopes** (an injected `@ApplicationScope CoroutineScope` for sync)
  are fine, but code launched there must **not capture UI objects**.
- **Exceptions and retained results:** a `Deferred` from `async` keeps its result until it's
  garbage. Don't store `Deferred`s in long-lived maps.

---

## 4. Flow: buffers, sharing and upstream work

### Buffers
| Construct | Memory behavior |
|---|---|
| `Channel(UNLIMITED)` / `buffer(UNLIMITED)` | **unbounded**: a fast producer and a slow consumer = growing memory until OOM |
| `Channel(BUFFERED)` (64 by default) / `buffer(n)` | bounded: the producer suspends when full (backpressure) |
| `conflate()` / `StateFlow` | keeps only the **latest** value: constant memory |
| `MutableSharedFlow(replay = n, extraBufferCapacity = m)` | keeps `n` replayed values for new subscribers, plus `m` buffer slots |
| `callbackFlow` | default buffer 64. Choose a policy (`buffer(…, onBufferOverflow = DROP_OLDEST)`) for high-rate callbacks (sensors, BLE, location) |

**Rule:** every buffer must be bounded or conflated, unless you can prove the volume is small.

### Sharing and `WhileSubscribed`

```kotlin
class CalendarViewModel(repo: AppointmentRepository) : ViewModel() {
    val uiState: StateFlow<CalendarUiState> = repo.observeToday()
        .map { it.toUiState() }
        .stateIn(
            scope = viewModelScope,
            started = SharingStarted.WhileSubscribed(5_000),  // stop upstream 5 s after the UI stops collecting
            initialValue = CalendarUiState.Loading,
        )
}
```

- **`WhileSubscribed(5_000)`** stops the upstream (Room queries, network polling, sockets) when the
  UI is in the background. The 5 seconds survive a configuration change without a restart.
  The ViewModel still keeps the **last value**, which is fine for a screen-sized state.
- **`SharingStarted.Eagerly` / `Lazily`** keep the upstream running for the whole scope. In an
  application scope, that means **forever**. Use it only for small, truly global state.
- Collect with **`collectAsStateWithLifecycle()`** in Compose (Phase 3), so collection stops when
  the lifecycle drops below `STARTED`.

### Big data in flows
- Don't emit **huge lists** often. Every emission is a new list. With `distinctUntilChanged`,
  equality checks on big lists also cost CPU.
- **Room flows re-query the whole result** when a table changes. Use `LIMIT`, paging, and narrow
  queries (only the needed columns, through a projection data class).
- For large streams (logs, sync batches), process in **chunks** (`chunked`, paging through the API)
  instead of collecting everything into a list.

---

## 5. ViewModel and state holder memory

- Screen ViewModels live while their navigation **back stack entry** exists. A deep back stack
  (patients → patient → appointment → patient → …) keeps **every** ViewModel and its data in
  memory.
  - Use `launchSingleTop`, `popUpTo`, or a sensible navigation design.
  - Don't put big caches in screen ViewModels: put them in a repository with a bounded,
    process-wide cache.
- **Shared ViewModels** (activity-scoped or nav-graph-scoped) live longer. Keep their state small.
- **In-memory caches in repositories:** use an LRU or a time-based cache, and listen to
  `onTrimMemory` (file 04). The database is the large cache.

---

## 6. Measuring Compose and coroutine memory

- **Allocation tracking** in the Memory Profiler (or a Perfetto Java heap profile, file 09) while
  scrolling: sort by allocation count and look for your composables, formatters, `Path`s and boxed
  numbers.
- **Macrobenchmark** with `FrameTimingMetric` + `MemoryUsageMetric` for scroll tests (file 09).
- **Compose compiler reports / stability reports** (Phase 3 file 03): unstable parameters → more
  recomposition → more allocation.
- **Layout Inspector recomposition counts:** find composables that recompose too often.
- **Coroutine debug:** `kotlinx-coroutines-debug` (`DebugProbes.dumpCoroutines()`) in debug builds
  lists live coroutines. It's useful to find coroutines that never finish.

---

## Pitfalls

- Filtering, sorting and formatting inside composables on every recomposition.
- Creating `Path`/`Paint`/`Brush` objects in draw lambdas instead of `drawWithCache`.
- Boxed `mutableStateOf<Int/Float>` for animated or frequently changing values.
- Big data in `rememberSaveable` / `SavedStateHandle` (`TransactionTooLargeException`).
- Lazy lists without `key` / `contentType`, or with all data loaded instead of paging.
- `GlobalScope`, or application scopes capturing UI objects.
- Unbounded channels and buffers.
- `SharingStarted.Eagerly` in long-lived scopes for screen data.
- Deep back stacks full of heavy ViewModels.

---

## Interview questions

1. Where does Compose allocate during recomposition, and how do you reduce it?
2. Why use `drawWithCache`?
3. What's the difference between `remember`, `rememberSaveable` and a ViewModel, in terms of lifetime and memory?
4. What causes `TransactionTooLargeException`, and how do you avoid it?
5. How do `LazyColumn` reuse, `key` and `contentType` affect memory?
6. Why is `WhileSubscribed(5000)` a common choice for `stateIn`?
7. Which Flow buffers can grow without limit?
8. How can a coroutine keep an object alive?

---

## Exercises

1. **Allocation hunt.** Record allocations while scrolling the appointment list in Pro. Fix the
   top 5 allocation sources (formatters, filtering in composables, draw objects, boxed state).
   Measure again.
2. **Saved state check.** Log the size of the saved instance state per screen (a debug helper that
   parcels the `Bundle` and measures its size). Fix any screen over 50 KB.
3. **Sharing policy review.** List every `stateIn` / `shareIn` in the codebase with its scope and
   `SharingStarted` policy. Change screen-level ones to `WhileSubscribed(5_000)`.
4. **Backpressure lab.** Create a fast `callbackFlow` (simulated sensor at 1 kHz) with a slow
   collector. Compare `UNLIMITED`, a bounded buffer with `DROP_OLDEST`, and `conflate()` in memory
   and behavior.
5. **Back stack test.** Navigate patient → appointment → patient 20 times, take a heap dump, and
   count the ViewModels. Fix the navigation so the count stays small.

---

## Resources (with what you'll learn there)

### Official documentation
- **Compose performance best practices**: https://developer.android.com/develop/ui/compose/performance/bestpractices
  - `remember` for expensive work, lazy list keys, deferring reads, and avoiding backwards writes.
- **Compose phases and deferring reads**: https://developer.android.com/develop/ui/compose/phases
  - Why lambda modifiers reduce recomposition and allocation.
- **Graphics modifiers: drawWithCache**: https://developer.android.com/develop/ui/compose/graphics/draw/modifiers#drawwithcache
  - Caching drawing objects across frames.
- **Save UI state in Compose**: https://developer.android.com/develop/ui/compose/state-saving
  - `rememberSaveable`, `SavedStateHandle`, and what to save (small data only).
- **TransactionTooLargeException**: https://developer.android.com/reference/android/os/TransactionTooLargeException
  - The Binder transaction limit, and what triggers it.
- **StateFlow and SharedFlow**: https://developer.android.com/kotlin/flow/stateflow-and-sharedflow
  - `stateIn`, `shareIn`, `WhileSubscribed`, and replay buffers.
- **Kotlin Flow buffering (kotlinlang docs)**: https://kotlinlang.org/docs/flow.html#buffering
  - `buffer`, `conflate`, `collectLatest`, and backpressure.
- **Paging 3 overview**: https://developer.android.com/topic/libraries/architecture/paging/v3-overview
  - Loading pages on demand and limiting memory with `maxSize`.
- **kotlinx-coroutines-debug**: https://github.com/Kotlin/kotlinx.coroutines/tree/master/kotlinx-coroutines-debug
  - Dumping live coroutines to find ones that never finish.

### Articles and talks (search by exact title)
- **"Things to know about Flow's shareIn and stateIn operators"** (Manuel Vivo, Android Developers Medium)
  - Sharing policies, the 5-second timeout reason, and common mistakes.
- **"Jetpack Compose: Debugging recomposition"** (Ben Trengrove, Android Developers Medium)
  - Finding and fixing unnecessary recompositions with the Layout Inspector and compiler reports.
- **"Strong skipping mode"** (Android Developers docs and blog)
  - What strong skipping changes about lambda memoization and skippability.
- **"Optimizing Compose performance" talks** (Google I/O / Android Dev Summit, e.g. "Performance best practices for Jetpack Compose")
  - Practical demos of allocation and recomposition fixes.
- **"Kotlin Coroutines: Deep Dive"** (Marcin Moskała, book), chapters on Flow buffering and sharing
  - Clear explanations of channels, buffers and sharing with memory implications.

---

## Checklist

- [ ] My composables don't allocate unnecessarily during recomposition and drawing
- [ ] I use primitive state and `drawWithCache` where it matters
- [ ] I keep saved state tiny, and page large lists
- [ ] My coroutines are lifecycle-scoped and my buffers are bounded
- [ ] Screen flows use `WhileSubscribed`, collected with lifecycle awareness

## My notes

_Write your 5-line summary here after finishing the file._
