# Testing Coroutines and Flow

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01–02, Phase 1 coroutines and Flow

## Why it matters

Almost all your logic is asynchronous: ViewModels launch coroutines, repositories return Flows,
search uses `debounce`, and retries use `delay`. Without the right tools, async tests are:
- **slow** (real delays),
- **flaky** (races with real threads),
- **wrong** (passing before the coroutine even ran).

`kotlinx-coroutines-test` gives you **virtual time** and **deterministic scheduling**. Mastering
it is essential.

---

## 1. `runTest` and virtual time

```kotlin
@Test fun `delay is skipped instantly`() = runTest {
    val start = currentTime              // virtual clock (ms), starts at 0
    delay(10.minutes)                    // returns immediately in real time
    assertEquals(600_000, currentTime - start)
}
```

- `runTest` creates a **`TestScope`** with a **`StandardTestDispatcher`** and a
  **`TestCoroutineScheduler`** (the virtual clock).
- `delay` inside test dispatchers **doesn't wait**. It advances virtual time.
- `runTest` waits for all child coroutines to finish at the end, and **fails if coroutines leak**.
  It has a default **real-time** timeout (60s in recent versions) to catch hangs.
- Uncaught exceptions in child coroutines fail the test.

### Controlling the scheduler

| Function | Effect |
|---|---|
| `advanceUntilIdle()` | run all pending tasks, advancing virtual time as needed until nothing is left |
| `advanceTimeBy(ms)` | advance virtual time by `ms`, running tasks scheduled **strictly before** that point |
| `runCurrent()` | run tasks scheduled at the current virtual time, without advancing |
| `currentTime` | the current virtual time |
| `testScheduler` | the shared scheduler (pass it to other test dispatchers) |

```kotlin
@Test fun `task scheduled at 1000ms`() = runTest {
    var done = false
    launch { delay(1_000); done = true }

    advanceTimeBy(999); runCurrent(); assertFalse(done)
    advanceTimeBy(1);   runCurrent(); assertTrue(done)       // exactly at 1000 → needs runCurrent()
}
```

---

## 2. Test dispatchers

| | `StandardTestDispatcher` | `UnconfinedTestDispatcher` |
|---|---|---|
| New coroutines | **queued**: run only when the scheduler advances (or the test body suspends) | **start eagerly** on the current thread until the first suspension |
| Ordering | deterministic, explicit | intuitive for simple cases, but hides ordering issues |
| Best for | most tests, precise control | collecting flows in the background, simple "just run it" cases |

```kotlin
@Test fun standard() = runTest {
    var x = 0
    launch { x = 1 }
    assertEquals(0, x)         // not run yet!
    runCurrent()
    assertEquals(1, x)
}

@Test fun unconfined() = runTest(UnconfinedTestDispatcher()) {
    var x = 0
    launch { x = 1 }
    assertEquals(1, x)         // ran eagerly
}
```

**All test dispatchers in one test must share the same scheduler**, or virtual time diverges:
`StandardTestDispatcher(testScheduler)`.

---

## 3. `Dispatchers.Main` and the MainDispatcherRule

`viewModelScope` uses `Dispatchers.Main.immediate`, which doesn't exist on the JVM
(`IllegalStateException: Module with the Main dispatcher is missing`). Replace it:

```kotlin
class MainDispatcherRule(
    val testDispatcher: TestDispatcher = UnconfinedTestDispatcher(),   // or StandardTestDispatcher()
) : TestWatcher() {
    override fun starting(description: Description) = Dispatchers.setMain(testDispatcher)
    override fun finished(description: Description) = Dispatchers.resetMain()
}

class SearchViewModelTest {
    @get:Rule val mainRule = MainDispatcherRule()
    @Test fun test() = runTest { … }      // runTest automatically uses Main's scheduler if Main is a TestDispatcher
}
```

Since coroutines 1.7, when `Dispatchers.Main` is set to a `TestDispatcher`, `runTest` **reuses
its scheduler**, so `viewModelScope` work and the test body share virtual time.

### Injecting dispatchers

```kotlin
class SyncRepository(private val api: Api, private val dao: Dao, private val io: CoroutineDispatcher = Dispatchers.IO) {
    suspend fun sync() = withContext(io) { dao.upsertAll(api.fetch()) }
}

@Test fun sync() = runTest {
    val repo = SyncRepository(fakeApi, fakeDao, io = StandardTestDispatcher(testScheduler))  // same scheduler
    repo.sync()
    assertEquals(3, fakeDao.count())
}
```

Hard-coded `Dispatchers.IO` in code under test runs on **real threads**, so virtual time doesn't
control it. That's a top cause of flaky coroutine tests. Inject dispatchers (Phase 4, file 05,
qualifiers).

---

## 4. Testing StateFlow from `stateIn(WhileSubscribed)`

A `stateIn(viewModelScope, WhileSubscribed(5_000), initial)` flow **does nothing until someone
collects it**. Reading `.value` without a collector returns the initial value forever.

```kotlin
@Test fun `state loads doctors`() = runTest {
    val vm = DoctorsViewModel(FakeDoctorRepository(listOf(aDoctor())))

    // Start a collector in the background so WhileSubscribed starts upstream
    backgroundScope.launch(UnconfinedTestDispatcher(testScheduler)) { vm.state.collect() }

    advanceUntilIdle()
    assertThat(vm.state.value.content).isInstanceOf(ContentState.Loaded::class.java)
}

// Or with Turbine (collects for you):
@Test fun `state loads doctors (turbine)`() = runTest {
    val vm = DoctorsViewModel(FakeDoctorRepository(listOf(aDoctor())))
    vm.state.test {
        assertThat(awaitItem().content).isEqualTo(ContentState.Loading)
        assertThat(awaitItem().content).isInstanceOf(ContentState.Loaded::class.java)
    }
}
```

**`backgroundScope`** (in `TestScope`) is for coroutines that run for the whole test and must be
**cancelled automatically** at the end, without making `runTest` wait forever for an infinite
collector.

### StateFlow conflation
StateFlow **conflates**: if values change faster than the collector runs, intermediate values are
skipped, and equal consecutive values aren't emitted. With `StandardTestDispatcher`, you might
never observe `Loading` if it's immediately replaced. Either:
- assert only the **final** state,
- or use `UnconfinedTestDispatcher` for the collector to see each emission,
- don't write tests that depend on observing every intermediate StateFlow value unless you control
  scheduling precisely.

---

## 5. Turbine for Flow assertions

```kotlin
@Test fun `repository emits cached then fresh`() = runTest {
    repo.observeDoctors().test {
        assertThat(awaitItem()).isEqualTo(cached)          // first emission
        fakeApi.respondWith(fresh)
        repo.refresh()
        assertThat(awaitItem()).isEqualTo(fresh)           // DB updated → new emission
        expectNoEvents()                                    // nothing else pending
        cancelAndIgnoreRemainingEvents()
    }
}

@Test fun `error is propagated`() = runTest {
    flow<Int> { throw IOException("boom") }.test {
        assertThat(awaitError()).isInstanceOf(IOException::class.java)
    }
}

@Test fun `completes after three`() = runTest {
    flowOf(1, 2, 3).test {
        assertEquals(1, awaitItem()); assertEquals(2, awaitItem()); assertEquals(3, awaitItem())
        awaitComplete()
    }
}
```

- Turbine fails the test if there are **unconsumed events** at the end of `test {}`. That's a good
  thing, because it catches unexpected emissions.
- Its timeout (default 3s, **in wall-clock time**) catches flows that never emit.
- `testIn(backgroundScope)` / `turbineScope` test multiple flows interleaved.

### Testing cancellation

```kotlin
@Test fun `cancelling collection closes the socket`() = runTest {
    val socket = FakeSocket()
    val job = launch { ChatRepository(socket).messages().collect {} }
    runCurrent()
    assertTrue(socket.isOpen)
    job.cancel()
    runCurrent()
    assertFalse(socket.isOpen)          // awaitClose { } ran
}
```

---

## 6. Debounce, retries and timeouts with virtual time

### Debounced search

```kotlin
@Test fun `search waits 300ms after last keystroke`() = runTest {
    val repo = FakeDoctorRepository()
    val vm = SearchViewModel(repo)
    backgroundScope.launch(UnconfinedTestDispatcher(testScheduler)) { vm.results.collect() }

    vm.onQueryChanged("c")
    advanceTimeBy(100)
    vm.onQueryChanged("ca")
    advanceTimeBy(100)
    vm.onQueryChanged("car")

    advanceTimeBy(299); runCurrent()
    assertThat(repo.searchedQueries).isEmpty()             // not yet

    advanceTimeBy(1); runCurrent()
    assertThat(repo.searchedQueries).containsExactly("car") // only the final query, once
}
```

### Retry with backoff: assert exact delays

```kotlin
@Test fun `retries with exponential delays`() = runTest {
    val attemptTimes = mutableListOf<Long>()
    var calls = 0
    val result = retryWithBackoff(maxAttempts = 4, baseDelay = 1.seconds, random = FixedRandom /* returns max */) {
        attemptTimes += currentTime
        if (++calls < 4) throw IOException() else "ok"
    }
    assertEquals("ok", result)
    assertEquals(listOf(0L, 1_000L, 3_000L, 7_000L), attemptTimes)   // 1s, 2s, 4s gaps
}
```

Note that `retryWithBackoff` must use `delay()` (virtual-time friendly), not `Thread.sleep`.

### Timeouts

```kotlin
@Test fun `times out after 10 seconds`() = runTest {
    val api = FakeApi(delayMs = 15_000)
    assertFailsWith<TimeoutCancellationException> {
        withTimeout(10_000) { api.fetch() }
    }
    assertEquals(10_000, currentTime)
}
```

---

## 7. Common problems and fixes

| Symptom | Cause | Fix |
|---|---|---|
| `Module with the Main dispatcher is missing` | `viewModelScope` with no `setMain` | `MainDispatcherRule` |
| Assertion fails: coroutine "didn't run" | `StandardTestDispatcher` queued it | `runCurrent()` / `advanceUntilIdle()` |
| Test hangs and times out | infinite collector in the test scope | `backgroundScope`, or Turbine with `cancelAndIgnoreRemainingEvents` |
| `UncompletedCoroutinesError` | a launched coroutine never finished | cancel it, use `backgroundScope`, or a fake that completes |
| Flaky timing | real `Dispatchers.IO`/`Default` or `Thread.sleep` in code | inject dispatchers that share `testScheduler` |
| StateFlow `.value` stuck at initial | `WhileSubscribed` with no collector | start a background collector |
| Missed intermediate states | StateFlow conflation | assert final states, or an unconfined collector |
| Room or Retrofit real I/O in a unit test | real threads | fakes, or Robolectric + `allowMainThreadQueries`, accept real-time waits |

---

## Pitfalls

1. `runBlocking` in tests (real time, no virtual clock).
2. Hard-coded dispatchers in production code.
3. Multiple schedulers in one test.
4. Expecting to see every StateFlow emission.
5. Forgetting that `WhileSubscribed` needs a collector.
6. `Thread.sleep` in tests or code.
7. Not testing cancellation and error paths.
8. Over-relying on `UnconfinedTestDispatcher`, which hides real ordering bugs.

---

## Interview questions

1. How does `runTest` make `delay(10.minutes)` instant?
2. `StandardTestDispatcher` vs `UnconfinedTestDispatcher`?
3. `advanceUntilIdle` vs `advanceTimeBy` vs `runCurrent`?
4. How do you test code using `viewModelScope`?
5. Why must dispatchers be injected?
6. How do you test a StateFlow built with `stateIn(WhileSubscribed)`?
7. What is `backgroundScope` for?
8. How would you test a 300ms debounce exactly?
9. How do you test Flow errors and cancellation?

---

## Exercises

1. **Debounced search.** Test a search ViewModel with a 300ms debounce: only the last query is
   searched, timing is exact, and there are no real delays.
2. **Backoff.** Test `retryWithBackoff` (Phase 5, file 01) asserting exact attempt times and the
   give-up behavior.
3. **Flaky fix.** Find a test (or code path) in your apps using real dispatchers. Inject the
   dispatcher and make the test deterministic.
4. **Repository Flow.** Test an offline-first repository's `observe` + `refresh` with Turbine:
   cached emission, fresh emission, error on refresh keeps cached data.
5. **Cancellation.** Test that cancelling a `callbackFlow` collector unregisters the listener
   (`awaitClose`).

---

## Resources (with what you'll learn there)

### Official documentation
- **Testing Kotlin coroutines on Android**: https://developer.android.com/kotlin/coroutines/test
  - `runTest`, TestDispatchers, `setMain`, injecting dispatchers, and the MainDispatcherRule
    pattern.
- **Testing Kotlin flows on Android**: https://developer.android.com/kotlin/flow/test
  - Fakes for flows, testing StateFlow and `stateIn`, Turbine, and `backgroundScope`.
- **kotlinx-coroutines-test README**: https://github.com/Kotlin/kotlinx.coroutines/blob/master/kotlinx-coroutines-test/README.md
  - Authoritative details: virtual time, schedulers, dispatchers, `backgroundScope`, timeouts,
    and migration from the deprecated `runBlockingTest`.
- **kotlinx-coroutines-test API docs**: https://kotlinlang.org/api/kotlinx.coroutines/kotlinx-coroutines-test/
  - Reference for `TestScope`, `TestCoroutineScheduler`, `advanceTimeBy`, and more.
- **Turbine**: https://github.com/cashapp/turbine
  - API, timeouts, testing multiple flows, and common usage patterns.

### Articles and talks (search by exact title)
- **"An Early look at Kotlin Coroutines Test 1.6+"** / **"Migrating to the new coroutines 1.6
  test APIs"**, Márton Braun (zsmb.co)
  - A clear explanation of the new test APIs, Standard vs Unconfined, and migration pitfalls. The
    author wrote the official Android coroutine testing docs.
- **"Testing coroutines: StateFlow and WhileSubscribed"**, *ProAndroidDev* (Medium)
  - Why `.value` returns the initial value and how to start collectors in tests.
- **"Flow testing with Turbine"**, Cash App engineering blog / Jake Wharton
  - The design of Turbine and why unconsumed events fail tests.
- **"Coroutines in Practice"** / **"Testing coroutines"** talks, Manuel Vivo & Márton Braun
  (Android Dev Summit)
  - Live examples of testing ViewModels and repositories with virtual time.

---

## Checklist

- [ ] I can explain virtual time and both test dispatchers
- [ ] I tested debounce and backoff with exact timing
- [ ] I fixed a real-dispatcher flaky test
- [ ] I tested StateFlow, errors and cancellation
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
