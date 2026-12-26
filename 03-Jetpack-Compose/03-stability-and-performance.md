# Stability, Skipping and Compose Performance

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 01–02

## Why it matters

Compose is fast by default, **if** it can skip work. Unstable parameters, careless lambdas and
reading state in the wrong phase make whole screens recompose on every change. That's the #1 cause
of janky Compose lists and slow screens on mid-range phones (common in your users' markets).

---

## 1. Skipping: the core optimization

During recomposition, a composable can be **skipped** (its body not executed) if **all its
parameters are equal** to the previous call. Before strong skipping, that only worked when all
parameter types were **stable**.

```kotlin
@Composable
fun DoctorRow(doctor: Doctor, onClick: () -> Unit) { … }
```

If the parent recomposes but `doctor` and `onClick` are "the same", `DoctorRow` is skipped. The
question is: how does Compose decide "the same"?

---

## 2. Stability

A type is **stable** if Compose can trust that:
1. `equals` is consistent: the same two instances always compare the same way, and
2. if a public property changes, Compose will be **notified** (it's snapshot state), or properties
   never change.

| Type | Stable? |
|---|---|
| primitives, `String`, function types (lambdas) | ✅ |
| `MutableState<T>`, `State<T>` | ✅ (changes are tracked) |
| data class with only `val`s of stable types | ✅ (inferred) |
| class with a `var` property (not State) | ❌ unstable |
| `List<T>`, `Set<T>`, `Map<K,V>` (interfaces) | ❌ unstable: could be mutable implementations |
| `kotlinx.collections.immutable` `ImmutableList` / `PersistentList` | ✅ |
| classes from **another module** not compiled with the Compose compiler (e.g. a pure Kotlin domain module, `java.time.LocalDate`) | ❌ by default (stability unknown) |
| interfaces / abstract classes | ❌ unknown (unless annotated) |

### Annotations

- `@Immutable`: "all public properties are `val`s and will never change after construction" (a
  **promise**, not checked).
- `@Stable`: "changes to public properties are observable by Compose (State), and equals is
  consistent". Used for state holder classes like `LazyListState`.

Lying with these annotations causes **stale UI** (Compose skips when it shouldn't).

### Stability configuration file

You can declare external classes stable without touching them (Compose compiler 1.5.5+):

```
// compose_compiler_config.conf
java.time.LocalDate
java.time.LocalTime
com.medicaprof.domain.model.*
kotlin.collections.List
```

```kotlin
composeCompiler {
    stabilityConfigurationFiles.add(rootProject.layout.projectDirectory.file("compose_compiler_config.conf"))
}
```

Marking `kotlin.collections.List` stable is a common team choice. It's correct **if** your code
never mutates lists passed to UI.

---

## 3. Strong skipping mode (default since Kotlin 2.0.20)

Strong skipping changed the rules:
1. Composables with **unstable parameters can also be skipped**. Unstable params are compared by
   **instance equality (`===`)**, stable ones by `equals`.
2. **Lambdas are automatically remembered** based on their captured values. That fixes the old
   "new lambda each recomposition" problem (unstable captures are compared by instance).

So with strong skipping:
- `List<Doctor>` parameters skip if it's the **same list instance**. A ViewModel emitting a new
  list (even with equal content) causes recomposition, which is usually what you want.
- Stability still matters for **`equals`-based skipping**. An `ImmutableList` that's `equals` to the
  old one skips even when it's a new instance.

To opt a specific composable out: `@NonSkippableComposable`. To opt out of lambda memoization:
`@DontMemoize`.

**Check your Kotlin version:** both your apps are on Kotlin 2.x, so strong skipping is on. Many
older articles (before 2024) are partly outdated because of this.

---

## 4. Compiler reports and metrics

Generate them to *see* stability:

```kotlin
// module build.gradle.kts
composeCompiler {
    reportsDestination = layout.buildDirectory.dir("compose_compiler")
    metricsDestination = layout.buildDirectory.dir("compose_compiler")
}
```

Build release, then look in `build/compose_compiler/`:
- `*-classes.txt`: each class's stability (`stable class Doctor` / `unstable class …` with the
  reason: `unstable val clinics: List<Clinic>`).
- `*-composables.txt`: each composable with `restartable skippable` flags and per-parameter
  stability:
  ```
  restartable skippable scheme("[androidx.compose.ui.UiComposable]") fun DoctorRow(
    stable doctor: Doctor
    stable onClick: Function0<Unit>
  )
  ```
- `*-composables.csv`, `*-module.json`: aggregate numbers (skippable vs restartable counts).

**Goal:** every composable that recomposes frequently is `skippable`.

---

## 5. Lambdas and method references

With strong skipping, lambdas are remembered automatically. You still need care:

```kotlin
// Captures `viewModel` (stable-ish instance) → memoized, fine
DoctorRow(doctor, onClick = { viewModel.onDoctorClick(doctor.id) })

// Method reference: also fine with strong skipping
DoctorRow(doctor, onClick = viewModel::onDoctorClick)   // then DoctorRow needs (String) -> Unit
```

Without strong skipping (old projects), lambdas capturing unstable values were new objects on every
recomposition, which broke skipping. That's why older code wraps lambdas in `remember`.

---

## 6. Lazy lists performance

```kotlin
LazyColumn {
    items(
        items = doctors,
        key = { it.id },                     // identity: state + animations follow the item
        contentType = { it.type },           // reuse compositions between items of the same type
    ) { doctor ->
        DoctorRow(doctor, onClick = { onDoctorClick(doctor.id) })
    }
}
```

1. **Always provide `key`.** It makes item state, `animateItem()` and scroll position correct and
   efficient.
2. **`contentType`** for heterogeneous lists (headers, banners, rows). Compose reuses compositions
   only between items of the same type.
3. **Don't nest same-direction scrollables** (a `LazyColumn` inside `Column(verticalScroll)` crashes
   with infinite height). Use one `LazyColumn` with different item types.
4. **Avoid heavy work in item composables.** Precompute formatted strings and sorting in the
   ViewModel.
5. **Images:** use Coil's `AsyncImage` with a fixed size so decoding matches the display size.
6. **Prefetch** is automatic. Lazy layouts compose upcoming items between frames.
7. `Modifier.animateItem()` (Compose 1.7+) gives cheap item placement animations, and it needs keys.

---

## 7. Other performance techniques

### Defer reads (file 01)
Use lambda modifiers: `offset { }`, `graphicsLayer { }`, `drawBehind { }`, `layout { }`.

### Avoid backwards writes
Never write state that was read earlier in the same composition.

### `remember` expensive computations
```kotlin
val grouped = remember(appointments) { appointments.groupBy { it.date } }
```
Better still, do it in the ViewModel.

### Use `Modifier.Node`-based modifiers
`composed { }` modifiers allocate and compose on every use. The modern `Modifier.Node` API (file 04)
is much cheaper.

### Avoid unnecessary `SubcomposeLayout` / `BoxWithConstraints`
They compose content during layout, which costs more. Use them only when content truly depends on
constraints.

### Baseline Profiles
Compose is a library, not part of the OS, so its code is **JIT-compiled** on first runs, which makes
the first scrolls janky. **Baseline Profiles** tell ART to AOT-compile your critical paths
(startup, main lists). Google measured ~30% faster first-frame times. Phase 7 shows how to generate
them with Macrobenchmark.

### Measure in release
Debug builds are much slower: no R8, interpreted code, Live Literals and debug inspection enabled.
**Never judge Compose performance in debug.**

---

## 8. Diagnosing recomposition problems: workflow

1. Reproduce in a **release-like build** (minified, with a baseline profile).
2. Layout Inspector with **recomposition counts** (and skip counts) to find hot nodes.
3. Compiler reports: are the hot composables skippable? Which parameters are unstable?
4. Fix:
   - stabilize types (immutable collections, `@Immutable`, the stability config file),
   - narrow scopes (extract composables, pass lambdas),
   - defer reads.
5. Verify with **Macrobenchmark** (`FrameTimingMetric`) and a **Perfetto** trace. Compose adds
   trace sections when composition tracing is enabled (`androidx.compose.runtime:runtime-tracing`).

---

## Pitfalls

1. Judging performance in debug builds.
2. `List` params in a domain module without Compose → unstable (and with strong skipping, compared
   by instance).
3. `@Immutable` on classes that actually mutate → stale UI.
4. Missing `key`/`contentType` in lazy lists.
5. Reading scroll or animation values in composition.
6. Overusing `BoxWithConstraints`/`SubcomposeLayout`.
7. No baseline profile, so first-run jank.
8. Following pre-2024 advice blindly (strong skipping changed things).

---

## Interview questions

1. What does "skippable" mean? How does Compose decide to skip?
2. What makes a type stable? Why is `List<T>` unstable?
3. `@Immutable` vs `@Stable`? What happens if you lie?
4. What changed with strong skipping mode?
5. How do you generate and read Compose compiler reports?
6. Why do lazy lists need `key` and `contentType`?
7. Why do Baseline Profiles matter especially for Compose?
8. What's your workflow to fix a janky Compose screen?
9. Why shouldn't you measure performance in debug builds?

---

## Exercises

1. **Reports.** Generate compiler reports for `newdesign` and one app module. List all unstable
   classes and non-skippable composables. Fix the top 5 with immutable collections, a stability
   config file, or annotations.
2. **Before/after.** Pick the doctors list or home screen. Measure recomposition counts, apply the
   fixes, and measure again.
3. **Lazy list audit.** grep `items(` in both apps and add missing `key`/`contentType`.
4. **Strong skipping experiment.** In a scratch module, disable strong skipping (compiler option),
   compare compiler reports and recomposition counts for a screen with lambdas and List params,
   then re-enable it.
5. **Phase deferral.** Find any `offset(x = …dp)` or `alpha(animatedValue)` that reads animated
   state in composition, and convert it to a lambda or `graphicsLayer` version.

---

## Resources (with what you'll learn there)

### Official documentation
- **Compose performance overview / best practices**: https://developer.android.com/develop/ui/compose/performance/bestpractices
  - `remember` expensive work, lazy keys, `derivedStateOf`, deferring reads, avoiding backwards
    writes.
  - Each with code examples.
- **Stability in Compose**: https://developer.android.com/develop/ui/compose/performance/stability
  - Stable vs unstable types and how the compiler infers stability.
  - Fixing stability issues, with examples for collections and external modules.
- **Diagnose stability issues**: https://developer.android.com/develop/ui/compose/performance/stability/diagnose
  - Layout Inspector recomposition counts.
  - Generating and reading compiler reports field by field.
- **Strong skipping mode**: https://developer.android.com/develop/ui/compose/performance/stability/strongskipping
  - Exactly how instance equality is used for unstable params.
  - Lambda memoization, and the opt-out annotations.
- **Stability configuration file**: https://developer.android.com/develop/ui/compose/performance/stability/fix#configuration-file
  - The syntax (wildcards, packages) and when marking external classes stable is safe.
- **Baseline Profiles**: https://developer.android.com/topic/performance/baselineprofiles/overview
  - How profiles improve startup and Compose rendering.
  - Generating them with the Baseline Profile Gradle plugin.
- **Lists and grids**: https://developer.android.com/develop/ui/compose/lists
  - Keys, contentType, item animations, nested scrolling rules.
- **Compose compiler Gradle plugin options**: https://developer.android.com/develop/ui/compose/compiler
  - `reportsDestination`, `metricsDestination`, `stabilityConfigurationFiles`, feature flags.

### Articles and talks (search by exact title)
- **"Jetpack Compose Stability Explained"**, Ben Trengrove, *Android Developers* (Medium)
  - The definitive article on stability: inference rules, reports, fixes with `@Immutable`, and
    immutable collections.
- **"Composable metrics"**, Chris Banes (chrisbanes.me)
  - How to enable and interpret compiler metrics, and what "restartable", "skippable" and
    "readonly" mean.
- **"New ways of optimizing stability in Jetpack Compose"**, Ben Trengrove, *Android Developers*
  (Medium)
  - Strong skipping, the stability config file, and how they reduce the need for annotations.
- **"Performance best practices for Jetpack Compose"**, Google I/O 2022 talk
  - A live walkthrough of the techniques above, with before/after traces.
- **"More performance tips for Jetpack Compose"**, Android Dev Summit 2022 talk
  - Deferring reads, lazy layouts, and Baseline Profiles in practice.
- **"Why should you always test Compose performance in release?"**, Ben Trengrove, *Android
  Developers* (Medium)
  - Concrete numbers on debug vs release differences and why debug misleads.

---

## Checklist

- [ ] I generated and read compiler reports for my modules
- [ ] I fixed unstable classes and measured the improvement
- [ ] I added keys/contentType to lazy lists
- [ ] I understand strong skipping and its effect on older advice
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
