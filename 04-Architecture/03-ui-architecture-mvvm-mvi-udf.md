# UI Architecture: MVVM, MVI and Unidirectional Data Flow

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 01–02, Phase 1 coroutines/Flow, Phase 3 state

## Why it matters

The UI layer is where most Android bugs live:
- inconsistent state ("loading spinner and error at the same time"),
- lost input on rotation,
- snackbars shown twice,
- navigation firing again after process death,
- 1,000-line ViewModels.

A clear UI architecture prevents whole categories of these bugs. Every Android interview asks
about MVVM vs MVI and one-off events.

---

## 1. A short history: what each pattern solved

| Pattern | Idea | Problem it solved | Problem it left |
|---|---|---|---|
| **MVC** (Activity as controller) | Activity holds view + logic | nothing really: "Massive View Controller" | untestable, lifecycle-bound |
| **MVP** | Presenter with a `View` interface; the view is passive | testable logic (mock the view interface) | the presenter holds a view reference (leaks), manual lifecycle, many interface methods |
| **MVVM** | ViewModel exposes **observable state**; the view observes | no view reference, survives rotation (Jetpack ViewModel) | many independent observables → inconsistent combinations |
| **MVI** | single **immutable state**, **intents** in, a **reducer** produces new state | consistent state, predictable transitions, easy time-travel debugging | boilerplate, one-off events are awkward |

Modern Android ("MVVM with UDF", Google's recommended architecture) is really a **blend**: a
ViewModel exposing **one** `StateFlow<UiState>`, receiving events as function calls, with
reducer-like state updates. Purists would call it MVI-lite.

---

## 2. Unidirectional Data Flow (UDF)

```
          events (onBookClicked, onQueryChanged)
   ┌──────────────────────────────────────────────┐
   │                                              ▼
 ┌─┴──┐   state (UiState)    ┌───────────┐   calls   ┌────────────┐
 │ UI │ ◄─────────────────── │ ViewModel │ ────────► │ Repository │
 └────┘                      └───────────┘ ◄──────── └────────────┘
                                             Flow<data>
```

Rules:
1. **State flows down**: the UI renders whatever state it receives. No logic beyond display
   formatting.
2. **Events flow up**: the UI reports what happened (`onBookClicked`), not what to do
   (`setLoading(true)`).
3. **Single source of truth (SSOT)**: each piece of state has one owner. Screen state is owned by
   the ViewModel; app data by repositories/DB; ephemeral UI element state (scroll, focus, text
   field cursor) by the composable.
4. State is **immutable**: changes produce new objects (`copy`).

Benefits:
- the UI is a pure function of state (easy previews and screenshot tests),
- the ViewModel is testable without Android,
- bugs are reproducible: same state means same UI.

---

## 3. Designing UiState

### Option A: one data class with flags

```kotlin
data class DoctorsUiState(
    val query: String = "",
    val doctors: List<DoctorUi> = emptyList(),
    val isLoading: Boolean = false,
    val isRefreshing: Boolean = false,
    val error: UiText? = null,
)
```

✅ Easy to `copy`. Supports overlapping states (showing stale data while refreshing, an error
snackbar over content).
❌ Allows impossible combinations (`isLoading && error != null && doctors.isNotEmpty()`).

### Option B: sealed hierarchy

```kotlin
sealed interface DoctorsUiState {
    data object Loading : DoctorsUiState
    data class Content(val doctors: List<DoctorUi>, val isRefreshing: Boolean = false) : DoctorsUiState
    data object Empty : DoctorsUiState
    data class Error(val message: UiText) : DoctorsUiState
}
```

✅ Impossible states are unrepresentable, and `when` is exhaustive.
❌ Data that must survive across states (the search query, form input) gets awkward.

### Option C (usually best): hybrid

```kotlin
data class DoctorsUiState(
    val query: String = "",                          // persists across content states
    val content: ContentState = ContentState.Loading,
)
sealed interface ContentState {
    data object Loading : ContentState
    data class Loaded(val doctors: List<DoctorUi>) : ContentState
    data object Empty : ContentState
    data class Error(val message: UiText) : ContentState
}
```

Your `UiStateWrapper` (loading / error / empty / content with shimmer and `NoDataView`) is the UI
side of exactly this model.

### UiState rules
- **UI models, not domain/DTO models**: preformatted strings (`"Tomorrow, 10:30"`),
  `@Immutable`/stable types (Phase 3, stability), `ImmutableList` where needed.
- Use `UiText` (a sealed class of resource IDs and raw strings) so ViewModels don't need
  `Context` for strings:

  ```kotlin
  sealed interface UiText {
      data class Res(@StringRes val id: Int, val args: List<Any> = emptyList()) : UiText
      data class Raw(val value: String) : UiText
  }
  @Composable fun UiText.asString() = when (this) { is UiText.Res -> stringResource(id, *args.toTypedArray()); is UiText.Raw -> value }
  ```

- **Derived values** go in computed properties or the mapping step, not in duplicated fields that
  can get out of sync:

  ```kotlin
  val canSubmit: Boolean get() = name.isNotBlank() && phone.isValid && !isSubmitting
  ```

---

## 4. Producing state in the ViewModel

### Pattern 1: `MutableStateFlow` + `update`

```kotlin
@HiltViewModel
class DoctorsViewModel @Inject constructor(private val repo: DoctorRepository) : ViewModel() {
    private val _state = MutableStateFlow(DoctorsUiState())
    val state: StateFlow<DoctorsUiState> = _state.asStateFlow()

    fun onQueryChanged(q: String) = _state.update { it.copy(query = q) }   // atomic read-modify-write

    fun onRetry() = load()

    private fun load() = viewModelScope.launch {
        _state.update { it.copy(content = ContentState.Loading) }
        repo.doctors()
            .onSuccess { list -> _state.update { it.copy(content = if (list.isEmpty()) ContentState.Empty else ContentState.Loaded(list.map(::toUi))) } }
            .onFailure { e -> _state.update { it.copy(content = ContentState.Error(e.toUiText())) } }
    }
}
```

Always use `update { }` (atomic compare-and-set), never `_state.value = _state.value.copy(…)`,
which loses updates under concurrency.

### Pattern 2: declarative `combine` + `stateIn` (preferred for data-driven screens)

```kotlin
private val query = MutableStateFlow("")

val state: StateFlow<DoctorsUiState> = query
    .debounce(300)
    .flatMapLatest { q -> repo.observeDoctors(q).map<List<Doctor>, ContentState> { list ->
        if (list.isEmpty()) ContentState.Empty else ContentState.Loaded(list.map(::toUi))
    }.onStart { emit(ContentState.Loading) }
     .catch { emit(ContentState.Error(it.toUiText())) } }
    .combine(query) { content, q -> DoctorsUiState(query = q, content = content) }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), DoctorsUiState())
```

- State is **derived** from sources. Nothing gets out of sync, and repository changes (from DB
  observation) flow in automatically.
- `WhileSubscribed(5_000)` stops upstream work 5s after the UI stops collecting. That survives
  rotation without restarting, and stops work in the background.
- Note that keeping `query` in a separate flow and combining it means typing isn't delayed by the
  debounce.

### Pattern 3: explicit reducer (MVI-style)

```kotlin
sealed interface DoctorsIntent { data class Query(val q: String) : DoctorsIntent; data object Retry : DoctorsIntent }

fun onIntent(intent: DoctorsIntent) { when (intent) { … } }

// Pure reducer: (State, Result) -> State, unit-tested without coroutines
internal fun reduce(state: DoctorsUiState, result: DoctorsResult): DoctorsUiState = when (result) { … }
```

Use an explicit reducer when transitions are complex (booking, multi-step forms, chat). For simple
screens, it's boilerplate.

---

## 5. One-off events (effects): the great debate

Navigation after a successful save, a snackbar, a haptic, opening the dialer: these happen
**once**. Options:

### A. Channel (or SharedFlow) of effects

```kotlin
private val _effects = Channel<DoctorsEffect>(Channel.BUFFERED)
val effects = _effects.receiveAsFlow()

// UI
LaunchedEffect(Unit) {
    viewModel.effects.collect { effect -> when (effect) { is OpenDoctor -> onOpenDoctor(effect.id) } }
}
```

Risk: an effect sent while the UI isn't collecting (between `onStop` and `onStart`, or during
configuration change) can be **lost or delivered late**. Collecting with
`Dispatchers.Main.immediate` and lifecycle-aware collection reduces this, but it's not
guaranteed. `SharedFlow(replay = 0)` drops events with no collectors.

### B. Events as state (Google's official guidance)

```kotlin
data class SaveUiState(val isSaved: Boolean = false, val userMessage: UiText? = null)

// UI
LaunchedEffect(state.isSaved) { if (state.isSaved) onSaved() }
state.userMessage?.let { msg ->
    LaunchedEffect(msg) { snackbarHost.showSnackbar(msg.asString(context)); viewModel.onMessageShown() }
}
```

The UI **consumes** the event and tells the ViewModel (`onMessageShown()`), which clears it.
Nothing is ever lost, it survives process death if saved, and it's testable as plain state.
Manuel Vivo's article "ViewModel: One-off event antipatterns" argues for this.

### C. Callbacks / suspend results
For "do X then navigate", the UI can call a suspend function and navigate after it returns:
`scope.launch { if (viewModel.save()) onSaved() }`. Simple, but the work is tied to the
composition scope, so it's cancelled if the user leaves.

**Practical recommendation:** state for anything important (navigation after save, errors that
must be seen). A channel is acceptable for fire-and-forget UX (haptics, toasts), collected with
`collectWithLifecycle` on `Main.immediate`. Be consistent across the codebase.

---

## 6. ViewModel essentials

- **Scope:** survives configuration changes and is cleared when its owner (Activity,
  NavBackStackEntry) is finished or popped. `viewModelScope` (`SupervisorJob +
  Dispatchers.Main.immediate`) is cancelled in `onCleared()`.
- **Process death:** the ViewModel is gone. Keep **small, essential** state (IDs, user input,
  current step) in `SavedStateHandle`:

  ```kotlin
  val draftNote = savedStateHandle.getStateFlow("draft_note", "")
  fun onNoteChanged(t: String) { savedStateHandle["draft_note"] = t }
  ```

  Don't save big lists. Reload them from the repository.
- **Never hold** `Context`, `View`, `Activity`, `NavController` or composables in a ViewModel (leaks
  and testability). Use `UiText` and string resources resolved in the UI.
- **Don't start work in `init`** if it makes tests hard and causes duplicate loads. The
  `stateIn(WhileSubscribed)` pattern starts work lazily when the UI subscribes. (Starting in `init`
  is still common and acceptable; just be deliberate.)

---

## 7. Splitting large ViewModels

Your `CreateClinicViewModel` is about 1,000 lines. Options:

1. **Plain state-holder classes** owned by the ViewModel, each managing one section:

   ```kotlin
   class OperatingHoursState(private val scope: CoroutineScope) {
       private val _days = MutableStateFlow(defaultWeek())
       val days = _days.asStateFlow()
       fun toggle(day: DayOfWeek) = _days.update { … }
       fun validate(): List<ValidationError> = …
   }

   @HiltViewModel
   class CreateClinicViewModel @Inject constructor(…) : ViewModel() {
       val basicInfo = BasicInfoState()
       val hours = OperatingHoursState(viewModelScope)
       val services = ServicesState(repo, viewModelScope)

       val state = combine(basicInfo.state, hours.days, services.state) { b, h, s -> CreateClinicUiState(b, h, s) }
           .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), CreateClinicUiState())
   }
   ```

   Each holder is a plain class, **unit-testable alone**.
2. **Use cases** for business operations (validate the schedule, submit the clinic) shared between
   create and edit flows.
3. **Per-step ViewModels** for a wizard, with a shared flow ViewModel scoped to the nav graph only
   for the cross-step data (Phase 3, navigation).
4. **UI-only state in composable state holders** (`rememberXState()`): expanded sections, picker
   visibility. These don't need to live in the ViewModel.

---

## 8. Exposing state: StateFlow vs Compose State

| | `StateFlow` | Compose `mutableStateOf` in the ViewModel |
|---|---|---|
| Platform independence | pure Kotlin: works with KMP, tests, non-Compose UI | depends on the Compose runtime |
| Operators | `map`, `combine`, `debounce`, `stateIn`… | `derivedStateOf`, `snapshotFlow` |
| Collection | `collectAsStateWithLifecycle()` (stops in background) | read directly; no lifecycle awareness |
| Testing | Turbine / `first()` | read `.value` directly (simple) |

Google's samples mostly use `StateFlow` in ViewModels. `mutableStateOf` in ViewModels is also
officially fine and simpler for form-heavy screens. Pick one style per codebase. Always use
`collectAsStateWithLifecycle()` (not `collectAsState()`) on Android.

---

## 9. Testing the UI layer

```kotlin
@Test fun `empty result shows Empty state`() = runTest {
    val repo = FakeDoctorRepository(doctors = emptyList())
    val vm = DoctorsViewModel(repo)

    vm.state.test {                                     // Turbine
        assertEquals(ContentState.Loading, awaitItem().content)
        assertEquals(ContentState.Empty, awaitItem().content)
    }
}
```

- Use **fakes, not mocks**, for repositories (Phase 6).
- Set `Dispatchers.setMain(StandardTestDispatcher())` through a `MainDispatcherRule`.
- Test reducers as pure functions: no coroutines, extremely fast, exhaustive.
- Screens get UI tests and screenshot tests with fake state (no ViewModel needed if the screen
  takes `state` + lambdas: the **stateful/stateless split**).

```kotlin
@Composable fun DoctorsRoute(viewModel: DoctorsViewModel = hiltViewModel(), onOpen: (DoctorId) -> Unit) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    DoctorsScreen(state, onQueryChanged = viewModel::onQueryChanged, onOpen = onOpen, onRetry = viewModel::onRetry)
}
@Composable fun DoctorsScreen(state: DoctorsUiState, onQueryChanged: (String) -> Unit, …)   // previewable, testable
```

---

## Pitfalls

1. Several independent `StateFlow`s that the UI combines inconsistently. Prefer one UiState.
2. `_state.value = _state.value.copy()` instead of `update {}`.
3. Domain or DTO models in UiState. Unstable types cause recomposition and leak formatting into
   the UI.
4. Effects through `SharedFlow(replay=0)` lost while in the background.
5. Context, Activity or NavController inside ViewModels.
6. Big data in `SavedStateHandle` (TransactionTooLargeException).
7. `collectAsState()` instead of `collectAsStateWithLifecycle()`.
8. Business logic in composables.
9. God ViewModels with 20 responsibilities.

---

## Interview questions

1. Compare MVC, MVP, MVVM and MVI. What did each solve?
2. What is unidirectional data flow? What are its benefits?
3. Sealed UiState vs data class with flags: trade-offs?
4. How do you handle one-off events? What's wrong with SharedFlow for navigation?
5. Why `update {}` instead of setting `.value`?
6. What does `SharingStarted.WhileSubscribed(5000)` do, and why 5 seconds?
7. What survives process death? How do you handle it?
8. How would you split a 1,000-line ViewModel?
9. StateFlow vs Compose State in a ViewModel?
10. How do you test a ViewModel?

---

## Exercises

1. **Split CreateClinicViewModel** on a branch into state holders (basic info, hours, services,
   location). Write unit tests for each holder.
2. **Reducer.** Write a pure reducer for one screen (for example the add-allergy form) and test
   10 transitions.
3. **Event audit.** Find every one-off event mechanism in Pro and the patient app (channels,
   shared flows, callbacks). Document them, choose one policy, and migrate one screen.
4. **Process death test.** Use "Don't keep activities" and
   `adb shell am kill com.medicaprof.pro` while the app is in the background on a form. Make sure
   input survives with `SavedStateHandle`.
5. **Stateful/stateless split.** Make sure three screens have a `Route` (stateful) and a `Screen`
   (stateless) composable, with previews for every UiState variant.

---

## Resources (with what you'll learn there)

### Official documentation
- **Guide to app architecture**: https://developer.android.com/topic/architecture
  - Google's recommended layers, UDF and SSOT. The baseline every Android team is expected to know.
- **UI layer**: https://developer.android.com/topic/architecture/ui-layer
  - Defining UiState, UDF, exposing state with StateFlow, consuming it in Compose.
- **UI events**: https://developer.android.com/topic/architecture/ui-layer/events
  - The official position on one-off events: handle them as state, with examples for snackbars
    and navigation.
- **State holders and UI state**: https://developer.android.com/topic/architecture/ui-layer/stateholders
  - Business logic vs UI logic. ViewModels vs plain state-holder classes, and when to use each.
- **State production**: https://developer.android.com/topic/architecture/ui-layer/state-production
  - Producing state from one-shot and stream APIs, `stateIn`, `combine`, and which APIs to use for
    which input.
- **ViewModel overview**: https://developer.android.com/topic/libraries/architecture/viewmodel
  - Lifecycle, scoping, `SavedStateHandle`, factories, best practices.
- **Saved state module for ViewModel**: https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate
  - What to save, `getStateFlow`, size limits.
- **Architecture recommendations**: https://developer.android.com/topic/architecture/recommendations
  - A checklist of strongly-recommended practices (one UiState, `WhileSubscribed`, no Context in
    ViewModels).
- **Now in Android app**: https://github.com/android/nowinandroid
  - Production-quality UDF: UiState sealed hierarchies, `stateIn`, test fakes.

### Articles and talks (search by exact title)
- **"ViewModel: One-off event antipatterns"**, Manuel Vivo, *Android Developers* (Medium, 2022)
  - Why channels and SharedFlows for events can lose or duplicate them, and how to model events
    as state that the UI consumes.
- **"Things to know about Flow's shareIn and stateIn operators"**, Manuel Vivo, *Android
  Developers* (Medium)
  - `SharingStarted` strategies, `WhileSubscribed(5000)` explained, and pitfalls of creating flows
    in functions.
- **"A safer way to collect flows from Android UIs"**, Manuel Vivo (Medium)
  - `repeatOnLifecycle` and why `launchWhenStarted` was dangerous. The background for
    `collectAsStateWithLifecycle`.
- **"Managing UI state with MVI"**, Hannes Dorfmann (hannesdorfmann.com, "Reactive Apps with
  Model-View-Intent" series)
  - The classic MVI series: intents, reducers, state, and why single state removes bugs.
- **"Android Architecture: MVVM vs MVI"**, *ProAndroidDev* (Medium)
  - Side-by-side comparisons with code, plus trade-offs for real teams.
- **"Jetpack Compose: State holders and state hoisting"**, Android Developers talk (Google I/O 2022,
  "Architecting your Compose UI")
  - The stateful/stateless split, plain state holders, and where to keep each kind of state.

---

## Checklist

- [ ] I can explain the evolution MVC → MVI and UDF
- [ ] I designed a hybrid UiState with UiText
- [ ] I chose and applied a one-off events policy
- [ ] I split a large ViewModel into tested state holders
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
