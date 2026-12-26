# Structured Concurrency, Cancellation and Exceptions

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** file 07

## Why it matters

The hardest coroutine bugs aren't about starting work. They're about **stopping** it and handling
**failure**:
- work that keeps running after the user left the screen (wasted battery and data, crashes on
  stale state),
- an exception in one child that silently cancels everything,
- `catch (e: Exception)` swallowing cancellation so coroutines never stop,
- crashes from `async` exceptions you thought were handled.

---

## 1. Structured concurrency: the rules

Structured concurrency means **coroutines form a tree that matches your code's scopes**:

1. Every coroutine is launched in a **scope**, and its `Job` becomes a **child** of the scope's job.
2. A **parent completes only when all its children complete.**
3. **Cancelling a parent cancels all its children** (recursively).
4. **A failing child cancels its parent** (and so its siblings), unless a `SupervisorJob` or
   `supervisorScope` is involved.

```kotlin
viewModelScope.launch {                 // parent
    launch { loadDoctor() }             // child 1
    launch { loadReviews() }            // child 2
}
// User leaves → ViewModel cleared → viewModelScope cancelled → both children cancelled. No leaks.
```

`coroutineScope { }` gives you the same guarantee inside a suspend function. It **doesn't return
until all children finish**, and if one fails, the others are cancelled and the exception is
rethrown to the caller:

```kotlin
suspend fun loadScreen(): Screen = coroutineScope {
    val doctor = async { api.getDoctor() }
    val reviews = async { api.getReviews() }    // if this throws → doctor is cancelled → exception rethrown here
    Screen(doctor.await(), reviews.await())
}
```

This is why `GlobalScope` and `CoroutineScope(Job())` created ad hoc are dangerous: they break the
tree. Nobody cancels them and nobody waits for them.

---

## 2. Cancellation is cooperative

`job.cancel()` doesn't kill a thread. It sets the job to *cancelling*. The coroutine only stops at
a **cancellation point**:
- any suspending call from kotlinx.coroutines (`delay`, `withContext`, `await`, `emit`,
  `yield`, Channel operations…),
- explicit checks: `ensureActive()`, `isActive`, `yield()`.

At a cancellation point, a cancelled coroutine throws **`CancellationException`**. The exception
unwinds the stack, so `finally` blocks run.

### CPU loops ignore cancellation unless you check

```kotlin
// ❌ Keeps running after cancel: no suspension points
launch(Dispatchers.Default) {
    for (row in hugeList) process(row)
}

// ✅ Cooperative
launch(Dispatchers.Default) {
    for (row in hugeList) {
        ensureActive()          // throws CancellationException if cancelled
        process(row)
    }
}
```

### Blocking calls are not cancellable

`Thread.sleep`, a blocking socket read, or `InputStream.read` won't react to cancellation.
`runInterruptible { blockingCall() }` turns cancellation into a thread interrupt for code that
respects interrupts.

### Cleaning up

```kotlin
val job = launch {
    try {
        repeat(1_000) { i -> delay(500); upload(i) }
    } finally {
        // Runs on cancel. But you can't SUSPEND here: the coroutine is cancelled,
        // so calls like delay() would throw immediately…
        withContext(NonCancellable) {   // …unless you use NonCancellable
            saveProgress()              // a suspend call that must finish
        }
    }
}
```

Use `NonCancellable` **only** inside `finally` for short cleanup. Never as a way to "make work
unstoppable" (use an app scope or WorkManager for that).

### Timeouts

```kotlin
val doctor = withTimeout(5_000) { api.getDoctor() }          // throws TimeoutCancellationException
val maybe = withTimeoutOrNull(5_000) { api.getDoctor() }     // returns null on timeout
```

`TimeoutCancellationException` is a subclass of `CancellationException`. If you throw it out of
a `launch`, it's treated as cancellation (silent). Catch it near the timeout, or use
`withTimeoutOrNull`.

---

## 3. The `CancellationException` trap (very common!)

```kotlin
viewModelScope.launch {
    try {
        val doctor = repository.getDoctor()
        _state.update { it.copy(doctor = doctor) }
    } catch (e: Exception) {          // ❌ also catches CancellationException
        _state.update { it.copy(error = e.message) }
    }
}
```

If the scope is cancelled while `getDoctor()` suspends, `CancellationException` is caught. Then:
1. the "error" state is set even though nothing failed (the user just left),
2. the coroutine **keeps running** after the catch, though it should have stopped,
3. inside loops, it can turn into an infinite loop of retries.

**Fixes:**

```kotlin
// 1. Rethrow cancellation
catch (e: Exception) {
    if (e is CancellationException) throw e
    handle(e)
}

// 2. Catch specific exceptions (best)
catch (e: IOException) { … } catch (e: HttpException) { … }

// 3. A helper that does it right
inline fun <T> suspendRunCatching(block: () -> T): Result<T> = try {
    Result.success(block())
} catch (e: CancellationException) {
    throw e
} catch (e: Throwable) {
    Result.failure(e)
}
```

⚠️ The standard `runCatching { }` **also catches `CancellationException`**. Don't use it around
suspend calls without rethrowing.

---

## 4. How exceptions propagate

### In `launch`

An uncaught exception in a `launch`ed child:
1. cancels the child,
2. **propagates to the parent**, which cancels the parent and all siblings,
3. reaches the root. If there's no handler there, it goes to the thread's uncaught exception
   handler, which **crashes the app** on Android.

```kotlin
viewModelScope.launch {
    launch { throw IOException() }   // with a normal Job: cancels the sibling below
    launch { delay(1000); println("never printed") }
}
```

### In `async`

`async` keeps its exception inside the `Deferred` and rethrows it on `await()`. **But** `async`
is still a child, so a failure *also* propagates to the parent immediately, even before anyone calls
`await`:

```kotlin
coroutineScope {
    val a = async { throw IOException() }
    try { a.await() } catch (e: IOException) { /* caught… */ }
}   // …but coroutineScope still fails with IOException, because the child failed!
```

If you want "try each, keep going on failure", use `supervisorScope` and `await` inside try:

```kotlin
suspend fun loadAll(ids: List<String>): List<Doctor> = supervisorScope {
    ids.map { id -> async { api.getDoctor(id) } }
        .mapNotNull { deferred -> runCatchingNonCancellation { deferred.await() }.getOrNull() }
}
```

(`runCatchingNonCancellation` stands for a helper like `suspendRunCatching` above.)

### `SupervisorJob` and `supervisorScope`

With a supervisor, **children fail independently**: a failing child doesn't cancel its parent or
siblings. The child itself must handle its exception, or a `CoroutineExceptionHandler` must.

```kotlin
// viewModelScope = SupervisorJob() + Dispatchers.Main.immediate
viewModelScope.launch { throw IOException() }   // crashes the app (no handler)
viewModelScope.launch { loadOther() }           // …but siblings were NOT cancelled by it
```

**Common mistake:**

```kotlin
launch(SupervisorJob()) {        // ❌ this does NOT make children supervised
    launch { fail() }            // …and it detaches this coroutine from the parent (breaks structure)
    launch { other() }
}
```

Passing a `Job` to a builder makes it the *parent* of the new coroutine, so the new coroutine is no
longer a child of the outer scope. Use `supervisorScope { }` instead.

### `CoroutineExceptionHandler`

It's a last-resort handler, called **only for uncaught exceptions in root coroutines** (or direct
children of a supervisor). It has no effect on `async`, and none on children of a regular `Job`
(the parent handles those).

```kotlin
private val handler = CoroutineExceptionHandler { _, e -> logger.e("Unhandled", e) }
viewModelScope.launch(handler) { mightThrow() }
```

Use it for logging and crash reporting. Don't use it as normal error handling: catch errors close
to where they happen and turn them into UI state.

---

## 5. Decision table

| Situation | Use |
|---|---|
| All tasks must succeed, or fail together | `coroutineScope` + `async` |
| Independent tasks; one failing shouldn't stop the others | `supervisorScope` + try/catch in each child |
| Screen-level work | `viewModelScope` (already a supervisor) + try/catch inside each launch |
| Must finish even if the screen closes, while the process lives | injected application scope |
| Must finish even if the process dies | WorkManager |
| Short cleanup in `finally` that suspends | `withContext(NonCancellable)` |
| Limit how long something takes | `withTimeout` / `withTimeoutOrNull` |

---

## 6. Practical patterns for ViewModels

```kotlin
@HiltViewModel
class DoctorProfileViewModel @Inject constructor(
    private val repository: DoctorRepository,
) : ViewModel() {

    private val _state = MutableStateFlow(DoctorProfileState())
    val state: StateFlow<DoctorProfileState> = _state.asStateFlow()

    private var loadJob: Job? = null

    fun load(id: String) {
        loadJob?.cancel()                          // a new request replaces the old one
        loadJob = viewModelScope.launch {
            _state.update { it.copy(isLoading = true, error = null) }
            try {
                val (doctor, clinics) = coroutineScope {
                    val d = async { repository.getDoctor(id) }
                    val c = async { repository.getClinics(id) }
                    d.await() to c.await()
                }
                _state.update { it.copy(isLoading = false, doctor = doctor, clinics = clinics) }
            } catch (e: CancellationException) {
                throw e
            } catch (e: Exception) {
                _state.update { it.copy(isLoading = false, error = e.toUserMessage()) }
            }
        }
    }
}
```

What this gets right:
- an old request is cancelled when a new one starts (no race where a stale result overwrites a new
  one),
- parallel loads with all-or-nothing semantics,
- cancellation is rethrown,
- errors become state instead of crashes.

### Mutual exclusion

Coroutines on `Dispatchers.Default` run truly in parallel, so shared mutable state needs
protection. Use `Mutex` (it suspends, it doesn't block), not `synchronized`, around suspend calls:

```kotlin
private val refreshMutex = Mutex()
suspend fun refreshTokenOnce() = refreshMutex.withLock {
    if (!tokenStillValid()) api.refresh()
}
```

`synchronized` can't contain suspension points, and blocking a thread inside a coroutine is bad
anyway.

---

## Pitfalls

1. `catch (e: Exception)` or `runCatching` swallowing `CancellationException`.
2. `launch(SupervisorJob()) { }` breaking the parent-child link.
3. Expecting a `CoroutineExceptionHandler` to catch `async` failures or children's failures.
4. CPU loops without `ensureActive()`.
5. Suspending in `finally` without `NonCancellable`. The call fails immediately.
6. Using `NonCancellable` for whole operations instead of cleanup.
7. Not cancelling the previous job when starting a new search or load (race conditions).
8. `synchronized` around suspend calls. Use `Mutex`.

---

## Interview questions

1. What are the rules of structured concurrency?
2. How does cancellation work? Why is it "cooperative"? How do you make a CPU loop cancellable?
3. Why is `catch (e: Exception)` dangerous in coroutines? How do you fix it?
4. How do exceptions propagate from `launch` vs `async`?
5. What's the difference between `coroutineScope` and `supervisorScope`?
6. Why doesn't `launch(SupervisorJob()) { … }` do what people expect?
7. When does a `CoroutineExceptionHandler` get called?
8. How do you run cleanup that must suspend after cancellation?
9. How do you avoid a stale search result overwriting a newer one?
10. Why `Mutex` instead of `synchronized`?

---

## Exercises

1. **Cancellation trap.** Write a test where a coroutine with `catch (e: Exception)` keeps running
   after cancellation. Fix it with the rethrow pattern. Then grep both apps for
   `catch (e: Exception)` in suspend code and fix the risky ones.
2. **Propagation lab.** For each combination (`launch`/`async` × `coroutineScope`/`supervisorScope`
   × with/without try), predict what's cancelled and what crashes. Then run it and compare. Keep
   the table in your notes.
3. **Search with cancellation.** Build a search ViewModel where every new query cancels the previous
   request (`Job` approach). In file 09, rebuild it with `flatMapLatest` and compare.
4. **Token refresh.** Implement `refreshTokenOnce()` with a `Mutex` so 5 concurrent 401 responses
   trigger exactly one refresh. Unit-test it.
5. **Cooperative CPU work.** Write a function processing 1M items on `Default`, cancel it after
   100 ms, and prove that it stops (with and without `ensureActive()`).

---

## Resources (with what you'll learn there)

### Official documentation
- **Cancellation and timeouts**: https://kotlinlang.org/docs/cancellation-and-timeouts.html
  - Cooperative cancellation, `isActive`/`ensureActive()`/`yield()`, closing resources with
    `finally` and `use`, `withContext(NonCancellable)`, and `withTimeout` vs `withTimeoutOrNull`.
- **Coroutine exception handling**: https://kotlinlang.org/docs/exception-handling.html
  - Exception propagation in `launch` vs `async`, `CoroutineExceptionHandler` (where it works and
    where it doesn't), cancellation exceptions, aggregated exceptions, and supervision
    (`SupervisorJob`, `supervisorScope`).
- **Coroutine context and dispatchers**: https://kotlinlang.org/docs/coroutine-context-and-dispatchers.html
  - Job hierarchy (parent/child), context inheritance, and why passing a `Job()` into a builder
    breaks structured concurrency.

### Books
- **Kotlin Coroutines: Deep Dive** (Marcin Moskała), chapters "Job and awaiting children", "Cancellation", "Exception handling", "Coroutine scope functions", "Constructing a coroutine scope"
  - The precise rules of structured concurrency with many small runnable examples.

### Articles (search by exact title)
- **"Structured concurrency"**, Roman Elizarov (Medium, 2018)
  - Why Kotlin moved away from `GlobalScope` launching, and how scopes prevent leaks and lost
    errors.
- **"Notes on structured concurrency, or: Go statement considered harmful"**, Nathaniel J. Smith (vorpus.org, 2018)
  - The essay that inspired structured concurrency across languages (Trio, Kotlin, Swift).
- **"Cancellation in coroutines"** and **"Exceptions in coroutines"**, Florina Muntenescu & Manuel Vivo (Android Developers Medium, 2019)
  - Clear diagrams of cancellation propagation, `SupervisorJob` pitfalls, and where to install
    handlers.
- **"Coroutines & Patterns for work that shouldn't be cancelled"**, Manuel Vivo (Android Developers Medium, 2019)
  - Using an application-scoped `externalScope` for work that must finish (saving data) even if
    the screen is closed.
- **"The suspending trap: catching CancellationException"** / **"runCatching and coroutines"**, kt.academy and community articles
  - Why `catch (e: Exception)` and `runCatching` can swallow cancellation, and how to rethrow it.

---

## Checklist

- [ ] I can draw a coroutine tree and predict what gets cancelled on failure
- [ ] I fixed CancellationException swallowing in real code
- [ ] I completed the propagation lab table
- [ ] I implemented single-flight token refresh with Mutex
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
