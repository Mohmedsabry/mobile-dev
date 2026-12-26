# The Shared Presentation Layer: ViewModels, State Machines and SwiftUI

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01, 02 and 05, Phase 4 file 03 (MVVM/MVI/UDF), Phase 1 file 09 (Flow)

## Why it matters

After the data layer, the next big win is sharing **presentation logic**: screen state, loading and
error handling, form validation, pagination, and what happens when the user taps a button. This
logic is often 30–50% of a feature's code, and it's where Android and iOS behavior quietly drifts
apart ("on iOS the error disappears after retry, on Android it doesn't").

You can share it even if the **UI stays native** (Jetpack Compose + SwiftUI). This file covers the
options and the hard part: making Kotlin state feel natural in SwiftUI.

---

## 1. What "presentation logic" is

```
User intent (tap, text change) ──► Presenter / ViewModel ──► UiState (immutable) ──► UI renders
                                         │
                                         └─► one-off effects (navigate, show snackbar)
```

- **Shared:** `UiState`, intents/events, reducers, validation, calls to repositories, error mapping
  to UI messages (keys, not translated strings), pagination logic.
- **Not shared:** layout, animations, platform navigation APIs, string translation (unless you use
  Compose Multiplatform resources).

This is unidirectional data flow (Phase 4 file 03), written once.

---

## 2. Option 1: `androidx.lifecycle` ViewModel in common code

Jetpack `ViewModel`, `viewModelScope` and `SavedStateHandle` have multiplatform artifacts.

```kotlin
// commonMain
class AddPhoneViewModel(
    private val validatePhone: ValidatePhoneUseCase,
    private val repo: ProfileRepository,
) : ViewModel() {
    private val _state = MutableStateFlow(AddPhoneState())
    val state: StateFlow<AddPhoneState> = _state.asStateFlow()

    private val _effects = Channel<AddPhoneEffect>(Channel.BUFFERED)
    val effects: Flow<AddPhoneEffect> = _effects.receiveAsFlow()

    fun onPhoneChanged(value: String) = _state.update { it.copy(phone = value, error = null) }

    fun onSubmit() {
        val error = validatePhone(_state.value.phone, _state.value.country)
        if (error != null) { _state.update { it.copy(error = error) }; return }
        viewModelScope.launch {
            _state.update { it.copy(isSaving = true) }
            when (val r = repo.savePhone(_state.value.phone)) {
                is DataResult.Success -> _effects.send(AddPhoneEffect.GoToVerification)
                is DataResult.Failure -> _state.update { it.copy(isSaving = false, error = r.toPhoneError()) }
            }
        }
    }
}

data class AddPhoneState(
    val phone: String = "", val country: Country = Country.EG,
    val isSaving: Boolean = false, val error: PhoneError? = null,   // an enum/sealed key, translated by each UI
)
```

- **Android:** use it like any ViewModel (`koinViewModel()`, `hiltViewModel()` with a factory).
- **iOS:** you must **own the lifecycle yourself**. Create the ViewModel when the screen appears and
  call `clear()` when it goes away. Otherwise coroutines keep running (leaks).
- **Compose Multiplatform:** `viewModel { }` works on all targets, together with Navigation
  Compose (file 02).

---

## 3. Option 2: plain presenters and state machines

You don't need Jetpack ViewModel. A plain class with a `CoroutineScope` works everywhere and is
easy to test.

```kotlin
class AppointmentListPresenter(
    private val repo: AppointmentRepository,
    private val scope: CoroutineScope,           // the caller owns cancellation
) {
    val state: StateFlow<ListState> = repo.observeToday("c1")
        .map<List<Appointment>, ListState> { ListState.Content(it) }
        .catch { emit(ListState.Error) }
        .stateIn(scope, SharingStarted.WhileSubscribed(5_000), ListState.Loading)
}
```

**State machines** make complex flows (booking, payment, onboarding) explicit:

```kotlin
sealed interface BookingState {
    data object SelectingSlot : BookingState
    data class Confirming(val slot: Slot) : BookingState
    data class Paying(val slot: Slot, val amount: Money) : BookingState
    data class Done(val bookingId: String) : BookingState
    data class Failed(val reason: BookingError, val previous: BookingState) : BookingState
}

fun reduce(state: BookingState, event: BookingEvent): BookingState = when (state) {
    is BookingState.SelectingSlot -> if (event is BookingEvent.SlotChosen) BookingState.Confirming(event.slot) else state
    is BookingState.Confirming    -> when (event) { /* ... */ else -> state }
    // ... every state handles every event explicitly → easy to test every transition
    else -> state
}
```

- A **pure `reduce` function** is the easiest thing in the world to test in `commonTest`.
- Libraries: **FlowRedux** (state machines with Flow), **Orbit MVI**, **MVIKotlin** all support KMP.

---

## 4. Option 3: Molecule, Circuit and Decompose

| Library | Idea | Good for |
|---|---|---|
| **Molecule** (Cash App) | write presenters as `@Composable` functions that **return** state; the Compose **runtime** (not UI) tracks state | presenters with complex derived state; works with native SwiftUI too |
| **Circuit** (Slack) | Compose-first architecture: `Screen` + `Presenter` (Molecule-style) + `Ui`, with navigation | Compose Multiplatform apps |
| **Decompose** | lifecycle-aware components with their own navigation stack, independent of UI framework | shared navigation + logic with native or Compose UI on each platform |
| **Voyager**, **Navigation Compose (multiplatform)** | navigation for Compose Multiplatform | shared UI apps |

```kotlin
// Molecule: a presenter as a composable function
@Composable
fun profilePresenter(events: Flow<ProfileEvent>, repo: ProfileRepository): ProfileState {
    val profile by repo.observeProfile().collectAsState(initial = null)
    var editing by remember { mutableStateOf(false) }
    LaunchedEffect(Unit) { events.collect { if (it is ProfileEvent.Edit) editing = true } }
    return ProfileState(profile, editing)
}
// val state: StateFlow<ProfileState> = scope.launchMolecule(RecompositionMode.Immediate) { profilePresenter(events, repo) }
```

**Choosing:**
- Native UI on both platforms → Jetpack ViewModel or plain presenters (+ SKIE). Add Decompose if you
  want shared navigation.
- Compose Multiplatform UI → Jetpack ViewModel + Navigation Compose, or Circuit.
- Don't mix three architectures in one codebase. Pick one and write it down in an ADR.

---

## 5. Consuming shared state in SwiftUI

The core problem: SwiftUI wants **`@Observable` / `ObservableObject`** and `async` sequences. Kotlin
gives you `StateFlow`.

```swift
// A small Swift wrapper per screen (with SKIE, StateFlow is an AsyncSequence)
@MainActor
final class AddPhoneModel: ObservableObject {
    @Published private(set) var state: AddPhoneState
    private let vm: AddPhoneViewModel

    init(vm: AddPhoneViewModel) { self.vm = vm; self.state = vm.state.value }

    func observe() async {
        for await s in vm.state { state = s }                  // SKIE turns StateFlow into AsyncSequence
    }
    func observeEffects(router: Router) async {
        for await e in vm.effects { if e is AddPhoneEffect.GoToVerification { router.push(.verify) } }
    }
    deinit { vm.clear() }                                      // end viewModelScope (see note below)
}

struct AddPhoneView: View {
    @StateObject var model: AddPhoneModel
    var body: some View {
        Form { /* TextField bound to model.state.phone, calls vm.onPhoneChanged */ }
            .task { await model.observe() }                    // cancelled automatically when the view goes away
            .task { await model.observeEffects(router: router) }
    }
}
```

- **`.task { }`** ties the collection to the view's lifetime. SKIE propagates cancellation into
  Kotlin.
- **Lifecycle:** call `clear()` on a shared ViewModel when its screen is popped (or use a helper
  such as KMP-ObservableViewModel, which handles this and exposes the ViewModel as an
  `ObservableObject`). `deinit` timing can be surprising in SwiftUI, so test that `onCleared` runs.
- **Exhaustive state:** with SKIE, `switch onEnum(of: state)` over sealed interfaces gives Swift
  exhaustiveness checks.
- **Equality:** Kotlin `data class` `equals` makes SwiftUI updates efficient if you map state to
  `Equatable` Swift structs. Avoid publishing a new object on every emission when nothing changed
  (`StateFlow` already skips equal values).
- **Text input:** keep the text field's value in Swift for each keystroke, and send changes to
  Kotlin. Round-tripping every keystroke through a Flow can make the cursor jump.

---

## 6. Navigation and effects

- **Effects** (navigate, show a toast): a `Channel` + `receiveAsFlow()` delivers each effect once.
  Some teams prefer modeling effects as state (`pendingNavigation`) that the UI consumes and then
  clears. That survives process death and avoids lost events (Phase 4 file 03).
- **Navigation:**
  - Native navigation on each platform (Navigation Compose / `NavigationStack`), driven by shared
    **routes** (`sealed interface Route`) and shared deep link parsing (file 08). This is the most
    common setup with native UI.
  - Shared navigation with **Decompose** or Compose Multiplatform navigation, when the UI is shared
    or you want identical flows.
- **Process death** (Android) and app termination (iOS): save the minimal state with
  `SavedStateHandle` (multiplatform) or your own serializer (Phase 2 file 02).

---

## 7. Testing the presentation layer

```kotlin
@Test
fun invalidPhone_showsError_andDoesNotCallServer() = runTest {
    val repo = FakeProfileRepository()
    val vm = AddPhoneViewModel(ValidatePhoneUseCase(), repo)
    vm.onPhoneChanged("123")
    vm.onSubmit()
    assertEquals(PhoneError.TooShort, vm.state.value.error)
    assertEquals(0, repo.saveCalls)
}
```

- `Dispatchers.setMain(StandardTestDispatcher())` for `viewModelScope` (file 06).
- Turbine for state sequences and effects.
- **One test suite, both platforms:** the iOS team gets the same behavior guarantees for free.

---

## Pitfalls

- Shared ViewModels on iOS that are never cleared (coroutines and memory leaks).
- Translating strings in shared ViewModels without a shared resource system (send keys or sealed
  errors instead).
- Mixing several architecture libraries in one app.
- Losing one-off effects (no collector at that moment) with `SharedFlow(replay = 0)`.
- Collecting Flows in Swift without tying them to the view's lifetime.
- Round-tripping text field input through Kotlin on every keystroke.
- State machines with `else -> state` hiding unhandled events (test every transition).

---

## Interview questions

1. What presentation logic can be shared when the UI stays native?
2. Jetpack ViewModel in common code vs plain presenters: trade-offs?
3. What problem do Molecule, Circuit and Decompose each solve?
4. How do you consume a Kotlin `StateFlow` in SwiftUI correctly?
5. Who owns the shared ViewModel's lifecycle on iOS, and how do you avoid leaks?
6. How do you model one-off effects safely?
7. Why are state machines useful for flows like booking and payment?

---

## Exercises

1. **Shared ViewModel.** Move Pro's add-phone screen logic (validation + save + error mapping) into
   a shared `AddPhoneViewModel`. Use it from Compose on Android and from SwiftUI on iOS.
2. **Lifecycle.** Prove on iOS that `onCleared` runs when the screen is popped (add a log), and fix
   it if it doesn't.
3. **State machine.** Model the booking flow as a sealed `BookingState` with a pure `reduce`, and
   test every transition in `commonTest`.
4. **Molecule spike.** Rewrite one presenter with Molecule and compare readability and tests with the
   ViewModel version.
5. **ADR.** Write an ADR choosing the presentation architecture for MedicaProf KMP (ViewModel vs
   presenters vs Circuit/Decompose), with the reasons.

---

## Resources (with what you'll learn there)

### Official documentation
- **Common ViewModel (Compose Multiplatform / KMP)**: https://kotlinlang.org/docs/multiplatform/compose-viewmodel.html
  - Using `androidx.lifecycle.ViewModel` in shared code on all targets.
- **Android: ViewModel in KMP**: https://developer.android.com/kotlin/multiplatform/viewmodel
  - Setup, lifecycle owners on iOS, and SavedStateHandle support.
- **Navigation in Compose Multiplatform**: https://kotlinlang.org/docs/multiplatform/compose-navigation.html
  - Shared navigation for Compose Multiplatform apps.
- **Apple: Observation (@Observable) and Managing model data in your app**: https://developer.apple.com/documentation/observation
  - How SwiftUI observes model objects and how updates trigger re-rendering.

### Libraries and articles (search by exact title)
- **Molecule** (github.com/cashapp/molecule)
  - Presenters as composable functions that return state.
- **Circuit** (slackhq.github.io/circuit)
  - Slack's Compose-first architecture with presenters, UIs and navigation.
- **Decompose** (arkivanov.github.io/Decompose)
  - Lifecycle-aware components and shared navigation for any UI framework.
- **FlowRedux** (github.com/freeletics/FlowRedux) and **Orbit MVI** (orbit-mvi.org)
  - State machine and MVI libraries with KMP support.
- **KMP-ObservableViewModel** (github.com/rickclephas/KMP-ObservableViewModel)
  - Shared ViewModels exposed to SwiftUI as `ObservableObject`, with lifecycle handling.
- **"Sharing ViewModels in Kotlin Multiplatform"** (Touchlab and community blog posts; search by title)
  - Real-world patterns and pitfalls for iOS lifecycle and SwiftUI integration.

---

## Checklist

- [ ] I can share screen state, intents, validation and error mapping with native UIs
- [ ] I can choose between Jetpack ViewModel, plain presenters, Molecule, Circuit and Decompose
- [ ] I consume `StateFlow` in SwiftUI with lifetime-bound collection and correct ViewModel clearing
- [ ] I model effects and navigation so that nothing is lost
- [ ] I write state machines with pure reducers and test every transition once for both platforms

## My notes

_Write your 5-line summary here after finishing the file._
