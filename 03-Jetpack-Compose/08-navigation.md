# Navigation in Compose

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01–07, Phase 2 file 02 (activities and tasks)

## Why it matters

Navigation is where many architectural problems show up:
- passing objects between screens,
- results from a picker,
- deep links from notifications ("open appointment 42"),
- login gates,
- process death,
- the back stack in multi-module apps.

Pro and the patient app both use Navigation Compose. Knowing it deeply (and knowing the new
**Navigation 3**) is expected of a senior Android developer.

---

## 1. Navigation Compose basics (type-safe, 2.8+)

```kotlin
@Serializable object HomeRoute
@Serializable object ClinicsRoute
@Serializable data class ClinicDetailsRoute(val clinicId: String)

@Composable
fun ProNavHost(navController: NavHostController = rememberNavController()) {
    NavHost(navController, startDestination = HomeRoute) {
        composable<HomeRoute> {
            HomeScreen(onOpenClinic = { id -> navController.navigate(ClinicDetailsRoute(id)) })
        }
        composable<ClinicDetailsRoute> { entry ->
            val route: ClinicDetailsRoute = entry.toRoute()
            ClinicDetailsScreen(clinicId = route.clinicId, onBack = navController::navigateUp)
        }
    }
}
```

- Since **2.8**, routes are `@Serializable` classes instead of strings
  (`"clinic/{id}"`). The compiler checks the arguments.
- `entry.toRoute<T>()` in the UI, and `savedStateHandle.toRoute<T>()` in the ViewModel:

  ```kotlin
  @HiltViewModel
  class ClinicDetailsViewModel @Inject constructor(savedStateHandle: SavedStateHandle, repo: ClinicRepository) : ViewModel() {
      private val clinicId = savedStateHandle.toRoute<ClinicDetailsRoute>().clinicId
  }
  ```

- **Pass IDs, not objects.** Arguments are saved in the back stack's saved state (Bundle size
  limits, process death). Load the object from the repository with the ID. The repository is the
  single source of truth (Phase 4).

### Key classes

| Class | Role |
|---|---|
| `NavController` | the back stack + navigate/pop APIs. One per NavHost |
| `NavHost` | displays the current destination's composable |
| `NavGraph` | destinations (+ nested graphs) |
| `NavBackStackEntry` | one entry: arguments, its own **Lifecycle**, **ViewModelStore**, **SavedStateHandle** |

Each back stack entry is a `LifecycleOwner`, a `ViewModelStoreOwner` and a
`SavedStateRegistryOwner`. That's why `hiltViewModel()` inside `composable<…>` gives a ViewModel
**scoped to that screen**, cleared when the entry is popped.

---

## 2. Navigating and the back stack

```kotlin
navController.navigate(ClinicsRoute) {
    popUpTo(HomeRoute) { inclusive = false }   // remove everything above Home
    launchSingleTop = true                       // don't stack duplicates
}

// Bottom navigation tab switch (the canonical pattern):
navController.navigate(tab.route) {
    popUpTo(navController.graph.findStartDestination().id) { saveState = true }
    launchSingleTop = true
    restoreState = true                          // multiple back stacks: each tab keeps its stack
}

// After login: clear everything
navController.navigate(HomeRoute) { popUpTo(0) { inclusive = true } }
```

- `navigateUp()` vs `popBackStack()`: `navigateUp` may also leave the app's task for deep links.
  It's the "Up" button semantics.
- **Double-tap bugs:** tapping a button twice quickly navigates twice. Guard with
  `launchSingleTop`, or check `entry.lifecycle.currentState == RESUMED` before navigating.

---

## 3. Nested graphs and feature modules

```kotlin
@Serializable object ClinicsGraph

fun NavGraphBuilder.clinicsGraph(navController: NavController) {
    navigation<ClinicsGraph>(startDestination = ClinicsRoute) {
        composable<ClinicsRoute> { … }
        composable<ClinicDetailsRoute> { … }
        composable<AddClinicRoute> { … }
    }
}

NavHost(navController, startDestination = HomeRoute) {
    composable<HomeRoute> { … }
    clinicsGraph(navController)
}
```

### Sharing a ViewModel across a flow (multi-step Add Clinic)

```kotlin
composable<AddClinicStep2Route> { entry ->
    val parentEntry = remember(entry) { navController.getBackStackEntry<ClinicsGraph>() }
    val flowViewModel: AddClinicViewModel = hiltViewModel(parentEntry)   // shared by all steps
}
```

### Multi-module navigation (Now in Android pattern)
- Each feature module exposes `NavGraphBuilder.featureGraph(...)` and its route classes, and
  `NavController.navigateToFeature()` helpers.
- Features **don't depend on each other**. Cross-feature navigation goes through **callbacks**
  passed in by the `:app` module, which wires the graphs together.

---

## 4. Results between screens

Options, from simplest to most decoupled:

1. **Previous entry's SavedStateHandle** (built in):

   ```kotlin
   // Picker screen
   navController.previousBackStackEntry?.savedStateHandle?.set("selected_city", cityId)
   navController.popBackStack()

   // Caller screen (in ViewModel, via its own SavedStateHandle):
   val selectedCity = savedStateHandle.getStateFlow<String?>("selected_city", null)
   ```

2. **Shared ViewModel** scoped to a parent graph (for multi-step flows).
3. **A shared repository / state holder** when the result is really app data (the selected
   clinic becomes the "current clinic").

Avoid global singletons or event buses for results.

---

## 5. Deep links

```kotlin
composable<AppointmentRoute>(
    deepLinks = listOf(navDeepLink<AppointmentRoute>(basePath = "https://medicaprof.com/appointment"))
) { … }
```

Manifest:

```xml
<activity android:name=".MainActivity" android:exported="true">
    <intent-filter android:autoVerify="true">
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https" android:host="medicaprof.com" android:pathPrefix="/appointment" />
    </intent-filter>
</activity>
```

- **App Links** (`autoVerify` + `assetlinks.json` on your domain) open your app without a
  chooser. **Custom schemes** (`medicaprof://`) don't need verification but can be hijacked.
- **From notifications:** build a `PendingIntent` with `NavDeepLinkBuilder` or an explicit deep
  link URI. Navigation builds a **synthetic back stack** (Home → Appointment) so back works
  naturally.
- **Validate deep link arguments.** They're external input (Phase 8). Never trust IDs or URLs
  from deep links without checking access server-side.
- **Login gating:** if the user isn't logged in, save the pending deep link, show login, then
  navigate to the saved target.
- Test with: `adb shell am start -W -a android.intent.action.VIEW -d "https://medicaprof.com/appointment/42" com.medicaprof.pro`

---

## 6. Animations and predictive back

```kotlin
NavHost(
    navController, startDestination = HomeRoute,
    enterTransition = { slideIntoContainer(AnimatedContentTransitionScope.SlideDirection.Start) },
    exitTransition = { slideOutOfContainer(AnimatedContentTransitionScope.SlideDirection.Start) },
    popEnterTransition = { slideIntoContainer(AnimatedContentTransitionScope.SlideDirection.End) },
    popExitTransition = { slideOutOfContainer(AnimatedContentTransitionScope.SlideDirection.End) },
) { … }
```

`SlideDirection.Start`/`End` respect RTL automatically. Don't use `Left`/`Right`.

**Predictive back** (Android 14+; on by default for apps targeting Android 15+/16 depending on
version):
- add `android:enableOnBackInvokedCallback="true"`,
- `BackHandler`/`PredictiveBackHandler` in Compose,
- Navigation Compose 2.8+ animates the pop transition along with the gesture,
- **don't intercept back** unless needed (unsaved changes dialog), and remove the handler
  (`enabled = false`) when there's nothing to intercept. An always-enabled `BackHandler` breaks
  predictive back.

---

## 7. Navigation 3 (the new library)

**Navigation 3** (`androidx.navigation3`, stable in late 2025) is a redesign for Compose:

```kotlin
val backStack = rememberNavBackStack(HomeKey)          // YOU own the back stack: a SnapshotStateList

NavDisplay(
    backStack = backStack,
    onBack = { backStack.removeLastOrNull() },
    entryDecorators = listOf(
        rememberSaveableStateHolderNavEntryDecorator(),
        rememberViewModelStoreNavEntryDecorator(),     // per-entry ViewModels
    ),
    entryProvider = entryProvider {
        entry<HomeKey> { HomeScreen(onOpenClinic = { backStack.add(ClinicDetailsKey(it)) }) }
        entry<ClinicDetailsKey> { key -> ClinicDetailsScreen(key.clinicId) }
    },
)
```

Differences from Navigation Compose:
- the **back stack is plain state you own**: navigate by adding and removing keys, test easily,
- no `NavController` or graph DSL,
- **scenes** support adaptive layouts (list-detail showing two entries at once),
- built for Compose from day one (Navigation Compose was built on the View-era navigation core).

For existing apps, Navigation Compose 2.8+/2.9 remains fully supported. Learn Navigation 3 for new
projects and interviews. Migration is incremental per graph.

---

## 8. Testing navigation

```kotlin
@Test fun clickingClinic_opensDetails() {
    val navController = TestNavHostController(ApplicationProvider.getApplicationContext()).apply {
        navigatorProvider.addNavigator(ComposeNavigator())
    }
    composeTestRule.setContent { ProNavHost(navController) }
    composeTestRule.onNodeWithText("Clinic A").performClick()
    assertTrue(navController.currentBackStackEntry?.destination?.hasRoute<ClinicDetailsRoute>() == true)
}
```

Better: keep screens free of `NavController`. They receive lambdas (`onOpenClinic`), so screens
can be tested and previewed without navigation. Test the `NavHost` wiring separately.

---

## Pitfalls

1. Passing whole objects as arguments (Bundle limits, stale data, process death).
2. Passing `NavController` into screens and ViewModels (untestable, not previewable).
3. Navigating from a ViewModel directly. Emit an event or state that the UI turns into navigation.
4. Double navigation on fast taps.
5. Bottom tabs without `saveState`/`restoreState` (each tab loses its stack).
6. Always-enabled `BackHandler` breaking predictive back.
7. Unvalidated deep link arguments.
8. Left/Right slide transitions in RTL.
9. Feature modules depending on each other for navigation.

---

## Interview questions

1. How does type-safe navigation work in Navigation Compose 2.8+?
2. Why pass IDs instead of objects?
3. How are ViewModels scoped to destinations? How do you share one across a flow?
4. Explain `popUpTo`, `inclusive`, `launchSingleTop`, `saveState`/`restoreState`.
5. How do you return a result from a screen?
6. How do deep links and App Links work? What's a synthetic back stack?
7. How would you gate a deep link behind login?
8. What's predictive back, and what breaks it?
9. What's new in Navigation 3?
10. How do you structure navigation in a multi-module app?

---

## Exercises

1. **Type-safe migration.** If any string routes remain in Pro or the patient app, migrate one
   graph to `@Serializable` routes.
2. **Remove NavController from screens.** Find screens that receive `NavController` and refactor
   them to lambdas.
3. **Deep link.** Add an App Link (or custom scheme for practice) for appointment details. Open it
   from `adb` and from a notification `PendingIntent`. Check that back goes to Home.
4. **Login-gated deep link.** Implement pending-deep-link handling when logged out.
5. **Navigation 3 spike.** Build a tiny app with Navigation 3: list-detail with a scene strategy
   for tablets.
6. **Predictive back.** Enable it, test on Android 14+, and fix any always-on `BackHandler`.

---

## Resources (with what you'll learn there)

### Official documentation
- **Navigation with Compose**: https://developer.android.com/develop/ui/compose/navigation
  - NavHost, NavController, arguments, deep links, nested graphs, testing.
- **Type safety in Kotlin DSL and Navigation Compose**: https://developer.android.com/guide/navigation/design/type-safety
  - `@Serializable` routes, `toRoute`, custom NavTypes for complex arguments.
- **Navigation principles**: https://developer.android.com/guide/navigation/principles
  - Fixed start destination, Up vs Back, deep links simulating manual navigation.
- **Multiple back stacks**: https://developer.android.com/guide/navigation/backstack/multi-back-stacks
  - saveState/restoreState for bottom navigation, with diagrams.
- **Create a deep link / App Links**: https://developer.android.com/training/app-links
  - Intent filters, `assetlinks.json`, verification, testing with adb.
- **Predictive back**: https://developer.android.com/guide/navigation/custom-back/predictive-back-gesture
  - Opt-in, BackHandler/PredictiveBackHandler, Compose and Navigation support, migration.
- **Navigation 3**: https://developer.android.com/guide/navigation/navigation-3
  - The new back-stack-as-state model, NavDisplay, entry decorators, scenes for adaptive layouts.
- **Now in Android (navigation code)**: https://github.com/android/nowinandroid
  - Production multi-module navigation: per-feature graphs, top-level destinations, and testing.
- **Navigation 3 recipes**: https://github.com/android/nav3-recipes
  - Small examples: results, conditional navigation, ViewModels, adaptive scenes.

### Articles and talks (search by exact title)
- **"Navigation Compose meet Type Safety"**, Don Turner / Ian Lake, *Android Developers* (Medium)
  - The migration from string routes to serializable routes, with before/after code.
- **"Announcing Jetpack Navigation 3"**, *Android Developers Blog*
  - Why the team rebuilt navigation, and the design principles (you own the back stack).
- **"Navigation: Nested graphs and ViewModels"**, Ian Lake (Android Developers Backstage podcast
  and talks)
  - Scoping, back stack entries as lifecycle owners, multi-module patterns, from the Navigation
    lead.
- **"Handling deep links securely"**, OWASP MASTG: https://mas.owasp.org/MASTG/
  - Deep links as an attack surface: parameter injection, WebView loading, verification.

---

## Checklist

- [ ] All my routes are type-safe
- [ ] No screen receives NavController
- [ ] I implemented a deep link with a correct back stack
- [ ] I built a Navigation 3 spike
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
