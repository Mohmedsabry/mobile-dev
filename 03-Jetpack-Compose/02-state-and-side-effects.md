# State Management and Side Effects

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** file 01

## Why it matters

Wrong state ownership causes:
- screens that reset unexpectedly,
- duplicate network calls,
- events that fire twice or never,
- `LaunchedEffect`s that restart on every recomposition,
- callbacks that use stale values.

The side-effect APIs are where the most subtle Compose bugs live.

---

## 1. Kinds of state

| Kind | Example | Owner |
|---|---|---|
| **UI element state** | text field text, scroll position, expanded flag, sheet visibility | the composable (`remember`/`rememberSaveable`) or a plain state holder class |
| **Screen UI state** | loaded doctor, loading/error, form values to submit | `ViewModel` |
| **App/business data** | user profile, appointments | repository / data layer |

**Rule:** put state at the **lowest common owner** of everything that reads and writes it, and no
lower. That's *state hoisting*.

---

## 2. State hoisting

A **stateless** composable receives state and emits events. A **stateful** one owns state.

```kotlin
// Stateless: reusable, testable, previewable
@Composable
fun SearchField(query: String, onQueryChange: (String) -> Unit, modifier: Modifier = Modifier) {
    OutlinedTextField(value = query, onValueChange = onQueryChange, modifier = modifier)
}

// Stateful wrapper (optional convenience)
@Composable
fun SearchField(modifier: Modifier = Modifier) {
    var query by rememberSaveable { mutableStateOf("") }
    SearchField(query, { query = it }, modifier)
}
```

The pattern is `value: T` + `onValueChange: (T) -> Unit`. That's **unidirectional data flow** at
the component level: state goes down, events go up.

### Plain state holder classes

When UI logic gets complex (many related UI states), group it in a class, the way Compose does with
`LazyListState`, `ScrollState`, `DrawerState`:

```kotlin
@Stable
class BookingSheetState(
    initialStep: Step = Step.SelectSlot,
    private val scope: CoroutineScope,
    val sheet: SheetState,
) {
    var step by mutableStateOf(initialStep); private set
    fun next() { step = step.next() }
    fun close() = scope.launch { sheet.hide() }
}

@Composable
fun rememberBookingSheetState(): BookingSheetState {
    val scope = rememberCoroutineScope()
    val sheet = rememberModalBottomSheetState()
    return remember(scope, sheet) { BookingSheetState(scope = scope, sheet = sheet) }
}
```

Use a ViewModel for screen state that comes from business logic and must survive configuration
changes. Use plain state holders for UI logic. Google's architecture guide uses exactly this split.

---

## 3. `remember` family

| API | Survives recomposition | Rotation | Process death | Use |
|---|---|---|---|---|
| `remember { }` | ✅ | ❌ | ❌ | cached objects, UI state you can lose |
| `remember(key) { }` | recomputed when key changes | ❌ | ❌ | derived expensive objects |
| `rememberSaveable { }` | ✅ | ✅ | ✅ | user input, selection, UI flags |
| ViewModel state | ✅ | ✅ | ❌ (✅ with SavedStateHandle) | screen state |

```kotlin
val formatter = remember(locale) { DateTimeFormatter.ofPattern("d MMM", locale) }
val sorted = remember(appointments) { appointments.sortedBy { it.time } }   // recomputed only when input changes
```

`mutableIntStateOf`, `mutableFloatStateOf`, `mutableLongStateOf` avoid boxing for primitives.
Prefer them.

---

## 4. Derived state

### `derivedStateOf`: when inputs change more often than the output

```kotlin
val listState = rememberLazyListState()
val showScrollToTop by remember {
    derivedStateOf { listState.firstVisibleItemIndex > 3 }
}
```

`firstVisibleItemIndex` changes constantly while scrolling, but `showScrollToTop` only flips
between true and false. `derivedStateOf` recomposes readers **only when the result changes**.

**Don't** use `derivedStateOf` when the output changes as often as the input. It adds overhead for
nothing:

```kotlin
val fullName by remember { derivedStateOf { "$first $last" } }  // ❌ pointless: changes every time
val fullName = "$first $last"                                    // ✅
```

Also: `derivedStateOf` must read **State objects** to track changes. If it reads plain parameters,
wrap it in `remember(param)` so it's recreated when they change.

### `snapshotFlow`: from Compose state to Flow

```kotlin
LaunchedEffect(listState) {
    snapshotFlow { listState.firstVisibleItemIndex }
        .map { it > 0 }
        .distinctUntilChanged()
        .collect { scrolled -> analytics.logScrolled(scrolled) }
}
```

### `produceState`: from non-Compose sources to State

```kotlin
@Composable
fun rememberOnlineState(connectivity: ConnectivityManager): State<Boolean> =
    produceState(initialValue = true, connectivity) {
        connectivity.observeOnline().collect { value = it }
    }
```

---

## 5. Side effects

A **side effect** is anything that escapes the composable's scope: network, database, analytics,
navigation, showing a snackbar, registering listeners. Composables can rerun any number of times,
so side effects must go through effect APIs that control **when** they run.

### `LaunchedEffect(keys) { }`

It launches a coroutine when it **enters** the composition. It's **cancelled and restarted when
any key changes**, and cancelled when it leaves the composition.

```kotlin
LaunchedEffect(doctorId) {          // reload when the doctor changes
    viewModel.load(doctorId)
}

LaunchedEffect(Unit) { … }          // runs once per entering the composition
```

**Key mistakes:**
- `LaunchedEffect(Unit)` but the body uses a parameter that changes later. The effect keeps the
  old value. Add it as a key, or use `rememberUpdatedState`.
- A key that changes on every recomposition (`LaunchedEffect(state)` where `state` is a new object
  each time) restarts the effect constantly.
- `LaunchedEffect(true)` is the same as `Unit`. It's fine, but `Unit` reads more clearly.

### `rememberUpdatedState`: capture the latest value without restarting

```kotlin
@Composable
fun SplashTimeout(onTimeout: () -> Unit) {
    val currentOnTimeout by rememberUpdatedState(onTimeout)
    LaunchedEffect(Unit) {
        delay(3_000)
        currentOnTimeout()          // calls the LATEST lambda, not the one from the first composition
    }
}
```

Use it for long-running effects that call a callback which may change.

### `DisposableEffect(keys) { … onDispose { } }`

For effects that need **cleanup**: registering listeners, observers, callbacks.

```kotlin
@Composable
fun LifecycleLogger(onEvent: (Lifecycle.Event) -> Unit) {
    val lifecycleOwner = LocalLifecycleOwner.current
    val currentOnEvent by rememberUpdatedState(onEvent)
    DisposableEffect(lifecycleOwner) {
        val observer = LifecycleEventObserver { _, event -> currentOnEvent(event) }
        lifecycleOwner.lifecycle.addObserver(observer)
        onDispose { lifecycleOwner.lifecycle.removeObserver(observer) }
    }
}
```

`onDispose` is mandatory, and the compiler enforces it.

### `SideEffect { }`

It runs **after every successful recomposition**. Use it to publish Compose state to non-Compose
code (for example, updating an analytics user property or a system bar color controller):

```kotlin
SideEffect { analytics.setUserProperty("theme", if (dark) "dark" else "light") }
```

### `rememberCoroutineScope()`

A scope tied to the composition, for launching coroutines **from event callbacks** (not during
composition):

```kotlin
val scope = rememberCoroutineScope()
Button(onClick = { scope.launch { sheetState.hide() } }) { Text("Close") }
```

| Need | API |
|---|---|
| Run suspend work when a key changes / on enter | `LaunchedEffect` |
| Register + unregister something | `DisposableEffect` |
| Launch from a click handler | `rememberCoroutineScope` |
| Use the latest callback in a long effect | `rememberUpdatedState` |
| Sync Compose state out after recomposition | `SideEffect` |
| Turn a Flow/callback into State | `produceState` / `collectAsStateWithLifecycle` |
| Turn State into a Flow | `snapshotFlow` |

---

## 6. ViewModel ↔ UI: collecting state

```kotlin
@Composable
fun DoctorRoute(viewModel: DoctorViewModel = hiltViewModel()) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    DoctorScreen(state = state, onEvent = viewModel::onEvent)    // stateless screen
}
```

- **Route/Screen split:** the *route* knows the ViewModel; the *screen* is stateless (previews,
  tests, screenshot tests). Your `ProScreenPreviews` setup depends on this.
- `collectAsStateWithLifecycle` stops collecting below STARTED (Phase 1, file 09).
- **Don't pass the ViewModel down** into child composables. Pass state and lambdas.

---

## 7. One-time events (navigation, snackbars, toasts)

This is a famous debate. Options (see Phase 1, file 09):

**A. Events as state (Google's recommendation):**
```kotlin
data class UiState(val navigateToBooking: String? = null, …)

LaunchedEffect(state.navigateToBooking) {
    state.navigateToBooking?.let { id ->
        onNavigateToBooking(id)
        viewModel.onNavigationHandled()      // consume
    }
}
```
It survives configuration changes and is testable, but you must remember to consume. Your patient
app does this (`navigationEvent` + `onNavigationHandled`).

**B. Channel + collect on `Main.immediate`:**
```kotlin
private val _events = Channel<Event>(Channel.BUFFERED)
val events = _events.receiveAsFlow()

// UI
val lifecycleOwner = LocalLifecycleOwner.current
LaunchedEffect(lifecycleOwner) {
    lifecycleOwner.repeatOnLifecycle(Lifecycle.State.STARTED) {
        withContext(Dispatchers.Main.immediate) {
            viewModel.events.collect { handle(it) }
        }
    }
}
```
Simpler, but there's a narrow window where an event can be lost, and only one collector receives
it.

**C. Callbacks for UI-initiated actions:** if the *user* clicked and nothing async is involved,
just navigate in the click handler. No event needed.

Pick one approach per project and document it.

---

## 8. Common state bugs and their fixes

| Bug | Cause | Fix |
|---|---|---|
| Text field cursor jumps / lags | the text field's state is updated asynchronously (from a Flow through the ViewModel) | keep text field state synchronous: `TextFieldState` / `rememberTextFieldState`, or update a `mutableStateOf` in the ViewModel synchronously |
| Effect never re-runs with a new ID | missing key | add the ID as a key |
| Effect restarts constantly | unstable key (a new object each time) | key on a stable ID |
| Callback uses an old value | captured in `LaunchedEffect(Unit)` | `rememberUpdatedState` |
| State lost on rotation | `remember` instead of `rememberSaveable` | `rememberSaveable` / ViewModel |
| Duplicate loads on rotation | loading in `LaunchedEffect(Unit)` in the screen | load in ViewModel `init` or on a key change, with a `stateIn` cache |
| Infinite recomposition | writing state during composition | move writes to effects or callbacks |

---

## Pitfalls

1. Hoisting too high (everything in the ViewModel, including UI flags) or too low (state that
   siblings need, kept locally).
2. Passing ViewModels down the tree.
3. `derivedStateOf` for values that change as often as their inputs.
4. Missing or unstable `LaunchedEffect` keys.
5. Long effects calling stale lambdas.
6. `DisposableEffect` used without real cleanup. Use `LaunchedEffect` if nothing needs disposing.
7. Async updates to text field state.
8. Triggering loads from the UI instead of the ViewModel.

---

## Interview questions

1. What is state hoisting? Where should state live?
2. Stateful vs stateless composables: why prefer stateless?
3. `remember` vs `rememberSaveable` vs ViewModel?
4. When should you use `derivedStateOf`? When is it wasteful?
5. Explain `LaunchedEffect` keys. What goes wrong with `LaunchedEffect(Unit)`?
6. What does `rememberUpdatedState` solve?
7. `DisposableEffect` vs `LaunchedEffect` vs `SideEffect`?
8. How do you handle one-time events? Compare approaches.
9. Why should text field state be updated synchronously?
10. `snapshotFlow` vs `produceState`?

---

## Exercises

1. **Route/Screen split.** Pick 3 screens in your apps where the screen composable takes a
   ViewModel. Split them into Route + stateless Screen. Add previews.
2. **State holder.** Extract the booking or Add Event sheet UI logic into a `@Stable` state holder
   class with `rememberXState()`. Unit test the class.
3. **Effect audit.** grep `LaunchedEffect(Unit)` and `LaunchedEffect(true)` in both apps. For each,
   check captured values and keys, and fix the stale ones.
4. **derivedStateOf.** Implement a "scroll to top" FAB that appears after item 3. Verify with
   recomposition counts that the screen doesn't recompose on every scroll pixel.
5. **Text field lag.** Reproduce the cursor-jump bug with an async (debounced Flow) text update,
   then fix it.

---

## Resources (with what you'll learn there)

### Official documentation
- **State and Jetpack Compose**: https://developer.android.com/develop/ui/compose/state
  - `remember`, `rememberSaveable`, state hoisting.
  - Stateful vs stateless.
  - Supported state types (Flow, LiveData, RxJava converters).
- **Where to hoist state**: https://developer.android.com/develop/ui/compose/state-hoisting
  - Decision rules for UI element state vs screen state.
  - Plain state holders vs ViewModel, with examples.
- **State holders and UI state**: https://developer.android.com/topic/architecture/ui-layer/stateholders
  - Business logic vs UI logic, and which holder is responsible for each.
- **Side-effects in Compose**: https://developer.android.com/develop/ui/compose/side-effects
  - Every effect API with examples: LaunchedEffect, rememberCoroutineScope, rememberUpdatedState,
    DisposableEffect, SideEffect, produceState, derivedStateOf, snapshotFlow.
  - Rules for keys.
- **UI events**: https://developer.android.com/topic/architecture/ui-layer/events
  - Google's position on ViewModel events: handle them as state and consume them.
  - Examples of navigation and snackbars.
- **State in text fields (TextFieldState)**: https://developer.android.com/develop/ui/compose/text/user-input
  - The new state-based `TextField` APIs and why synchronous state matters.

### Articles and talks (search by exact title)
- **"ViewModel: One-off event antipatterns"**, Manuel Vivo, *Android Developers* (Medium)
  - Why Channels and SharedFlow for events can lose events.
  - The argument for modeling events as state.
  - Code for the consume pattern.
- **"Effective state management for TextField in Compose"**, Alejandra Stamato, *Android
  Developers* (Medium)
  - The cursor-jump bug explained, with the rule: synchronous state for text fields.
- **"Jetpack Compose — When should I use derivedStateOf?"**, Ben Trengrove, *Android Developers*
  (Medium)
  - Precise rules and counter-examples for `derivedStateOf`, with recomposition measurements.
- **"Consuming flows safely in Jetpack Compose"**, Manuel Vivo, *Android Developers* (Medium)
  - `collectAsStateWithLifecycle` vs `collectAsState`, and the resource savings.
- **"Side effects in Jetpack Compose"** posts on *ProAndroidDev* (Medium)
  - Many practical examples of each effect API and common mistakes.
- **"State holders and UI state"** talk, Android Dev Summit 2022 (Manuel Vivo)
  - How Google thinks about state ownership across layers, with live examples.

---

## Checklist

- [ ] I split 3 screens into Route + stateless Screen
- [ ] I built and tested a plain state holder
- [ ] I audited LaunchedEffect keys in my apps
- [ ] I can choose the right effect API for any case
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
