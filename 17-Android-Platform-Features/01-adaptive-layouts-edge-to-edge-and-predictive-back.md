# Adaptive Layouts, Foldables, Edge-to-Edge and Predictive Back

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 3 files 04 (layouts) and 08 (navigation), Phase 2 file 05 (configuration)

## Why it matters

Android runs on phones, tablets, foldables, Chromebooks, desktop windows, and in split-screen
and free-form windows. Google keeps raising the bar:
- **Android 15 (API 35):** apps that target API 35 are drawn **edge-to-edge by default**.
- **Android 16 (API 36):** on displays that are at least 600dp wide, apps that target API 36
  **can't lock the orientation, aspect ratio or resizability** any more. Your app will be resized,
  and it must look right.
- Predictive back animations are on by default for apps that target newer API levels.

A doctor using MedicaProf on a tablet in the clinic should see the list and the details side by
side, not a stretched phone UI. Seniors design for **window size**, not for "phone vs tablet".

---

## 1. Think in window size classes, not devices

Never check "is this a tablet?". Check **how much space the window has right now**. The window
can change size at any time: fold or unfold, split screen, rotation, desktop resize.

**Width size classes (Material 3):**

| Class | Width | Typical case |
|---|---|---|
| Compact | < 600dp | phone portrait |
| Medium | 600–839dp | tablet portrait, foldable open (portrait) |
| Expanded | 840–1199dp | tablet landscape, foldable landscape |
| Large | 1200–1599dp | large tablet, desktop window |
| Extra-large | ≥ 1600dp | desktop / external display |

Large and extra-large were added in newer `material3-adaptive` versions. There are also
**height** classes (compact < 480dp, medium 480–899dp, expanded ≥ 900dp). Phones in landscape
have *compact height*, so for example a bottom sheet should not take the full height there.

```kotlin
// material3-adaptive
@Composable
fun MedicaApp() {
    val adaptiveInfo = currentWindowAdaptiveInfo()
    val sizeClass = adaptiveInfo.windowSizeClass

    val showTwoPanes = sizeClass.isWidthAtLeastBreakpoint(WindowSizeClass.WIDTH_DP_EXPANDED_LOWER_BOUND)
    // older API: sizeClass.windowWidthSizeClass == WindowWidthSizeClass.EXPANDED
    // posture: adaptiveInfo.windowPosture.isTabletop, .hingeList
}
```

**Rules:**
- Read the size class **once, high in the tree**, and pass decisions down ("show two panes",
  "use a navigation rail") instead of passing the raw size class everywhere.
- Don't use `LocalConfiguration.current.screenWidthDp` for layout decisions. It describes the
  screen, not your window, in multi-window mode.
- Inside a component, use `BoxWithConstraints` (or a custom `Layout`) to react to the space that
  **that component** gets.

---

## 2. Canonical layouts

Material defines three canonical layouts. Compose gives you ready-made scaffolds for them.

### Navigation: `NavigationSuiteScaffold`
It shows a bottom bar on compact width, a navigation rail on medium/expanded, and a drawer on
large screens, automatically.

```kotlin
NavigationSuiteScaffold(
    navigationSuiteItems = {
        TopDest.entries.forEach { dest ->
            item(
                selected = dest == current,
                onClick = { onNavigate(dest) },
                icon = { Icon(dest.icon, contentDescription = null) },
                label = { Text(stringResource(dest.label)) },
            )
        }
    },
) {
    AppNavHost()
}
```

### List-detail: `ListDetailPaneScaffold`
This is ideal for appointments → appointment details, patients → patient file, or chats →
conversation. On compact width it shows one pane and back goes from detail to list. On expanded
width it shows both panes.

```kotlin
@Composable
fun AppointmentsListDetail(viewModel: AppointmentsViewModel) {
    val navigator = rememberListDetailPaneScaffoldNavigator<String>() // appointment id
    val scope = rememberCoroutineScope()

    BackHandler(navigator.canNavigateBack()) {
        scope.launch { navigator.navigateBack() }
    }

    ListDetailPaneScaffold(
        directive = navigator.scaffoldDirective,
        value = navigator.scaffoldValue,
        listPane = {
            AnimatedPane {
                AppointmentList(
                    onClick = { id ->
                        scope.launch { navigator.navigateTo(ListDetailPaneScaffoldRole.Detail, id) }
                    },
                )
            }
        },
        detailPane = {
            AnimatedPane {
                navigator.currentDestination?.contentKey?.let { id ->
                    AppointmentDetail(id)
                } ?: SelectAnAppointmentPlaceholder()
            }
        },
    )
}
```

(The navigator API changed between versions: some versions make `navigateTo` and `navigateBack`
suspend functions. Check the version you use.)

### Supporting pane: `SupportingPaneScaffold`
A main pane plus a smaller supporting pane, for example a patient file with "recent lab results"
next to it.

### Navigation 3 and scenes
Navigation 3 (`androidx.navigation3`) lets one back stack render as **scenes**. A list-detail
scene strategy shows two back-stack entries side by side when there is space. If you adopt Nav3
(Phase 3 file 08), use its adaptive scene strategies instead of managing panes by hand.

---

## 3. Foldables and postures

Jetpack WindowManager reports **display features**:

```kotlin
val layoutInfo = WindowInfoTracker.getOrCreate(context).windowLayoutInfo(activity)
layoutInfo.collect { info ->
    val fold = info.displayFeatures.filterIsInstance<FoldingFeature>().firstOrNull()
    when {
        fold == null -> { /* flat, no hinge */ }
        fold.state == FoldingFeature.State.HALF_OPENED &&
            fold.orientation == FoldingFeature.Orientation.HORIZONTAL -> { /* tabletop */ }
        fold.state == FoldingFeature.State.HALF_OPENED -> { /* book */ }
        fold.isSeparating -> { /* avoid putting content under the hinge */ }
    }
}
```

- **Tabletop posture** (half-open, horizontal fold): put video or a camera preview on the top
  half and controls on the bottom. This is great for a video consultation.
- **Book posture:** two pages, list on one side and detail on the other.
- `currentWindowAdaptiveInfo().windowPosture` gives you the same information inside Compose.
- **Continuity:** folding or unfolding is a configuration change. State must survive it (Phase 2
  file 02). Test that the selected appointment is still selected after unfolding.

---

## 4. Large-screen quality: what changes in Android 16

For apps that target API 36, on displays **≥ 600dp** wide, the system **ignores**:
- `screenOrientation` (portrait-only apps will rotate),
- `resizeableActivity="false"`,
- `minAspectRatio` / `maxAspectRatio`.

(Games are excluded. Users can still opt in to an app's preferred aspect ratio in settings. A
temporary opt-out property existed for API 36 only. Check the current docs.)

**What breaks:**
- Layouts that assume portrait: fixed heights, content cut off in landscape.
- Camera previews that assume portrait orientation (use CameraX, which handles rotation).
- State that is lost on rotation (rotation now happens on tablets even if the manifest says portrait).
- Text that stretches across 1200dp. Limit the content width (`Modifier.widthIn(max = 600.dp)`)
  for reading screens.

**Also support:**
- **Keyboard, mouse and stylus:** focus order, keyboard shortcuts, hover states, right-click
  context menus, `Modifier.focusable()`, `onKeyEvent`.
- **Drag and drop** between apps (for example, drag a lab PDF into the chat).
- **Multi-window and multi-instance.**

Google's **large-screen app quality guidelines** have tiers (Tier 3 "ready", Tier 2
"optimized", Tier 1 "differentiated"). Use them as your checklist.

---

## 5. Edge-to-edge and window insets

When an app is edge-to-edge, it draws **behind** the status bar, the navigation bar, and display
cutouts. **You** are responsible for padding content so that it isn't hidden.

```kotlin
class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        enableEdgeToEdge() // call before super.onCreate / setContent (needed below API 35, harmless above)
        super.onCreate(savedInstanceState)
        setContent { MedicaTheme { MedicaApp() } }
    }
}
```

**The inset types you need:**

| Insets | Use for |
|---|---|
| `WindowInsets.systemBars` | status + navigation bars |
| `WindowInsets.displayCutout` | camera notch / punch hole |
| `WindowInsets.ime` | the keyboard |
| `WindowInsets.safeDrawing` | everything above together (the usual choice for content) |
| `WindowInsets.safeGestures` | areas where system gestures happen (avoid putting swipeable things there) |

**Patterns:**
- Material 3 `Scaffold`, `TopAppBar` and `NavigationBar` already handle insets. Pass the
  scaffold's `innerPadding` to the content.
- Lists: let content scroll **behind** the navigation bar, but add bottom padding so the last
  item can scroll above it:
  `LazyColumn(contentPadding = WindowInsets.navigationBars.asPaddingValues())`.
- Forms: `Modifier.imePadding()` on the scrolling container. Don't combine it with
  `adjustResize` tricks from the View system. With edge-to-edge, Compose handles the IME insets.
- **Consume insets once.** Use `consumeWindowInsets(innerPadding)` so nested children don't add
  the same padding again (a common "double padding" bug).
- Bottom sheets and dialogs: `ModalBottomSheet` handles insets. For custom sheets, add
  `navigationBarsPadding()`.
- **Gesture navigation vs 3-button navigation:** the 3-button bar needs a translucent background
  for contrast. `enableEdgeToEdge()` handles that for you. Test both modes.
- **Android 16 (target 36):** the opt-out attribute `windowOptOutEdgeToEdgeEnforcement` no longer
  works. Edge-to-edge is mandatory.

---

## 6. Predictive back

With predictive back, when the user starts a back swipe, the system shows a **preview** of where
back will go (home screen, the previous activity, or your own in-app animation). The user can
cancel the gesture.

**Requirements:**
- Use the AndroidX back APIs (`OnBackPressedDispatcher`, Compose `BackHandler`), **not**
  `onBackPressed()` overrides or `KEYCODE_BACK` interception. Those can't be predicted.
- `android:enableOnBackInvokedCallback="true"` in the manifest for API 33/34. For newer target
  APIs it is the default.
- Navigation Compose (2.8+) and Material 3 components (`ModalBottomSheet`, `SearchBar`,
  `ModalNavigationDrawer`) already animate with predictive back.

**A custom predictive animation:**

```kotlin
var progress by remember { mutableFloatStateOf(0f) }

PredictiveBackHandler(enabled = sheetOpen) { backEvents: Flow<BackEventCompat> ->
    try {
        backEvents.collect { event -> progress = event.progress } // 0f..1f while dragging
        sheetOpen = false   // gesture completed
    } catch (e: CancellationException) {
        progress = 0f       // gesture cancelled: animate back
        throw e
    }
}

Box(Modifier.graphicsLayer { scaleX = 1f - progress * 0.1f; scaleY = scaleX }) { /* … */ }
```

**Pitfall:** a `BackHandler` that is always enabled ("are you sure you want to exit?") breaks the
back-to-home animation, and it annoys users. Enable it only when there is something to close.

---

## 7. Testing adaptive UI

- **Previews:** `@PreviewScreenSizes`, `@PreviewDynamicColors`, `@Preview(device = "spec:width=841dp,height=900dp")`.
  Add a tablet and a foldable preview to the screen previews.
- **Emulators:** resizable emulator, Pixel Fold / Pixel Tablet images, desktop window emulator.
- **Screenshot tests** (Phase 6 file 05) at compact, medium and expanded widths, in EN and AR (RTL).
- **Espresso Device / `DeviceConfigurationOverride`:** in Compose UI tests you can force a size:

```kotlin
composeTestRule.setContent {
    DeviceConfigurationOverride(DeviceConfigurationOverride.ForcedSize(DpSize(1000.dp, 700.dp))) {
        AppointmentsListDetail(fakeViewModel)
    }
}
composeTestRule.onNodeWithTag("detailPane").assertIsDisplayed()
```

- Test fold/unfold and rotation **with a dialog open and a text field focused**. That's where
  state bugs hide.

---

## Pitfalls

- Branching on `isTablet` or on the device model instead of the window size.
- Using `LocalConfiguration.screenWidthDp` in multi-window mode.
- Hard-coding padding for the status bar (`24.dp`) instead of using insets.
- Double insets padding, because insets weren't consumed.
- Content hidden under the 3-button navigation bar, because only gesture navigation was tested.
- Keeping `screenOrientation="portrait"` and assuming it still works on tablets with API 36.
- Overriding `onBackPressed()`, which breaks predictive back.
- Stretched reading content on wide screens: no maximum width.
- Losing the selected item in list-detail when the window changes size.

---

## Interview questions

1. Why should you use window size classes instead of checking for "tablet"?
2. What are the compact, medium and expanded breakpoints?
3. How does `ListDetailPaneScaffold` behave on compact vs expanded width, and how does back work?
4. What did Android 16 change for orientation and resizability on large screens?
5. What does edge-to-edge mean, and what is `WindowInsets.safeDrawing`?
6. How do you avoid the keyboard hiding a text field in Compose?
7. What is the "double insets" bug, and how do you fix it?
8. What is predictive back, and what code prevents it from working?
9. How would you use the tabletop posture in a video consultation screen?
10. How do you test a layout at tablet size in a Compose UI test?

---

## Exercises

1. **Size class audit.** Run MedicaProf / Pro on a resizable emulator at compact, medium and
   expanded widths. List every screen that looks broken (stretched, cut off, wasted space).
2. **List-detail.** Rebuild the appointments flow with `ListDetailPaneScaffold`. Keep the
   selected appointment across fold/unfold and rotation.
3. **Navigation suite.** Replace the bottom bar with `NavigationSuiteScaffold`, and check that
   the rail appears on medium and expanded widths, with correct RTL mirroring in Arabic.
4. **Edge-to-edge pass.** Set `targetSdk` to 35 or 36 in a branch. Fix every screen: top bars,
   lists, forms with the keyboard open, bottom sheets. Test gesture and 3-button navigation.
5. **Predictive back.** Remove any `onBackPressed()` overrides, enable predictive back, and
   add a custom `PredictiveBackHandler` animation to one custom sheet.
6. **Tests.** Add screenshot tests at three widths for the appointment details screen, and one
   `DeviceConfigurationOverride` UI test that checks two panes appear at 1000dp.

---

## Resources (with what you'll learn there)

### Official documentation
- **Use window size classes**: https://developer.android.com/develop/ui/compose/layouts/adaptive/use-window-size-classes
  - The breakpoints, how to read them with `currentWindowAdaptiveInfo()`, and why they are
    based on the window, not the device.
- **Build adaptive apps (overview)**: https://developer.android.com/develop/ui/compose/layouts/adaptive
  - The whole adaptive story: canonical layouts, navigation, input, multi-window and testing.
- **Canonical layouts**: https://developer.android.com/develop/ui/compose/layouts/adaptive/canonical-layouts
  - List-detail, supporting pane and feed layouts, and when to use each one.
- **Build a list-detail layout**: https://developer.android.com/develop/ui/compose/layouts/adaptive/list-detail
  - `ListDetailPaneScaffold`, the navigator, back handling, and keeping state.
- **Build adaptive navigation**: https://developer.android.com/develop/ui/compose/layouts/adaptive/build-adaptive-navigation
  - `NavigationSuiteScaffold` and customizing which navigation type is shown.
- **Make your app fold aware**: https://developer.android.com/develop/ui/compose/layouts/adaptive/foldables/make-your-app-fold-aware
  - `FoldingFeature`, tabletop and book postures, and avoiding the hinge.
- **Large screen app quality guidelines**: https://developer.android.com/docs/quality-guidelines/large-screen-app-quality
  - The tiered checklist (ready, optimized, differentiated) covering layout, input, multitasking.
- **Behavior changes: apps targeting Android 16**: https://developer.android.com/about/versions/16/behavior-changes-16
  - The orientation, resizability and aspect-ratio changes on large screens, and the
    edge-to-edge opt-out removal.
- **Display content edge-to-edge in Compose**: https://developer.android.com/develop/ui/compose/system/setup-e2e
  - `enableEdgeToEdge()`, insets types, `Scaffold` padding, and consuming insets.
- **Window insets in Compose**: https://developer.android.com/develop/ui/compose/system/insets
  - Padding modifiers, size modifiers, `consumeWindowInsets`, IME animations.
- **Add support for predictive back animations**: https://developer.android.com/guide/navigation/custom-back/predictive-back-gesture
  - Opting in, migrating off `onBackPressed()`, and what the system animates for you.
- **Predictive back in Compose**: https://developer.android.com/develop/ui/compose/system/predictive-back
  - `PredictiveBackHandler`, progress events and cancellation.
- **Test your layout with different screen sizes**: https://developer.android.com/develop/ui/compose/layouts/adaptive/support-different-display-sizes
  - Previews, `DeviceConfigurationOverride`, and emulator setups.

### Articles, talks and samples (search by exact title)
- **"Now in Android" sample app** (github.com/android/nowinandroid)
  - A real adaptive app: navigation suite, list-detail for topics, and screenshot tests at many sizes.
- **"Jetnews" and "Reply" samples** (github.com/android/compose-samples)
  - Reply is Google's reference for list-detail on phones, foldables and tablets.
- **"Building for every screen" / "What's new in adaptive" talks** (Google I/O, Android Developers YouTube)
  - The yearly updates: new breakpoints, Nav3 scenes, Android 16 large-screen changes.
- **"Insets: Compose edition"** (Chris Banes, Medium / ProAndroidDev)
  - A clear explanation of how inset consumption works and why double padding happens.
- **"Handling the predictive back gesture"** (Android Developers Medium blog)
  - Migration stories and common mistakes when moving off `onBackPressed()`.

---

## Checklist

- [ ] I make layout decisions from window size classes, read once at the top
- [ ] I can build list-detail and navigation-suite layouts that keep state across resizes
- [ ] My app is edge-to-edge with correct insets in gesture and 3-button navigation
- [ ] My forms stay visible above the keyboard
- [ ] Predictive back works and I don't use `onBackPressed()`
- [ ] I test at several widths, in RTL, and with fold/unfold

## My notes

_Write your 5-line summary here after finishing the file._
