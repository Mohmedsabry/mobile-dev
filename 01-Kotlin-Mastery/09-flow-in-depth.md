# Flow in Depth: Cold, Hot, Operators, StateFlow and SharedFlow

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 07–08

## Why it matters

Your apps expose state with `StateFlow`, read settings from DataStore as `Flow`, and Room queries
return `Flow`. Misusing Flow causes:
- duplicate network calls (a cold flow collected twice),
- lost events,
- work that keeps running in the background,
- UI showing stale data,
- the classic `stateIn` misconfiguration.

---

## 1. Cold flows: a suspend function that returns many values

```kotlin
fun appointmentsTicker(): Flow<List<Appointment>> = flow {
    while (true) {
        emit(api.getAppointments())   // suspend + emit values over time
        delay(30_000)
    }
}
```

A `flow { }` is **cold**:
- **Nothing runs until someone calls a terminal operator** (`collect`, `first`, `toList`,
  `launchIn`…).
- **Each collector runs the block again**, independently. Two collectors make two loops and twice
  the network calls.
- It runs **in the collector's coroutine**. When the collector is cancelled, the flow stops.

Under the hood a `Flow` is just an interface with one function:

```kotlin
interface Flow<out T> { suspend fun collect(collector: FlowCollector<T>) }
fun interface FlowCollector<in T> { suspend fun emit(value: T) }
```

`emit` calls the collector's lambda **directly**. Building a flow and collecting it is just nested
suspend function calls, with no queue in between (unless you add `buffer`). So the producer and
consumer run **sequentially**: the producer suspends inside `emit` until the collector finishes
processing that value.

### Builders

```kotlin
flowOf(1, 2, 3)
listOf(1, 2, 3).asFlow()
flow { emit(…) }
callbackFlow { /* callback-based APIs: location, sockets, Firebase listeners */ }
channelFlow { /* emit from multiple coroutines concurrently */ }
```

### `callbackFlow`: the right way to wrap listeners

```kotlin
fun ConnectivityManager.observeOnline(): Flow<Boolean> = callbackFlow {
    val callback = object : ConnectivityManager.NetworkCallback() {
        override fun onAvailable(network: Network) { trySend(true) }
        override fun onLost(network: Network) { trySend(false) }
    }
    registerDefaultNetworkCallback(callback)
    awaitClose { unregisterNetworkCallback(callback) }   // REQUIRED: cleanup on cancellation
}.distinctUntilChanged()
```

Without `awaitClose`, the flow completes immediately (or throws), and the listener leaks.

---

## 2. Flow's two invariants

1. **Context preservation:** a flow emits in the context of its collector. You **can't** use
   `withContext` around `emit` inside `flow { }`; you get `IllegalStateException: Flow invariant is
   violated`. Use **`flowOn`** to change the upstream context:

```kotlin
fun parsedDoctors(): Flow<List<Doctor>> = flow {
    emit(file.readText())                 // runs on IO because of flowOn below
}
    .map { Json.decodeFromString<List<Doctor>>(it) }   // also upstream of flowOn → IO
    .flowOn(Dispatchers.IO)               // affects everything ABOVE this line
    // collector's code (below) runs in its own context (e.g. Main)
```

2. **Exception transparency:** a flow must not catch exceptions from *downstream* and keep
   emitting. Use the `catch` operator, which only catches **upstream** exceptions:

```kotlin
repository.observeDoctors()
    .map { it.toUi() }
    .catch { e -> emit(emptyList()); log(e) }   // catches errors from observeDoctors() and map
    .collect { render(it) }                     // an exception HERE is NOT caught by catch above
```

---

## 3. Operators you must know

### Transform and filter
`map`, `filter`, `mapNotNull`, `transform { emit(…) }`, `take`, `drop`, `distinctUntilChanged`,
`distinctUntilChangedBy`, `onEach`, `scan` (running accumulation), `runningFold`

### Combine flows

| Operator | Emits when | Use |
|---|---|---|
| `combine(a, b) { x, y -> }` | **any** source emits (after each has emitted at least once) | UI state from several sources: settings + data + query |
| `zip(a, b)` | both have a new value, paired 1:1 | pairing request/response sequences (rare in UI) |
| `merge(a, b)` | either emits, values interleaved | several event sources of the same type |

```kotlin
val uiState: StateFlow<AccessibilityState> =
    combine(repository.settings, showAlert) { settings, alert ->
        AccessibilityState(settings = settings, showColorFiltersAlert = alert)
    }.stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), AccessibilityState())
```

That's the pattern from your Accessibility ViewModel.

### Flattening: `flatMapLatest`, `flatMapConcat`, `flatMapMerge`

When each value triggers another flow (or a request):

| Operator | Behaviour | Use case |
|---|---|---|
| `flatMapLatest` | **cancels** the previous inner flow when a new value arrives | search-as-you-type, "observe selected doctor" |
| `flatMapConcat` | waits for each inner flow to finish, in order | ordered uploads |
| `flatMapMerge(concurrency)` | runs inner flows concurrently | parallel downloads, limited |

```kotlin
val results: StateFlow<SearchState> = query
    .debounce(300)                                   // wait for typing to pause
    .map { it.trim() }
    .distinctUntilChanged()
    .flatMapLatest { q ->
        if (q.length < 2) flowOf(SearchState.Idle)
        else flow {
            emit(SearchState.Loading)
            emit(SearchState.Results(repository.search(q)))
        }.catch { emit(SearchState.Error) }
    }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), SearchState.Idle)
```

This replaces the manual `Job?.cancel()` pattern from file 08 with a declarative pipeline.

### Time
`debounce`, `sample`, `timeout` (still experimental, check your version)

### Backpressure / speed mismatch
- `buffer(capacity)` runs the producer and collector concurrently, with a queue between them.
- `conflate()` keeps only the latest value if the collector is slow (good for UI state).
- `collectLatest { }` cancels processing of the old value when a new one arrives.

### Errors and completion
`catch`, `retry(n) { cause -> … }`, `retryWhen`, `onCompletion { cause -> }`, `onStart { emit(…) }`,
`onEmpty`

```kotlin
api.pollStatus()
    .retryWhen { cause, attempt ->
        if (cause is IOException && attempt < 3) { delay(1_000L * (attempt + 1)); true } else false
    }
```

---

## 4. Hot flows: `StateFlow` and `SharedFlow`

Hot flows exist **independently of collectors**. They're shared, and values are emitted whether or
not anyone listens.

### `StateFlow`: state holder

```kotlin
private val _state = MutableStateFlow(UiState())
val state: StateFlow<UiState> = _state.asStateFlow()

_state.update { it.copy(isLoading = true) }     // atomic read-modify-write (CAS loop)
```

Properties:
- **Always has a value** (`.value`); new collectors immediately get the current value.
- **Conflated:** fast updates may skip intermediate values. Collectors see the latest.
- **Equality-based:** setting a value equal to the current one (`==`) **doesn't emit**. That's why
  immutable data classes matter, and why mutating a list in place and re-setting it emits nothing.
- **Never completes.**

**Use `update { }`, not `_state.value = _state.value.copy(…)`.** The second is a read-then-write
race when two coroutines update concurrently. `update` retries with compare-and-set.

### `SharedFlow`: configurable broadcast

```kotlin
private val _events = MutableSharedFlow<UiEvent>(
    replay = 0,                      // how many old values new collectors get
    extraBufferCapacity = 1,         // buffer for tryEmit / slow collectors
    onBufferOverflow = BufferOverflow.DROP_OLDEST,
)
```

- `StateFlow` ≈ `SharedFlow(replay = 1, onBufferOverflow = DROP_OLDEST)` + `distinctUntilChanged`
  + an initial value.
- With `replay = 0`, **events emitted while nobody collects are lost.** That's the core problem of
  "one-time events" (navigation, snackbars): during a config change there's a moment with no
  collector.

### One-time events: options

| Approach | Pros | Cons |
|---|---|---|
| `Channel<Event>(Channel.BUFFERED)` + `receiveAsFlow()` | events are queued until collected; one consumer | only one collector; can still lose events in rare lifecycle windows unless collected on `Main.immediate` |
| `SharedFlow(replay = 0)` | multiple collectors | events lost with no collector |
| **Event as state** (`state.navigateTo = X`, then the UI calls `onNavigated()`) | survives config changes; testable; Google's recommendation | more boilerplate; must remember to consume |

Your patient app uses the "state + consume" pattern (`navigationEvent` +
`onNavigationHandled()`). That's Google's recommended approach, done right.

---

## 5. Converting cold to hot: `stateIn` and `shareIn`

```kotlin
val doctors: StateFlow<List<Doctor>> = repository.observeDoctors()   // cold Room flow
    .stateIn(
        scope = viewModelScope,
        started = SharingStarted.WhileSubscribed(5_000),
        initialValue = emptyList(),
    )
```

`SharingStarted` strategies:

| Strategy | Upstream starts | Upstream stops |
|---|---|---|
| `Eagerly` | immediately | never (until the scope dies) |
| `Lazily` | on the first subscriber | never |
| `WhileSubscribed(stopTimeoutMillis)` | on the first subscriber | `stopTimeout` ms after the last subscriber leaves |

**Why `WhileSubscribed(5_000)`?** When the app goes to the background, the UI stops collecting
(`collectAsStateWithLifecycle`), and after 5 s the upstream (DB listener, polling, location) stops,
which saves battery. A **rotation** takes less than 5 s, so the upstream isn't restarted, and there's
no reload on rotation.

**Anti-pattern:** calling `stateIn` inside a function, which creates a new StateFlow (and upstream)
on every call:

```kotlin
fun doctors() = repo.observe().stateIn(viewModelScope, …)   // ❌ new one per call
val doctors = repo.observe().stateIn(viewModelScope, …)     // ✅ one property
```

---

## 6. Collecting safely on Android

```kotlin
// Compose (preferred)
val state by viewModel.state.collectAsStateWithLifecycle()

// Views / Activities
lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.state.collect { render(it) }
    }
}
```

- `collectAsState()` (without "WithLifecycle") keeps collecting in the background, which wastes
  resources and keeps `WhileSubscribed` upstreams alive.
- `lifecycleScope.launch { flow.collect { } }` without `repeatOnLifecycle` collects even when the
  app is in the background.
- `launchWhenStarted` is deprecated: it *suspends* the collector but keeps the upstream running.

---

## 7. Channels (briefly)

A `Channel` is a coroutine-safe **queue**: `send` suspends when full and `receive` suspends when
empty. Each value goes to **one** receiver (unlike SharedFlow, which broadcasts).

| Capacity | Behaviour |
|---|---|
| `RENDEZVOUS` (0) | `send` waits for a receiver |
| `BUFFERED` (64 by default) | queue |
| `CONFLATED` | keeps only the latest |
| `UNLIMITED` | never suspends (memory risk) |

Use channels for producer–consumer pipelines between coroutines and for one-time events with a
single consumer. For state, use StateFlow.

---

## 8. Testing flows (preview of Phase 6)

```kotlin
@Test fun `search emits loading then results`() = runTest {
    val vm = SearchViewModel(FakeRepository(results = listOf(doctor)))
    vm.results.test {                          // Turbine
        assertEquals(SearchState.Idle, awaitItem())
        vm.onQueryChange("car")
        advanceTimeBy(301)                     // virtual time: debounce passes instantly
        assertEquals(SearchState.Loading, awaitItem())
        assertEquals(SearchState.Results(listOf(doctor)), awaitItem())
    }
}
```

This needs `Dispatchers.setMain(StandardTestDispatcher())` before the test, because `viewModelScope`
uses Main. With `UnconfinedTestDispatcher` the test fails: `StateFlow` is conflated and the fake
repository never suspends, so `Loading` is replaced by `Results` before the test sees it.

---

## Pitfalls

1. Collecting a cold flow twice and doing the work (network calls) twice. Share it with
   `stateIn`/`shareIn`.
2. `withContext` inside `flow { }`. Use `flowOn`.
3. Expecting `catch` to handle exceptions thrown in `collect { }`.
4. Mutating a list inside StateFlow's value: no emission. Always emit new immutable objects.
5. `_state.value = _state.value.copy()` races. Use `update`.
6. `callbackFlow` without `awaitClose`.
7. `stateIn` inside a function instead of a property.
8. `collectAsState()` instead of `collectAsStateWithLifecycle()`.
9. Using `SharedFlow(replay = 0)` for events and losing them during rotation.
10. `flatMapMerge` without a concurrency limit on large inputs.

---

## Interview questions

1. Cold vs hot flows: examples of each, and what happens with two collectors?
2. How does `flowOn` work? Why can't you `withContext` around `emit`?
3. `combine` vs `zip` vs `merge`?
4. `flatMapLatest` vs `flatMapConcat` vs `flatMapMerge`: give a use case for each.
5. StateFlow vs SharedFlow: differences, and how StateFlow is a special SharedFlow.
6. Why `SharingStarted.WhileSubscribed(5000)`? What happens on rotation vs going to the
   background?
7. How do you handle one-time events like navigation? Compare three approaches.
8. Why is `_state.update { }` better than assigning `.value`?
9. Why does `collectAsStateWithLifecycle` matter?
10. What does `conflate` do? When would you use `buffer`?

---

## Exercises

1. **Two collectors.** Create a cold flow that prints "fetching" and emits 3 values. Collect it twice
   and count the prints. Then `shareIn` it and collect twice again.
2. **Search pipeline.** Build the `debounce → distinctUntilChanged → flatMapLatest` search for doctors
   in a scratch app. Log cancelled requests to prove that old searches are cancelled.
3. **Connectivity.** Implement `observeOnline()` with `callbackFlow` and show an offline banner in a
   Compose screen. Verify that the callback is unregistered when leaving the screen.
4. **Audit `stateIn`.** In both apps, find every `stateIn`, `collectAsState` and public
   `MutableStateFlow`. Check them against the pitfalls and fix the issues.
5. **Events.** Implement navigation events in three ways (Channel, SharedFlow, state + consume).
   Rotate the device during emission and record which loses events.
6. **Turbine tests.** Write tests for the search pipeline with virtual time.

---

## Resources (with what you'll learn there)

### Official documentation
- **Asynchronous Flow**: https://kotlinlang.org/docs/flow.html
  - Cold flows, builders, intermediate and terminal operators, context preservation and
    `flowOn`, buffering/conflation, composing (`zip`, `combine`), flattening (`flatMapConcat`,
    `flatMapMerge`, `flatMapLatest`), exceptions (`catch`), completion, and cancellation.
- **Kotlin flows on Android**: https://developer.android.com/kotlin/flow
  - Flows in repositories, modifying streams, `catch`, `flowOn`, and collecting in the UI.
- **StateFlow and SharedFlow**: https://developer.android.com/kotlin/flow/stateflow-and-sharedflow
  - Hot flows, converting cold to hot with `stateIn`/`shareIn`, replay, and StateFlow vs
    LiveData.
- **Turbine**: https://github.com/cashapp/turbine
  - Testing flows with `test { awaitItem() … }`: emissions, completion, errors, and
    `turbineScope` for multiple flows.

### Books
- **Kotlin Coroutines: Deep Dive** (Marcin Moskała), part "Flow"
  - How Flow is built (it's just a suspending `collect` with a lambda), every operator, hot vs
    cold, `SharedFlow`/`StateFlow` internals, and testing.

### Articles (search by exact title)
- **"Things to know about Flow's shareIn and stateIn operators"**, Manuel Vivo (Android Developers Medium, 2021)
  - `SharingStarted` strategies, why `WhileSubscribed(5000)` survives configuration changes, and
    common mistakes (creating new flows per call).
- **"A safer way to collect flows from Android UIs"**, Manuel Vivo (Android Developers Medium, 2021)
  - `repeatOnLifecycle`, `flowWithLifecycle`, and why `launchWhenStarted` was wasteful. Now
    `collectAsStateWithLifecycle` in Compose.
- **"Cold flows, hot channels"** and **"Reactive Streams and Kotlin Flows"**, Roman Elizarov (Medium, 2019)
  - Flow's design rationale: why flows are cold, simple, and suspend-based instead of
    callback-based like RxJava.
- **"Shared flows, broadcast channels"**, Roman Elizarov (Medium, 2020)
  - Why `SharedFlow`/`StateFlow` replaced `BroadcastChannel`/`ConflatedBroadcastChannel`.
- **"ViewModel: One-off event antipatterns"**, Manuel Vivo (Android Developers Medium, 2022)
  - Why events via `Channel`/`SharedFlow` can be lost, and modeling events as state instead.

---

## Checklist

- [ ] I can explain cold vs hot and context preservation without notes
- [ ] I built a cancel-previous search pipeline with flatMapLatest
- [ ] I wrapped a callback API with callbackFlow + awaitClose
- [ ] I audited stateIn/collectAsState usage in my apps
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
