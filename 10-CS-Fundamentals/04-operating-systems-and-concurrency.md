# Operating Systems and Concurrency

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 1 coroutines, Phase 2 (processes, lifecycle)

## Why it matters

Every Android bug report that says "sometimes" is probably a concurrency bug:
- a race between a refresh and a write,
- a deadlock between two locks,
- a stale value read from another thread.

The OS also decides:
- when your process dies (the LMK),
- how your app talks to system services (Binder),
- why the main thread must never block.

Understanding these foundations makes coroutines, ANRs and process death **predictable** instead
of mysterious.

---

## 1. Processes and threads

| | Process | Thread |
|---|---|---|
| Memory | **own address space** (isolated) | **shares** the process memory with other threads |
| Creation cost | high (fork, page tables) | lower (stack + registers) |
| Communication | IPC (pipes, sockets, shared memory, **Binder**) | shared variables (needs synchronization!) |
| Crash impact | isolated | one thread's uncaught exception kills the whole process (JVM default) |

- On Android, **each app is a Linux process** (usually one, optionally more with
  `android:process`) with a unique **Linux user ID**. That's the sandbox.
- Within it there are many threads:
  - **main/UI thread**,
  - **RenderThread**,
  - Binder thread pool,
  - GC threads,
  - `Dispatchers.Default` (CPU cores) and `Dispatchers.IO` (64+ threads) pools,
  - OkHttp's dispatcher threads.

### Context switching and scheduling
- The **scheduler** decides which thread runs on which CPU core and for how long. Linux uses CFS
  (Completely Fair Scheduler), and EEVDF since kernel 6.6.
- A **context switch** saves one thread's registers and loads another's. It costs microseconds,
  plus cache pollution. Thousands of threads mean lots of switching and memory (each thread stack
  is ~1 MB by default on the JVM/ART). **That's why coroutines** (thousands per thread) are
  cheaper than threads.
- **Priorities:** Android boosts the foreground app's UI thread and RenderThread
  (`THREAD_PRIORITY_DISPLAY`) and puts background apps in restricted **cgroups**. Big.LITTLE CPUs
  put background work on efficiency cores.
- **Thread states:** running, runnable (waiting for CPU), blocked/waiting (lock, I/O, sleep). In
  Perfetto, the main thread in "Runnable" for a long time means CPU contention. In
  "Uninterruptible sleep", it means I/O.

---

## 2. Memory

### Virtual memory
- Each process sees a private **virtual address space**. The OS and the **MMU** map virtual pages
  (4 KB; **16 KB on newer Android devices**, see below) to physical RAM frames through **page
  tables**.
- Benefits:
  - isolation between processes,
  - lazy allocation (pages are allocated on first touch),
  - memory-mapped files (code, `.oat` files, SQLite can use `mmap`),
  - shared pages (zygote-preloaded classes shared by all apps: copy-on-write).
- **Page fault:** access to a page that isn't in RAM. Minor faults just map a page. Major faults
  read from disk (slow).
- **Android has no swap to disk** in the traditional sense. It uses **zRAM** (compressed RAM) and
  **kills processes** (LMK) under pressure.

**16 KB page sizes:** Android 15+ supports devices with 16 KB pages (better performance). Apps with
**native code** must be built 16 KB-aligned (NDK r28+, AGP 8.5.1+). Google Play requires 16 KB
support for apps targeting Android 15+ (from November 2025). Check this if your apps include `.so`
libraries (maps, video SDKs).

### Stack vs heap
| | Stack | Heap |
|---|---|---|
| What | function call frames: local primitives, references, return addresses | objects (`new`, every Kotlin class instance) |
| Per | **thread** | process (shared by all threads) |
| Lifetime | automatic (popped on return) | until garbage collected |
| Size | small (~1 MB per thread on Android main, configurable for others) | large (app heap limit, Phase 7) |
| Errors | `StackOverflowError` (deep recursion) | `OutOfMemoryError` |

### Garbage collection overview
- **Tracing GC:** start from GC roots (stacks, statics, JNI), mark reachable objects, and reclaim
  the rest.
- **Generational hypothesis:** most objects die young. Collect the young generation often and
  cheaply.
- **Concurrent collectors** (ART's CC) do most of the work while app threads run, with short
  pauses.
- **Reference counting** (Swift/ObjC ARC, Python primarily) frees objects immediately when the
  count reaches 0, but can't collect cycles without help (Swift's `weak`/`unowned`). Useful when
  comparing with iOS (Phase 14).
- Deeper ART detail is in Phase 7, file 02.

---

## 3. Concurrency hazards

### Race condition
The result depends on the timing of threads. The classic example is the **lost update**:

```kotlin
var count = 0
fun main() = runBlocking {
    withContext(Dispatchers.Default) {
        repeat(1_000) { launch { repeat(1_000) { count++ } } }    // count++ = read, add, write — NOT atomic
    }
    println(count)    // expected 1,000,000; prints something like 563,212 — updates lost
}
```

Two threads read `count = 5`, both write `6`, and one increment is lost.

**Check-then-act** races:

```kotlin
if (!cache.containsKey(id)) cache[id] = load(id)     // two threads both see "missing", both load (or worse, overwrite)
```

### Deadlock
Two or more threads wait forever for each other. It requires all four **Coffman conditions**:
1. **Mutual exclusion:** resources can't be shared.
2. **Hold and wait:** holding one lock while waiting for another.
3. **No preemption:** locks can't be forcibly taken.
4. **Circular wait:** A waits for B's lock while B waits for A's.

```kotlin
val lockA = Any(); val lockB = Any()
thread { synchronized(lockA) { Thread.sleep(50); synchronized(lockB) { println("T1") } } }
thread { synchronized(lockB) { Thread.sleep(50); synchronized(lockA) { println("T2") } } }   // deadlock
```

**Prevention:**
- **lock ordering** (always acquire A before B),
- `tryLock` with a timeout,
- holding locks for short times without calling unknown code (callbacks) while holding them,
- higher-level structures (actors, channels, immutable data).

On Android, a main-thread deadlock means an **ANR**. A thread dump (Perfetto, ANR traces) shows
the threads waiting on locks held by each other.

### Livelock and starvation
- **Livelock:** threads keep reacting to each other without progress (two people stepping aside
  in a corridor forever). For example, retry loops that collide repeatedly. Fix it with
  randomized backoff (jitter!).
- **Starvation:** a thread never gets the resource (unfair locks, low priority, a pool saturated
  by long tasks). For example, `Dispatchers.Default` blocked by I/O calls starves CPU tasks, which
  is why I/O belongs on `Dispatchers.IO`.

---

## 4. Synchronization tools

### Locks and monitors

```kotlin
private val lock = Any()
private var balance = 0
fun deposit(x: Int) = synchronized(lock) { balance += x }          // JVM monitor: mutual exclusion + memory visibility

private val rw = ReentrantReadWriteLock()
fun read() = rw.read { balance }                                     // many readers OR one writer
fun write(x: Int) = rw.write { balance = x }
```

- `synchronized` / `ReentrantLock`: **reentrant** (the same thread can re-acquire), and **block
  the thread** while waiting.
- **Never block inside coroutines with `synchronized` around suspension points** (you can't
  suspend inside `synchronized`, and blocking a dispatcher thread hurts others). Use the coroutine
  `Mutex`.

### Coroutine Mutex and Semaphore

```kotlin
private val mutex = Mutex()
suspend fun refreshToken(): Token = mutex.withLock { /* suspends, doesn't block the thread */ … }

private val semaphore = Semaphore(permits = 3)
suspend fun upload(file: File) = semaphore.withPermit { api.upload(file) }   // at most 3 concurrent uploads
```

- `Mutex` is **not reentrant** (locking it again from the same coroutine deadlocks).
- A semaphore limits concurrency (N permits). A mutex is a semaphore with 1 permit (plus ownership
  semantics).

### Atomics (lock-free)

```kotlin
val counter = AtomicInteger(0)
counter.incrementAndGet()                                   // atomic read-modify-write via CPU compare-and-swap (CAS)
val state = AtomicReference(State.Idle)
state.compareAndSet(State.Idle, State.Loading)              // only one thread wins
// Kotlin: MutableStateFlow.update { } uses CAS internally — that's why update{} is safe (Phase 4)
```

**CAS (compare-and-swap):** "set to X only if it's still Y". Retry on failure. No blocking. It's
the foundation of lock-free structures (`ConcurrentHashMap`, `ConcurrentLinkedQueue`, and coroutine
internals). Beware the **ABA problem** (a value changes A→B→A, and CAS can't tell).

### Memory visibility and the Java Memory Model (JMM)
CPUs and compilers **reorder** instructions and **cache** values per core. Without synchronization,
**one thread may never see another thread's write**, or may see writes in a different order.

```kotlin
var running = true                       // ❌ the worker thread may cache `running` and loop forever
thread { while (running) { /* work */ } }
running = false

@Volatile var running2 = true            // ✅ every read sees the latest write; no reordering across it
```

The JMM defines **happens-before** relationships that guarantee visibility. A write is visible to a
read if the write happens-before the read. Happens-before is created by:
- unlocking a monitor → subsequent locking of the same monitor,
- writing a `@Volatile` field → subsequent reads of it,
- `Thread.start()` → actions in the started thread. A thread's actions → another thread's
  `join()` returning,
- writes before publishing an object through a concurrent collection, `AtomicX` or a `Future` →
  reads after retrieving it,
- in coroutines: **structured concurrency and suspension points provide the needed ordering
  within one coroutine**, even if it resumes on another thread. Shared mutable state **between**
  coroutines still needs synchronization.

**Practical rules:**
1. **Prefer immutability.** Immutable objects (all `val`, immutable collections), safely
   published, need no synchronization.
2. **Confine state to one thread or coroutine** (thread confinement): the UI state is only touched
   on Main, and an actor owns its state.
3. Otherwise use **thread-safe structures** (`StateFlow`, `ConcurrentHashMap`, atomics) or
   **locks/Mutex** consistently around **all** accesses (reads too!).

---

## 5. Concurrency models

| Model | Idea | Where you see it |
|---|---|---|
| **Threads + shared memory + locks** | OS threads share data protected by locks | Java classic, `synchronized` |
| **Thread pools / executors** | reuse a fixed set of threads for many tasks | `ExecutorService`, OkHttp dispatcher, `Dispatchers.IO/Default` |
| **Event loop** | one thread processes a queue of events/callbacks. Never block it | **Android's main Looper/Handler/MessageQueue**, JavaScript/Node.js, Netty |
| **Actors** | isolated state owned by an actor. Communicate only by messages (mailbox). No shared memory | Erlang/Akka. In Kotlin: a coroutine + `Channel` owning state |
| **CSP (communicating sequential processes)** | independent processes communicate through channels | Go goroutines + channels, Kotlin `Channel` |
| **Coroutines (structured concurrency)** | lightweight suspendable computations on top of thread pools, with scoped lifetimes and cancellation | Kotlin coroutines, Swift async/await |
| **Reactive streams** | data as asynchronous streams with operators and backpressure | RxJava, Kotlin Flow, Reactor |

### How coroutines relate to threads
- A coroutine is a **state machine** (the compiler transforms `suspend` functions with a
  continuation). When it suspends, it **releases its thread**. When resumed, it continues on a
  thread chosen by its **dispatcher**.
- `Dispatchers.Main` = the Android main Looper (an event loop).
  `Dispatchers.Default` = a CPU-bound pool (number of cores).
  `Dispatchers.IO` = an elastic pool (64+ threads) for blocking I/O.
- **Coroutines don't remove the need for synchronization** when multiple coroutines on
  multi-threaded dispatchers share mutable state. Use `Mutex`, atomics, `StateFlow.update`, or
  confinement (`limitedParallelism(1)`, a single-thread context, or an actor).

```kotlin
// Actor-style confinement with a channel: one coroutine owns `cache`
sealed interface CacheMsg { data class Get(val id: String, val reply: CompletableDeferred<Doctor?>) : CacheMsg; data class Put(val d: Doctor) : CacheMsg }
fun CoroutineScope.cacheActor() = Channel<CacheMsg>(Channel.UNLIMITED).also { ch ->
    launch {
        val cache = HashMap<String, Doctor>()                // only touched by this coroutine → no locks
        for (msg in ch) when (msg) {
            is CacheMsg.Get -> msg.reply.complete(cache[msg.id])
            is CacheMsg.Put -> cache[msg.d.id] = msg.d
        }
    }
}
```

### The Android main thread (event loop)

```
Looper.loop(): while (true) { msg = queue.next() /* may block waiting */ ; msg.target.dispatchMessage(msg) }
```

Input events, lifecycle callbacks, Choreographer frame callbacks, `Handler.post`, and
`Dispatchers.Main` continuations are all messages in this queue. **Any long message delays
everything else**, causing dropped frames (more than 16 ms) and ANRs (more than 5 s for input).

---

## 6. Android specifics

### Zygote
- At boot, the **zygote** process starts the ART runtime and **preloads** common framework classes
  and resources.
- To launch an app, the system **forks** zygote. The child inherits the preloaded memory pages
  **copy-on-write**, which makes app startup fast and shares memory across apps.
- Then it specializes: sets the UID, SELinux context, loads your APK, and creates `Application`.
  This is the "process start" part of a cold start (Phase 7, file 03).

### Binder IPC

```
 App process                                     system_server process
┌───────────────────────┐                      ┌──────────────────────────────┐
│ ActivityManager proxy │  transact(code,      │ ActivityManagerService stub   │
│ (AIDL-generated)      │  Parcel) ──────────► │ onTransact() on a Binder      │
│                       │                      │ thread pool thread            │
│      (caller blocks   │ ◄───── reply Parcel ─│                               │
│       until reply)    │                      └──────────────────────────────┘
└──────────┬────────────┘                                     ▲
           │  ioctl(/dev/binder)                              │
           ▼                                                  │
     ┌───────────────────── Binder kernel driver ─────────────┘
     │ copies data once (mmap'd buffers), tracks object references,
     │ passes caller UID/PID (for permission checks), manages thread pools
     └───────────────────────────────────────────────────────────
```

- **Binder** is Android's IPC mechanism. Nearly **every system API call** (`startActivity`,
  `getSystemService` methods, `ContentResolver.query`, `PackageManager`) is a Binder transaction
  to `system_server` or another process.
- **Synchronous by default:** the caller **blocks** until the reply. A slow system service ⇒ your
  main thread is blocked ⇒ jank or ANR. Perfetto shows `binder transaction` slices. **Don't make
  many Binder calls on the main thread** (for example `PackageManager` queries in a loop).
- **Transaction buffer limit: ~1 MB per process** (shared by in-flight transactions). Large
  Parcels throw **`TransactionTooLargeException`**. Typical causes are big Bundles in
  `onSaveInstanceState` and big Intent extras. Pass IDs, not data (Phase 2, Phase 3 navigation).
- **AIDL** generates proxy and stub code for your own cross-process services. **Messenger** is a
  simpler queue-based IPC built on Binder.
- Security: Binder provides the **caller's UID/PID** reliably (`Binder.getCallingUid()`), and
  services use it for permission checks.

### The low-memory killer (lmkd)
- It monitors memory pressure (PSI: pressure stall information) and kills processes by
  **oom_adj score**:
  - cached/background apps first,
  - then services,
  - then perceptible (playing music), visible,
  - and the foreground app last.
- Your app's **importance** changes with its state (foreground Activity, foreground service,
  background). After it's killed, the user returns to a **cold start with restored state**
  (`SavedStateHandle`, Phase 2).
- Reduce kills: a smaller memory footprint, trimming caches in `onTrimMemory`, and not holding huge
  bitmaps in the background (Phase 7, file 02).

---

## Pitfalls

1. `count++` or check-then-act on shared state without synchronization.
2. Nested locks acquired in inconsistent order (deadlocks).
3. `synchronized` or blocking calls inside coroutines on shared dispatchers.
4. Assuming a `Mutex` is reentrant.
5. Non-volatile flags read across threads.
6. Blocking I/O on `Dispatchers.Default` (starvation) or on Main (ANR).
7. Many Binder calls on the main thread. Big Bundles/Parcels.
8. Thinking coroutines remove the need for thread safety.

---

## Interview questions

1. Process vs thread? How does Android use processes for security?
2. What's a context switch, and why are coroutines cheaper than threads?
3. Stack vs heap? What causes StackOverflowError vs OutOfMemoryError?
4. What's a race condition? Show a lost update and three fixes.
5. What are the four conditions for deadlock? How do you prevent it?
6. What does `@Volatile` guarantee? What's happens-before?
7. Mutex vs synchronized vs atomic: when do you use each with coroutines?
8. Explain Android's main thread event loop.
9. What is zygote, and why does it speed up app launch?
10. How does Binder work? What's TransactionTooLargeException?

---

## Exercises

1. **Race condition lab.** Write the lost-update race above in Kotlin and fix it three ways:
   `synchronized`, `AtomicInteger`, and coroutine `Mutex`. Then add a fourth: confinement with
   `Dispatchers.Default.limitedParallelism(1)`. Measure the speed of each.
2. **Deadlock lab.** Create a deadlock with two locks, capture a thread dump (`jstack` on the JVM,
   or an Android ANR trace), identify it, and fix it with lock ordering.
3. **Visibility lab.** Demonstrate the non-volatile flag problem on the JVM (it may need `-server`
   and a tight loop), then fix it with `@Volatile`.
4. **Binder diagram.** Draw (in your notes) how `startActivity()` travels from your app through
   Binder to `ActivityManagerService` and back, including the threads involved.
5. **Perfetto Binder hunt.** Record a trace of your app's startup and list every Binder
   transaction on the main thread longer than 1 ms.

---

## Resources (with what you'll learn there)

### Books
- **Operating Systems: Three Easy Pieces** (Remzi & Andrea Arpaci-Dusseau), **free online**: https://pages.cs.wisc.edu/~remzi/OSTEP/
  - Virtualization (processes, scheduling, virtual memory, paging), concurrency (threads, locks,
    condition variables, semaphores, deadlock), and persistence. **The best free OS book. Read the
    concurrency part fully.**
- **Java Concurrency in Practice** (Brian Goetz et al.)
  - The JMM, visibility, safe publication, thread confinement, locks, and atomics. Still the
    definitive JVM concurrency book.
- **Kotlin Coroutines: Deep Dive** (Marcin Moskała)
  - How coroutines work internally (continuations, dispatchers), synchronization (Mutex,
    Semaphore, confinement), and testing.
- **Android Internals** (Jonathan Levin)
  - Deep dive into Android's OS layers: init, zygote, Binder, system_server.

### Official documentation
- **Processes and threads overview (Android)**: https://developer.android.com/guide/components/processes-and-threads
  - App processes, the main thread, worker threads, and thread-safe methods.
- **Processes and app lifecycle**: https://developer.android.com/guide/components/activities/process-lifecycle
  - Process importance hierarchy and when processes are killed.
- **Binder / AIDL**: https://developer.android.com/develop/background-work/services/aidl and https://source.android.com/docs/core/architecture/hidl/binder-ipc
  - AIDL interfaces and Binder IPC architecture at the platform level.
- **TransactionTooLargeException**: https://developer.android.com/reference/android/os/TransactionTooLargeException
  - The buffer limit and common causes.
- **Support 16 KB page sizes**: https://developer.android.com/guide/practices/page-sizes
  - What changes for native code, how to check alignment, and the Play requirement.
- **Shared mutable state and concurrency (Kotlin)**: https://kotlinlang.org/docs/shared-mutable-state-and-concurrency.html
  - The counter race in coroutines and fixes: atomics, thread confinement, Mutex, actors.
- **Java Memory Model (JLS chapter 17)**: https://docs.oracle.com/javase/specs/jls/se21/html/jls-17.html
  - The formal happens-before rules (dense, but it's the source).

### Articles and talks (search by exact title)
- **"Android Binder: Android Interprocess Communication"**, Thorsten Schreiber (paper, 2011)
  - A detailed explanation of Binder's design and kernel driver.
- **"Deep dive into Android's Zygote"** / **"Android app startup: from zygote to first frame"**,
  blog posts (e.g., Pierre-Yves Ricau's "Android Vitals" series)
  - What happens between tapping an icon and `Application.onCreate`.
- **"The Java Memory Model: the basics"** / **"JSR 133 (Java Memory Model) FAQ"**, Jeremy Manson &
  Brian Goetz
  - Accessible explanation of visibility, reordering and volatile.
- **"Concurrency is not Parallelism"**, Rob Pike (talk, 2012)
  - A clear distinction between structuring concurrent programs and executing in parallel. CSP and
    channels.
- **"Structured Concurrency"**, Roman Elizarov (Medium, 2018)
  - Why Kotlin coroutines adopted structured concurrency, and how it prevents leaks and lost
    errors.

---

## Checklist

- [ ] I can explain processes, threads, scheduling and virtual memory
- [ ] I reproduced and fixed a race and a deadlock
- [ ] I understand volatile and happens-before
- [ ] I can relate threads, event loops, actors and coroutines
- [ ] I can explain zygote, Binder and the LMK

## My notes

_Write your 5-line summary here after finishing the file._
