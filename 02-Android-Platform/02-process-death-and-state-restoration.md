# Process Death and State Restoration

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** file 01

## Why it matters

Android **kills background processes all the time**, especially on low-RAM devices and aggressive
OEM skins (Xiaomi, Samsung, Huawei). When the user returns, the system recreates the last screen as
if nothing happened, but **all memory is gone**: singletons, ViewModels, caches, static fields.

Apps that ignore this:
- lose form input (the user fills a long medical form, opens the camera, returns: empty),
- crash on `lateinit` or `!!` values that were "always set",
- show empty screens because data was passed in memory between screens.

Most developers never test this. Doing it puts you ahead of most of the industry.

---

## 1. How Android decides what to kill

The **Low Memory Killer Daemon (lmkd)** ranks processes by importance (`oom_adj_score`):

| Priority (high → low) | Example | Killed? |
|---|---|---|
| Foreground | the Activity in use; a foreground service in use | almost never |
| Visible | Activity visible behind a dialog | very rarely |
| Perceptible | foreground service (music, navigation) | rarely |
| Previous app | the app just left | sometimes |
| Cached | apps in Recents unused for a while | **often** |

The background app is killed **without any callback**, but the system keeps its task (the Recents
entry and the back stack with saved state). When the user returns:
1. a **new process** starts, then `Application.onCreate()`,
2. the **top Activity** is recreated with its **saved `Bundle`**,
3. lower activities are recreated lazily when the user navigates back.

---

## 2. What survives what

| Storage | Rotation | Process death | Swipe from Recents / force stop |
|---|---|---|---|
| locals, `remember { }` | ❌ | ❌ | ❌ |
| `rememberSaveable { }` | ✅ | ✅ | ❌ |
| `ViewModel` fields | ✅ | ❌ | ❌ |
| `SavedStateHandle` | ✅ | ✅ | ❌ |
| `onSaveInstanceState` Bundle | ✅ | ✅ | ❌ |
| Navigation back stack + args | ✅ | ✅ | ❌ |
| singletons / `@Singleton` / `object` | ✅ | ❌ | ❌ |
| disk (DataStore, Room, files) | ✅ | ✅ | ✅ |

A swipe from Recents means "I'm done", so state is expected to be gone. Process death is the
system's decision, and users expect **everything as they left it**.

---

## 3. The saved-state mechanism and its limits

Saved state is a `Bundle` (a `Parcel`) sent to `system_server` through **Binder IPC**:
- **Size:** the Binder buffer is about **1 MB, shared** by all transactions of the process. Keep
  saved state **well under 50 KB**. Exceeding it throws **`TransactionTooLargeException`**, usually
  when the app goes to the background. Since Android 7 this crashes the app.
- Only Parcelable, Serializable and primitive types.
- **Save IDs and user input, not data.** Save `doctorId`, not a `Doctor` with photos. Reload the
  data from the repository.

| Save | Don't save |
|---|---|
| user input, selections, wizard step | lists from the network |
| selected item IDs, tab index | bitmaps, big objects |
| transient flags (is the sheet open) | anything reloadable |

---

## 4. `SavedStateHandle`

```kotlin
@HiltViewModel
class EditPersonalInfoViewModel @Inject constructor(
    private val savedStateHandle: SavedStateHandle,
    private val repository: ProfileRepository,
) : ViewModel() {
    private val patientId: String = checkNotNull(savedStateHandle["patientId"])   // nav argument
    // val route = savedStateHandle.toRoute<EditProfileRoute>()                    // type-safe nav

    val firstName: StateFlow<String> = savedStateHandle.getStateFlow("firstName", "")
    fun onFirstNameChange(value: String) { savedStateHandle["firstName"] = value }
}
```

- `getStateFlow(key, initial)`: a StateFlow backed by the saved state.
- `saveable` delegates (`lifecycle-viewmodel-compose`): `var x by savedStateHandle.saveable {
  mutableStateOf("") }`. Check whether it's still experimental in your version.
- Large forms: save one `@Parcelize data class FormDraft`. Very large drafts (many fields, photos)
  should go to **DataStore or Room with debounce** instead: disk has no size limit and survives
  everything.

---

## 5. Compose: `rememberSaveable`

```kotlin
var query by rememberSaveable { mutableStateOf("") }
var selectedTab by rememberSaveable { mutableIntStateOf(0) }

@Parcelize data class DateRange(val start: Long, val end: Long) : Parcelable
var range by rememberSaveable { mutableStateOf(DateRange(0, 0)) }

val CitySaver = listSaver<City, Any>(
    save = { listOf(it.name, it.country) },
    restore = { City(it[0] as String, it[1] as String) },
)
var city by rememberSaveable(stateSaver = CitySaver) { mutableStateOf(City("Paris", "France")) }
```

These are already saveable: `rememberLazyListState`, `rememberScrollState`, `rememberPagerState`,
`rememberDatePickerState` and `rememberTextFieldState`. UI-only state goes in `rememberSaveable`,
screen state in ViewModel + `SavedStateHandle`.

---

## 6. Navigation and process death

Navigation saves the **back stack and each destination's arguments**. After process death the
screen comes back with the same arguments.

**Bug pattern:** passing data through a shared Activity-scoped ViewModel or a singleton:

```kotlin
sharedViewModel.selectedDoctor = doctor          // memory only
navController.navigate(BookingRoute)
// after process death in BookingScreen:
val doctor = sharedViewModel.selectedDoctor!!    // 💥 NPE
```

Fix: pass the **ID** as an argument and load it in the next screen's ViewModel, from a disk cache
if possible.

Your patient app passes a whole serialized `Doctor` in `NavigationDestination.DoctorProfileScreen`.
It survives (it's serialized into the back stack), but it makes the Bundle bigger and can be
**stale** after restore. IDs plus a cache are better.

---

## 7. Avoiding duplicate work and one-time effects

- Reloading from a disk-cached repository after restore is cheap and correct.
- Guard one-time side effects with saved flags. Examples: an analytics "screen_opened" event,
  auto-submitting, showing a welcome dialog. Otherwise they repeat after a restore.

---

## 8. How to test process death

1. **Developer options → "Don't keep activities":** destroys Activities when you leave them. Tests
   recreation with the saved state, but **singletons stay alive**, so it misses many bugs.
2. **Real kill (best):**
   ```bash
   # open the screen, press Home, then:
   adb shell am kill com.medicaprof.pro.dev
   # reopen from Recents
   ```
3. Android Studio: **Terminate application** (Logcat toolbar or App Inspection) while the app is in
   the background.
4. Developer options → **Background process limit: No background processes**.
5. Automated: `ActivityScenario.recreate()` in instrumented tests, and
   `SavedStateHandle(mapOf(...))` in ViewModel unit tests.

---

## Pitfalls

1. Passing data between screens in memory instead of IDs.
2. Saving big objects → `TransactionTooLargeException`.
3. `lateinit`/`!!` on data "always loaded before this screen".
4. Testing only with "Don't keep activities".
5. Losing long drafts. Use disk for large forms.
6. Re-running one-time effects after restore.

---

## Interview questions

1. What happens step by step when the process is killed and the user returns?
2. What survives rotation but not process death? What survives both?
3. Why is saved state size-limited? Which exception, and when does it appear?
4. What should and shouldn't be saved?
5. How does `SavedStateHandle` receive navigation arguments?
6. Why is passing objects through a shared ViewModel dangerous?
7. How do you test process death properly?
8. `remember` vs `rememberSaveable` vs `ViewModel` vs `SavedStateHandle`?

---

## Exercises

1. **Kill test** 10 MedicaProf screens (booking, Edit Personal Info sheet, Add Event sheet, medical
   profile updates, search). Table: what's lost, crash yes/no.
2. **Fix the worst one** with `SavedStateHandle.getStateFlow` or a DataStore draft.
3. **Measure Bundle sizes** with TooLargeTool in a debug build.
4. **Unit test** a restored ViewModel using `SavedStateHandle(mapOf(...))`.
5. **Write a 6-item checklist** "Is this screen process-death safe?" for `REFACTORING_RULES.md`.

---

## Resources (with what you'll learn there)

### Official documentation
- **Save UI states**: https://developer.android.com/topic/libraries/architecture/saving-states
  - The official comparison table (ViewModel vs saved instance state vs persistent storage) for
    config change, process death and user dismissal.
  - The advice to keep saved state small and store IDs.
- **Processes and app lifecycle**: https://developer.android.com/guide/components/activities/process-lifecycle
  - The process importance hierarchy (foreground, visible, service, cached).
  - Why bugs appear when components aren't used correctly with respect to process lifetime.
- **Saved State module for ViewModel**: https://developer.android.com/topic/libraries/architecture/viewmodel/viewmodel-savedstate
  - `SavedStateHandle` APIs: `get`, `set`, `getStateFlow`, `getLiveData`.
  - Which types are supported.
  - How navigation arguments arrive in the handle automatically.
- **Save UI state in Compose**: https://developer.android.com/develop/ui/compose/state-saving
  - `rememberSaveable` with `Parcelize`, `mapSaver` and `listSaver`.
  - Where to hoist state.
  - The recommendation on what belongs in UI vs business logic state.
- **TransactionTooLargeException reference**: https://developer.android.com/reference/android/os/TransactionTooLargeException
  - The 1 MB shared Binder buffer.
  - The advice to keep transactions small.

### Articles (search by exact title)
- **"ViewModels: Persistence, onSaveInstanceState(), Restoring UI State and Loaders"**, Lyla
  Fujiwara, *Android Developers* (Medium)
  - The classic explanation that ViewModel is **not** a replacement for saved state.
  - A combined approach: ViewModel for data, saved state for IDs, disk for persistence.
- **Gabor Varadi (Zhuinden)'s posts on process death** (Medium, "Zhuinden" / "Process death")
  - Many concrete examples of apps breaking after process death: shared ViewModels, static
    singletons, `lateinit`.
  - Testing with `adb shell am kill`.
  - Why "Don't keep activities" isn't enough.
- **"Saving UI state with ViewModel SavedState and Jetpack Compose"**, *Android Developers*
  (Medium)
  - Practical `SavedStateHandle` + Compose patterns, including `saveable`.
- **TooLargeTool** (GitHub: guardian/toolargetool)
  - A debug library that logs the size of each saved-state Bundle per Activity/Fragment, so you
    can find what causes `TransactionTooLargeException`.

---

## Checklist

- [ ] I ran `am kill` tests on 10 screens
- [ ] I fixed at least one screen
- [ ] I know what to save and the size limits
- [ ] I can explain why shared-ViewModel data passing breaks
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
