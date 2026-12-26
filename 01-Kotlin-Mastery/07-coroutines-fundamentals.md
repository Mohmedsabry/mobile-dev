# Coroutines Fundamentals: How Suspension Really Works

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 01–06

## Why it matters

Every network call, database query and `Flow` in your apps runs on coroutines. Most developers use
`viewModelScope.launch { }` and `withContext(Dispatchers.IO)` without knowing what a suspend
function *is*. That leads to:
- blocking calls inside coroutines (freezing the UI even though the code "is async"),
- wrong dispatchers,
- confusion about what runs in parallel and what runs one after another.

This file explains the machinery. File 08 covers lifetimes, cancellation and errors. File 09 covers
Flow.

---

## 1. What problem coroutines solve

Threads are expensive: ~1 MB of stack each, OS scheduling, context switches. Callbacks are cheap
but nest badly ("callback hell") and make error handling and cancellation painful.

Coroutines let you write **sequential-looking code** that **doesn't block a thread** while it waits:

```kotlin
suspend fun loadDoctorScreen(id: String): DoctorScreen {
    val doctor = api.getDoctor(id)          // suspends while waiting for the network
    val clinics = api.getClinics(doctor.id) // runs after the first one finishes
    return DoctorScreen(doctor, clinics)
}
```

While waiting, the thread is **free** to do other work, like drawing frames. You can run
100,000 coroutines on a handful of threads:

```kotlin
runBlocking {
    repeat(100_000) { launch { delay(1_000); print(".") } }   // fine; 100k threads would crash
}
```

---

## 2. `suspend`: the compiler transformation (CPS)

A `suspend` function is compiled with **Continuation-Passing Style**. The compiler:

1. Adds a hidden parameter `Continuation<T>`, the "rest of the computation".
2. Changes the return type to `Any?`. The function returns either the real result or the special
   marker `COROUTINE_SUSPENDED`.
3. Turns the body into a **state machine** with one state per suspension point.

```kotlin
// What you write
suspend fun loadDoctorScreen(id: String): DoctorScreen

// Roughly what the JVM sees
fun loadDoctorScreen(id: String, continuation: Continuation<DoctorScreen>): Any?
```

The state machine for the function above looks roughly like this:

```kotlin
// simplified pseudo-code of the generated state machine
class LoadDoctorScreenSM(val completion: Continuation<DoctorScreen>) : ContinuationImpl {
    var label = 0                 // which suspension point we're at
    var doctor: Doctor? = null    // locals that live across suspension points are saved here
    var result: Any? = null

    override fun invokeSuspend(result: Any?): Any? {
        this.result = result
        return loadDoctorScreen(id, this)   // re-enter the function with the saved state
    }
}

fun loadDoctorScreen(id: String, cont: Continuation<*>): Any? {
    val sm = cont as? LoadDoctorScreenSM ?: LoadDoctorScreenSM(cont)
    when (sm.label) {
        0 -> {
            sm.label = 1
            val r = api.getDoctor(id, sm)                 // pass the state machine as continuation
            if (r === COROUTINE_SUSPENDED) return COROUTINE_SUSPENDED
            sm.result = r                                 // finished immediately: fall through
        }
        1 -> { /* resumed here later with the result */ }
    }
    sm.doctor = sm.result as Doctor
    // … label 2 for getClinics, then build and return DoctorScreen
}
```

Key insights:
- **Suspending = returning `COROUTINE_SUSPENDED`** and unwinding the thread's stack. The thread is
  now free.
- **Resuming = someone calls `continuation.resumeWith(result)`**: for example, OkHttp's callback
  thread when the response arrives. The state machine continues from the saved `label`.
- **Locals** that live across suspension points are stored in fields of the state machine object.
  That's how a coroutine "remembers" where it was without a thread stack.
- A suspend function that never actually suspends just runs straight through. No thread switching
  happens by magic.

### Bridging callbacks: `suspendCancellableCoroutine`

This is how libraries turn callback APIs into suspend functions. It's the primitive below
everything:

```kotlin
suspend fun FusedLocationProviderClient.awaitLastLocation(): Location? =
    suspendCancellableCoroutine { cont ->
        lastLocation
            .addOnSuccessListener { location -> cont.resume(location) }
            .addOnFailureListener { e -> cont.resumeWithException(e) }
        cont.invokeOnCancellation { /* cancel the underlying request if possible */ }
    }
```

Rules: resume **exactly once**, and handle cancellation. Prefer `suspendCancellableCoroutine` over
`suspendCoroutine`, because the cancellable version supports cancellation.

---

## 3. Suspending is not "running in the background"

**The #1 misconception:** marking a function `suspend` doesn't move it off the main thread.

```kotlin
suspend fun parseHugeJson(text: String): Data {
    return Json.decodeFromString(text)   // CPU work → blocks whatever thread runs this!
}

viewModelScope.launch {                  // runs on Dispatchers.Main.immediate
    val data = parseHugeJson(text)       // ❌ freezes the UI
}
```

A function only *suspends* at suspension points that actually suspend (`delay`, `withContext`, a
Retrofit suspend call, `await`). CPU work or blocking I/O between them occupies the thread.

**Main-safety convention:** every suspend function should be safe to call from the main thread.
The function that does blocking or heavy work is responsible for switching:

```kotlin
class DoctorRepository(private val io: CoroutineDispatcher = Dispatchers.IO) {
    suspend fun parse(text: String): Data = withContext(Dispatchers.Default) {   // CPU
        Json.decodeFromString(text)
    }
    suspend fun readCache(): String = withContext(io) { file.readText() }        // blocking I/O
}
```

Retrofit and Room suspend functions are already main-safe. They switch internally, so wrapping them
in `withContext(Dispatchers.IO)` is unnecessary.

---

## 4. Builders: `launch`, `async`, `runBlocking`, `coroutineScope`

| Builder | Returns | Use for |
|---|---|---|
| `launch` | `Job` | fire-and-forget work whose result you don't need back |
| `async` | `Deferred<T>` | concurrent work whose result you `await()` |
| `runBlocking` | `T` | **only** in `main()` functions and old tests: blocks the thread |
| `coroutineScope { }` | `T` | inside a suspend function, run children and wait for them all |
| `supervisorScope { }` | `T` | like `coroutineScope`, but one child failing doesn't cancel siblings |
| `withContext(ctx) { }` | `T` | switch dispatcher or context for a block and return its result |

### Sequential vs concurrent

```kotlin
// Sequential: ~2 s total
suspend fun sequential(): Screen {
    val doctor = api.getDoctor(id)        // 1 s
    val reviews = api.getReviews(id)      // 1 s
    return Screen(doctor, reviews)
}

// Concurrent: ~1 s total
suspend fun concurrent(): Screen = coroutineScope {
    val doctor = async { api.getDoctor(id) }
    val reviews = async { api.getReviews(id) }
    Screen(doctor.await(), reviews.await())
}
```

`async` without a surrounding scope (for example `GlobalScope.async`) loses structured concurrency.
Always use `async` inside `coroutineScope` or a lifecycle scope.

**Lazy async:** `async(start = CoroutineStart.LAZY)` doesn't start until `await()` or `start()`.
It's rarely needed.

---

## 5. CoroutineContext: the coroutine's "environment"

A `CoroutineContext` is an indexed set of elements, combined with `+`:

| Element | Purpose |
|---|---|
| `Job` | lifecycle: cancellation and parent-child relations |
| `CoroutineDispatcher` | which thread(s) run it |
| `CoroutineName` | debugging name |
| `CoroutineExceptionHandler` | last-resort handler for uncaught exceptions (file 08) |

```kotlin
launch(Dispatchers.IO + CoroutineName("sync")) { /* … */ }
```

Children **inherit** the parent's context, except the `Job`: every coroutine gets its own new
`Job`, whose parent is the scope's job. The right-hand side of `+` overrides the left.

`coroutineContext[Job]` and `currentCoroutineContext()` let you inspect it.

---

## 6. Dispatchers

| Dispatcher | Threads | Use for |
|---|---|---|
| `Dispatchers.Main` | Android main thread | UI work, calling suspend main-safe functions |
| `Dispatchers.Main.immediate` | main, **without re-dispatching** if already on main | `viewModelScope` and `lifecycleScope` use it: avoids an extra frame delay |
| `Dispatchers.Default` | number of CPU cores (min 2) | CPU work: parsing, sorting, diffing, image processing |
| `Dispatchers.IO` | up to 64 (or more), **shares threads with Default** | blocking I/O: files, legacy blocking APIs, JDBC |
| `Dispatchers.Unconfined` | runs in the caller's thread until first suspension | almost never; special cases and tests |
| `dispatcher.limitedParallelism(n)` | view with at most n parallel tasks | e.g. a single-threaded DB writer: `Dispatchers.IO.limitedParallelism(1)` |

### `Main` vs `Main.immediate`

```kotlin
// Already on main thread:
launch(Dispatchers.Main) { show() }          // posts to the end of the queue → runs on a later loop pass
launch(Dispatchers.Main.immediate) { show() } // runs right now, synchronously, until first suspension
```

### Inject dispatchers

Hardcoding `Dispatchers.IO` makes tests use real threads, which makes them flaky. Inject them:

```kotlin
class SyncRepository @Inject constructor(
    @IoDispatcher private val io: CoroutineDispatcher,
)
```

In tests you pass a `StandardTestDispatcher` (Phase 6).

---

## 7. Jobs and their states

```
New ──start──▶ Active ──complete body──▶ Completing ──children done──▶ Completed
                  │                          │
                  └──cancel/fail──▶ Cancelling ──children done──▶ Cancelled
```

- `job.isActive`, `isCompleted`, `isCancelled`
- `job.join()` suspends until it finishes. `job.cancel()` requests cancellation.
  `job.cancelAndJoin()` does both.
- A parent job doesn't complete until **all its children** complete. That's the core of
  structured concurrency (file 08).

---

## 8. Android scopes

| Scope | Lives until | Dispatcher |
|---|---|---|
| `viewModelScope` | `ViewModel.onCleared()` | `Main.immediate` + `SupervisorJob` |
| `lifecycleScope` | `Lifecycle` DESTROYED | `Main.immediate` + `SupervisorJob` |
| `rememberCoroutineScope()` | the composable leaves the composition | composition's `Main` dispatcher |
| `LaunchedEffect(key)` | key changes, or it leaves the composition | composition's dispatcher |
| `GlobalScope` | the process | `Default` — ⚠️ avoid: no cancellation, leaks |
| custom app scope (injected) | the process, but controlled and testable | your choice |

For work that must outlive a screen (for example "save the note even if the user leaves"), inject
an **application-level `CoroutineScope`** (a `SupervisorJob() + Dispatchers.Default` singleton),
or use WorkManager if it must survive process death. Don't use `GlobalScope`.

---

## 9. `delay` vs `Thread.sleep`, `yield`

- `delay(ms)` **suspends**: the thread is free and the timer is handled by the dispatcher.
- `Thread.sleep(ms)` **blocks** the thread. Never use it in coroutines.
- `yield()` gives other coroutines on the same dispatcher a chance to run, and checks for
  cancellation. Useful in long CPU loops.

---

## Pitfalls

1. Thinking `suspend` means "background thread".
2. Wrapping Retrofit/Room calls in `withContext(Dispatchers.IO)`. It's unnecessary (they're
   main-safe).
3. Using `runBlocking` in Android production code (it blocks the main thread, which risks an ANR).
4. Using `GlobalScope` for "fire and forget".
5. `async` without `await`: exceptions can be lost or crash the scope later (file 08).
6. Hardcoded dispatchers that make tests slow and flaky.
7. Blocking calls (`Thread.sleep`, `.get()` on futures, blocking file reads) on `Dispatchers.Default`
   starve the CPU pool.

---

## Interview questions

1. What does the compiler do to a `suspend` function? What is a `Continuation`?
2. What does "suspending" mean for the thread? What resumes the coroutine?
3. Does `suspend` make a function run in the background? Explain main-safety.
4. `launch` vs `async`: when do you use each? How do you run two requests concurrently?
5. Explain `Dispatchers.Default` vs `IO`. Why do they share threads? What's `limitedParallelism`
   for?
6. `Dispatchers.Main` vs `Main.immediate`?
7. What's in a `CoroutineContext`? What's inherited by children and what isn't?
8. How do you convert a callback API to a suspend function?
9. Which scope would you use to finish saving data after the user leaves a screen?

---

## Exercises

1. **Decompile a suspend function.** Write a suspend function with two `delay`s and a local variable
   between them. Decompile it (*Show Kotlin Bytecode → Decompile*) and find the `label`, the saved
   local and `COROUTINE_SUSPENDED`.
2. **Sequential vs concurrent.** With two fake APIs using `delay(1000)`, measure both versions with
   `measureTimeMillis`, then do it again with `runTest` (Phase 6) and see virtual time.
3. **Main-safety audit.** Search your apps for `withContext(Dispatchers.IO)` around Retrofit/Room
   calls (remove them) and for heavy CPU work on main (move it to `Default`).
4. **Callback bridge.** Wrap a callback API (Location, Firebase Task or `CountDownTimer`) with
   `suspendCancellableCoroutine`, including cancellation. Test that cancelling the coroutine stops
   the underlying work.
5. **Dispatcher injection.** Add an `@IoDispatcher` / `@DefaultDispatcher` Hilt qualifier module to
   one app and inject it into one repository.

---

## Resources (with what you'll learn there)

### Official documentation
- **Coroutines guide**: https://kotlinlang.org/docs/coroutines-guide.html (**read all of it**)
  - Basics (`launch`, `runBlocking`, scopes), composing suspending functions (`async`), context
    and dispatchers, Flow, channels, exception handling, and shared mutable state.
- **Kotlin coroutines on Android**: https://developer.android.com/kotlin/coroutines
  - `viewModelScope`, `lifecycleScope`, main-safety, and moving work off the main thread with
    `withContext(Dispatchers.IO)`.
- **Best practices for coroutines in Android**: https://developer.android.com/kotlin/coroutines/coroutines-best-practices
  - Inject dispatchers, make suspend functions main-safe, don't expose mutable types, avoid
    `GlobalScope`, and make coroutines cancellable.
- **KEEP: Kotlin coroutines design document**: https://github.com/Kotlin/KEEP/blob/master/proposals/coroutines.md
  - The formal design: continuations, the CPS transformation, state machines, intrinsics
    (`suspendCoroutineUninterceptedOrReturn`). Deep, but the source of truth.

### Books
- **Kotlin Coroutines: Deep Dive** (Marcin Moskała)
  - **The coroutines book**: how suspension works under the hood, builders, context, dispatchers,
    jobs, cancellation, exceptions, scopes, testing, Flow, and best practices.

### Talks and articles (search by exact title)
- **"Deep Dive into Coroutines on JVM"**, Roman Elizarov (KotlinConf 2017)
  - The original explanation of the state machine the compiler generates for `suspend` functions.
- **"Kotlin Coroutines in Practice"**, Roman Elizarov (KotlinConf 2018)
  - Structured concurrency, CSP-style channels, and real patterns.
- **"Coroutines on Android (part I–III)"**, Sean McQuillan (Android Developers Medium, 2019)
  - Background, getting started, and real-world patterns (one-shot requests, concurrency
    patterns).
- **"Blocking threads, suspending coroutines"**, Roman Elizarov (Medium, 2018)
  - The crucial difference between blocking and suspending, and why `Thread.sleep` in a
    coroutine is a bug.

---

## Checklist

- [ ] I can explain CPS and the state machine with a drawing
- [ ] I can explain why `suspend` ≠ background thread
- [ ] I decompiled a suspend function and found the state machine
- [ ] I wrapped a callback API with suspendCancellableCoroutine
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
