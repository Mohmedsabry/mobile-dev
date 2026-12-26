# The Compose Mental Model: Composition, Recomposition, Snapshots

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phases 1–2

## Why it matters

You've written a lot of Compose. But most Compose bugs and slow screens come from a **wrong mental
model**:
- thinking a composable is "called once",
- thinking state changes redraw "the screen",
- not knowing *where* recomposition starts and stops.

This file explains what the runtime actually does, so performance and correctness come from
understanding instead of trial and error.

---

## 1. Declarative UI: UI = f(state)

In the View system you **mutate** widgets (`textView.text = "…"`). In Compose you **describe** the
UI for the current state, and the runtime figures out what changed:

```kotlin
@Composable
fun Greeting(name: String) {
    Text("Hello, $name")    // a description, not a widget instance
}
```

When `name` changes, Compose **calls `Greeting` again** (recomposition) and updates only what
changed in the UI tree.

Consequences you must accept:
1. Composable functions can run **often**: every frame during an animation.
2. They can run **in any order** and (in the future) **in parallel**, so don't rely on order or
   shared mutable variables.
3. They can be **skipped** if their inputs didn't change.
4. Recomposition is **optimistic** and may be **cancelled** and restarted if state changes again
   mid-recomposition.
5. Therefore composables must be **fast, idempotent and free of side effects**. Side effects go in
   effect APIs (file 02).

---

## 2. The three phases of a frame

```
State change
   │
   ▼
1. COMPOSITION  — run @Composable functions → build/update the UI tree (what to show)
   │
   ▼
2. LAYOUT       — measure + place each node (where and how big)
   │
   ▼
3. DRAWING      — draw into the canvas (how it looks)
```

**The key insight:** a state read **in a given phase** only invalidates **that phase and
later ones**:

| Where you read state | What reruns when it changes |
|---|---|
| in a composable body | composition → layout → draw |
| inside `Modifier.layout {}`, `offset { }` (lambda), `Layout` measure policy | layout → draw |
| inside `drawBehind {}`, `Canvas {}`, `graphicsLayer {}` (lambda) | draw only |

```kotlin
// ❌ Reads scroll state in composition → recomposes every scroll frame
Box(Modifier.offset(y = scrollState.value.dp))

// ✅ Reads in the layout phase → no recomposition, only re-layout
Box(Modifier.offset { IntOffset(0, scrollState.value) })

// ✅ Even cheaper for visual-only changes: draw phase
Box(Modifier.graphicsLayer { translationY = scrollState.value.toFloat() })
```

This is the single most important performance technique in Compose: **defer state reads**.

---

## 3. What a `@Composable` function really is

The **Compose compiler plugin** rewrites every composable. Conceptually:

```kotlin
// You write
@Composable fun Greeting(name: String) { Text("Hello, $name") }

// Compiler generates (simplified)
fun Greeting(name: String, $composer: Composer, $changed: Int) {
    $composer.startRestartGroup(0x1234)            // a "group" with a unique key
    var $dirty = $changed
    if ($changed and 0b0110 == 0) {
        $dirty = $dirty or if ($composer.changed(name)) 0b0100 else 0b0010
    }
    if ($dirty and 0b0011 != 0b0010 || !$composer.skipping) {
        Text("Hello, $name", $composer, …)           // actual work
    } else {
        $composer.skipToGroupEnd()                    // SKIP: inputs unchanged
    }
    $composer.endRestartGroup()?.updateScope { c, _ -> Greeting(name, c, $changed or 1) }
}
```

Things to notice:
- **`$composer`** is passed implicitly everywhere. That's why you can only call composables from
  composables (they need the composer).
- **`$changed`** is a bitmask telling whether each parameter is known to be unchanged, changed, or
  needs comparing. Parents pass this information down.
- **Groups** mark regions in the composition data structure.
- **Restart groups** + `updateScope` make the function a **recomposition scope**: it can be rerun
  on its own when state it read changes.
- **Skipping:** if all parameters are unchanged (by `equals`) and **stable**, the body isn't
  executed. File 03 covers stability.

---

## 4. The slot table and positional memoization

Compose stores the composition in a **slot table**: a gap-buffer array recording groups, remembered
values and nodes, in execution order.

`remember { }` stores a value **in the slot table at the current position**. On the next
composition, the same call at the same position gets the same value back. That's **positional
memoization**: identity comes from *where in the call tree* the call happens.

```kotlin
@Composable
fun Counter() {
    var count by remember { mutableIntStateOf(0) }   // slot at this position
    Button(onClick = { count++ }) { Text("$count") }
}
```

### Why position matters: conditionals and loops

```kotlin
if (showHeader) Header()
Counter()               // its position in the tree depends on whether Header was composed?
```

The compiler wraps `if` branches in their own groups, so `Counter` keeps its identity.
**Loops** are where identity breaks:

```kotlin
Column {
    for (doctor in doctors) {
        DoctorRow(doctor)     // identity = index in the loop
    }
}
```

If you insert a doctor at the top, every row's position shifts. Each `DoctorRow` gets the
**remembered state of the row that was previously at that index**: expanded flags, text field
contents and animations jump to the wrong row. Fix with `key`:

```kotlin
for (doctor in doctors) {
    key(doctor.id) { DoctorRow(doctor) }    // identity = doctor.id
}
// LazyColumn: items(doctors, key = { it.id }) { DoctorRow(it) }
```

### `movableContentOf`

Moving content to a *different place* in the tree (for example, from a Column to a Row on rotation)
normally destroys its state. `movableContentOf { }` lets content keep its state when it moves.

---

## 5. The snapshot system: how Compose knows what changed

`mutableStateOf()` creates a **snapshot state object**. The snapshot system is like an in-memory
transactional database (MVCC):

- **Reads are tracked.** While a composable runs, every state object it reads is recorded and linked
  to that recomposition scope.
- **Writes are tracked.** When state is written, the snapshot system notifies observers.
- The **Recomposer** gets the notification, marks the scopes that read that state as invalid, and
  schedules a recomposition **for the next frame** (via `Choreographer`).

```kotlin
@Composable
fun Profile(viewModel: ProfileVm) {
    val name = viewModel.name            // a State<String>: reading .value is tracked
    Column {
        Header()                         // didn't read `name`: not recomposed
        NameLabel(name.value)            // read here → THIS scope recomposes when name changes
    }
}
```

### Snapshots are isolated

```kotlin
val state = mutableStateOf(0)
val snapshot = Snapshot.takeMutableSnapshot()
snapshot.enter { state.value = 1; println(state.value) }   // 1 inside the snapshot
println(state.value)                                       // still 0 outside
snapshot.apply()                                           // now 1 everywhere (if no conflict)
```

Composition runs **inside a snapshot**. Writes during composition aren't visible to other threads
until applied. That's how Compose can (in principle) compose on several threads and discard work
safely.

### Writing state from background threads

Writing `mutableStateOf` from any thread is safe. The global snapshot applies the change and
schedules recomposition. But:
- multiple writes from different threads can **conflict**. Use `MutableStateFlow.update` in
  ViewModels instead of raw state for shared data,
- **never write state during composition** that was already read in the same composition
  ("backwards write"). It causes infinite recomposition loops.

### Batching

Several state writes in the same frame produce **one** recomposition. Writes are batched until the
next frame.

---

## 6. Recomposition scopes: what actually reruns

The **smallest recomposition scope** is the nearest **non-inline** composable function with a
restart group that read the state. Important consequence:

```kotlin
@Composable
fun Screen(state: ScreenState) {
    Column {                              // Column is an INLINE function → no own scope
        Text(state.title)
        Text(state.counter.toString())    // reading state.counter here invalidates Screen's scope
    }
}
```

`Column`, `Row`, `Box` are **inline**, so they don't create their own recomposition scope. A state
read inside them invalidates the **enclosing** composable. To narrow the scope, extract a separate
composable that reads the state:

```kotlin
@Composable fun CounterLabel(counter: () -> Int) { Text(counter().toString()) }  // reads via lambda
```

Passing a **lambda** (`counter: () -> Int`) instead of a value defers the read into the child's
scope. Only the child recomposes. This is the "lambda modifier / deferred read" idea applied to
parameters.

---

## 7. Lifecycle of a composable

```
enters the composition ──▶ recomposed 0..N times ──▶ leaves the composition
     (remember runs init;                              (remembered values forgotten;
      effects launch)                                   effects disposed/cancelled)
```

- `remember` values live **while the composable is in the composition** at that position.
- `RememberObserver` (implemented by effects) gets `onRemembered`/`onForgotten`/`onAbandoned`.
- Leaving composition: navigating away, an `if` becoming false, a lazy item scrolling off screen.
  So **lazy items lose `remember` state when scrolled away**. Use `rememberSaveable` (which lazy
  lists keep per key) or hoist the state.

---

## 8. The Applier and node trees

Composition doesn't know about Android Views. It emits **nodes** through an **Applier**:
- **Compose UI:** `LayoutNode` tree → measured, placed and drawn into an `AndroidComposeView`
  (a single View in the View hierarchy).
- **Other appliers** exist: Compose for Desktop/iOS (Skia), Glance (widgets → RemoteViews), and
  even non-UI trees. The runtime is a general tree-management engine; Compose UI is one client.

---

## Pitfalls

1. Doing work or side effects in the composable body (network calls, logging, analytics).
2. Reading fast-changing state (scroll, animation) in composition instead of layout/draw lambdas.
3. Lists without keys (state jumps between rows).
4. Expecting `remember` state to survive lazy items scrolling away.
5. Writing state that was already read during the same composition (infinite loops).
6. Assuming `Column`/`Row`/`Box` isolate recomposition (they're inline).
7. Expecting composables to run once, or in order.

---

## Interview questions

1. What are the three phases of a Compose frame? How do state reads relate to them?
2. What does the Compose compiler do to a `@Composable` function? What are `$composer` and
   `$changed`?
3. What is positional memoization? Why do lists need keys?
4. How does Compose know which composables to recompose when state changes?
5. What's a recomposition scope? Why don't `Column`/`Row` create one?
6. How does passing a lambda instead of a value reduce recomposition?
7. What is a snapshot? Is writing Compose state from a background thread safe?
8. What happens to `remember`ed state when a lazy item scrolls off screen?
9. Why must composables be side-effect free?

---

## Exercises

1. **Recomposition counts.** Open MedicaProf Home in **Layout Inspector** with "Show recomposition
   counts" on. Interact for 30 seconds and screenshot the top 5 most recomposed nodes. Explain why
   each recomposes.
2. **Phase deferral.** Build a collapsing header driven by `LazyListState.firstVisibleItemScrollOffset`.
   Implement it three ways (composition read, `offset {}`, `graphicsLayer {}`). Compare
   recomposition counts.
3. **Key bug.** Make a list of rows with an expandable state (`remember`) without keys. Insert at
   the top and record the bug, then fix it with keys.
4. **Read generated code.** Decompile a small composable (Show Kotlin Bytecode → Decompile). Find
   `startRestartGroup`, `$changed`, `skipToGroupEnd` and `updateScope`.
5. **Snapshot playground.** In a unit test, use `Snapshot.takeMutableSnapshot()` to demonstrate
   isolation and `apply()`.

---

## Resources (with what you'll learn there)

### Official documentation
- **Thinking in Compose**: https://developer.android.com/develop/ui/compose/mental-model
  - The declarative paradigm.
  - The rules: composables can run in any order, in parallel, often, and can be skipped.
  - Recomposition is optimistic and can be cancelled.
- **Jetpack Compose phases**: https://developer.android.com/develop/ui/compose/phases
  - Composition, layout and draw, with diagrams.
  - Exactly which state reads invalidate which phase.
  - Examples of deferring reads with lambda modifiers.
- **Lifecycle of composables**: https://developer.android.com/develop/ui/compose/lifecycle
  - Entering and leaving composition, call-site identity.
  - Keys, `key()`, and skipping when inputs are stable.
- **Compose architecture layering**: https://developer.android.com/develop/ui/compose/layering
  - Runtime vs UI vs foundation vs material layers, and what each provides.
- **Compose runtime source (Composer, SlotTable, Snapshot)**: https://cs.android.com/androidx/platform/frameworks/support/+/androidx-main:compose/runtime/
  - `Composer.kt`, `SlotTable.kt` and `snapshots/Snapshot.kt`, for when you want the real
    implementation.

### Books
- ***Jetpack Compose Internals*** by Jorge Castillo (leanpub)
  - **The** deep dive: the compiler plugin transformations, the slot table, the Composer, the
    Recomposer, snapshots and appliers. Chapters map directly to sections 3–8.

### Articles and talks (search by exact title)
- **"Under the hood of Jetpack Compose" (part 2 of 2)**, Leland Richardson, *Android Developers*
  (Medium)
  - Written by a Compose author: how `$composer` is injected, the gap buffer slot table,
    positional memoization explained with diagrams.
- **"Introduction to the Compose Snapshot system"**, Zach Klippenstein (Medium / his blog)
  - The clearest explanation of snapshots: isolation, global snapshot, apply, conflicts and how
    Compose observes reads and writes.
- **"Compose: From first principles"**, Leland Richardson (blog)
  - Builds a mini Compose from scratch to explain why the runtime is designed this way.
- **"Deep dive into Jetpack Compose layouts"**, Google I/O 2022
  - Phases in practice, and how layout and drawing relate to composition.
- **"Jetpack Compose: Debugging recomposition"**, Ben Trengrove, *Android Developers* (Medium)
  - A practical walk-through using Layout Inspector recomposition counts and compiler reports to
    find unnecessary recompositions.
- **"What is "donut-hole skipping" in Jetpack Compose?"**, Vinay Gaba (jetpackcompose.app blog)
  - Recomposition scopes explained with the "donut hole" idea: why only part of a composable
    reruns.

---

## Checklist

- [ ] I can draw the three phases and explain deferred reads
- [ ] I read decompiled composable code and found groups and skipping
- [ ] I reproduced and fixed a missing-key bug
- [ ] I measured recomposition counts on a real screen
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
