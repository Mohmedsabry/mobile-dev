# UI Testing with Compose

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01–03, Phase 3 (Compose, semantics)

## Why it matters

Unit tests prove the ViewModel produces the right state. UI tests prove that the **screen shows
that state and reacts correctly to the user**:
- the error banner appears,
- the button is disabled while submitting,
- TalkBack can reach the toggle,
- the retry button calls retry.

Compose's testing APIs are built on the **semantics tree**, so good UI tests and good
accessibility go together.

---

## 1. The basics

```kotlin
class AccessibilityScreenTest {
    @get:Rule val compose = createComposeRule()     // or createAndroidComposeRule<ComponentActivity>() when you need an Activity

    @Test fun togglingHighContrast_callsCallback() {
        var highContrast = false
        compose.setContent {
            ProTheme {
                AccessibilityScreen(
                    state = AccessibilityUiState(highContrast = highContrast),
                    onHighContrastChange = { highContrast = it },
                )
            }
        }

        compose.onNodeWithText("High contrast").performClick()      // finder + action
        assertTrue(highContrast)
    }
}
```

### Finders

```kotlin
compose.onNodeWithText("Save")                              // by text (substring = false by default)
compose.onNodeWithContentDescription("Back")
compose.onNodeWithTag("doctor_list")                        // Modifier.testTag("doctor_list")
compose.onNode(hasText("Save") and hasClickAction())        // combined matchers
compose.onAllNodesWithTag("doctor_row")[2]                  // collections
compose.onNodeWithText("Dr. Sara", useUnmergedTree = true)  // search inside merged nodes
```

### Matchers
`hasText`, `hasContentDescription`, `hasTestTag`, `hasClickAction`, `isEnabled`, `isNotEnabled`,
`isOn`, `isOff`, `isSelected`, `isFocused`, `hasStateDescription`, `isHeading()`, `hasAnyAncestor(…)`,
`hasAnyChild(…)`, `hasSetTextAction()`, and the `SemanticsMatcher.expectValue(SemanticsProperties.Role, Role.Switch)` form.

### Actions
`performClick()`, `performTextInput("…")`, `performTextReplacement`, `performTextClearance()`,
`performScrollTo()`, `performScrollToIndex(20)` (lazy lists), `performScrollToNode(matcher)`,
`performTouchInput { swipeLeft(); longClick() }`, `performImeAction()`,
`performSemanticsAction(SemanticsActions.OnClick)`, `performCustomAccessibilityActionWithLabel("Cancel")`.

### Assertions
`assertIsDisplayed()`, `assertDoesNotExist()`, `assertIsEnabled()`, `assertIsNotEnabled()`,
`assertIsOn()`, `assertTextEquals("…")`, `assertTextContains("…")`,
`assertContentDescriptionEquals`, `assertCountEquals(n)` (on collections), `assertHeightIsAtLeast(48.dp)`
(touch targets!), `assert(hasStateDescription("Large"))`.

### Debugging

```kotlin
compose.onRoot().printToLog("UI")                          // merged semantics tree
compose.onRoot(useUnmergedTree = true).printToLog("UI")
```

---

## 2. What to test where

### Stateless screens (preferred, fast, no ViewModel)

Thanks to the `Route` (stateful) / `Screen` (stateless) split (Phase 4, file 03), you can render
any state directly:

```kotlin
@Test fun errorState_showsRetry_andCallsIt() {
    var retried = false
    compose.setContent {
        ProTheme { DoctorsScreen(state = DoctorsUiState(content = ContentState.Error(UiText.Raw("Offline"))), onRetry = { retried = true }) }
    }
    compose.onNodeWithText("Offline").assertIsDisplayed()
    compose.onNodeWithText("Retry").performClick()
    assertTrue(retried)
}

@Test fun loadingState_showsShimmer_notEmptyState() {
    compose.setContent { ProTheme { DoctorsScreen(state = DoctorsUiState(content = ContentState.Loading)) } }
    compose.onNodeWithTag("doctors_shimmer").assertIsDisplayed()
    compose.onNodeWithText("No doctors yet").assertDoesNotExist()
}
```

Test each UiState variant: loading, content, empty, error, submitting, validation errors.

### Full screen with a ViewModel and fake repository (integration)

```kotlin
@Test fun bookingFlow_withFakeRepository() {
    val repo = FakeBookingRepository(slots = listOf(aSlot("10:30")))
    compose.setContent { ProTheme { BookingRoute(viewModel = BookingViewModel(repo)) } }

    compose.onNodeWithText("10:30").performClick()
    compose.onNodeWithText("Confirm").performClick()
    compose.waitUntilExactlyOneExists(hasText("Booked"), timeoutMillis = 2_000)
    assertThat(repo.booked).hasSize(1)
}
```

With Hilt, use `@HiltAndroidTest` + `createAndroidComposeRule<HiltTestActivity>()` and replace
modules (Phase 4, file 05).

### Components (design system)

Test behavior and accessibility of reusable components in isolation: `PrimaryButton`'s disabled
state, `AppStepSlider`'s semantics (`setProgress`, `stateDescription`), `MedicaCheckboxRow`'s
toggle role. Then **screenshot tests** (file 05) cover their visuals.

---

## 3. Synchronization

Compose tests **auto-synchronize**: before every finder or assertion, the rule waits until
Compose is idle (no pending recompositions, layout or animations driven by the Compose clock).

When that isn't enough:

```kotlin
compose.waitUntil(timeoutMillis = 3_000) { repo.booked.isNotEmpty() }
compose.waitUntilExactlyOneExists(hasText("Booked"))
compose.waitUntilDoesNotExist(hasTestTag("loading"))
compose.waitForIdle()
```

- **Background work outside Compose** (real coroutines on `Dispatchers.IO`, OkHttp) isn't tracked.
  Use `waitUntil`, fake repositories that complete immediately, or register an
  `IdlingResource` (`compose.registerIdlingResource(...)`).
- **Never `Thread.sleep`.**

### Controlling the clock (animations)

```kotlin
compose.mainClock.autoAdvance = false
compose.onNodeWithText("Expand").performClick()
compose.mainClock.advanceTimeBy(150)                  // halfway through a 300ms animation
compose.onNodeWithTag("details").assertHeightIsAtLeast(40.dp)
compose.mainClock.advanceTimeUntil { /* condition */ true }
```

Infinite animations (shimmer, progress) keep Compose "busy". Tests with `autoAdvance = true` will
time out waiting for idle. Disable them in tests (your `LocalReduceMotion` helps: provide
`reduceMotion = true` in test content), or set `autoAdvance = false`.

---

## 4. Robolectric: Compose tests on the JVM

```kotlin
// src/test (not androidTest)
@RunWith(AndroidJUnit4::class)
@Config(sdk = [34], qualifiers = "w411dp-h891dp-xxhdpi")
@GraphicsMode(GraphicsMode.Mode.NATIVE)                     // real rendering (needed for screenshots/Roborazzi)
class DoctorsScreenRobolectricTest {
    @get:Rule val compose = createComposeRule()
    @Test fun showsDoctors() { … same test code … }
}
```

```kotlin
// build.gradle.kts
android { testOptions { unitTests { isIncludeAndroidResources = true } } }
dependencies {
    testImplementation(libs.robolectric)
    testImplementation(libs.androidx.compose.ui.test.junit4)
    debugImplementation(libs.androidx.compose.ui.test.manifest)
}
```

- **The same test code runs on the JVM and on devices.** Write tests once and run them fast in CI
  on every PR, then run them on devices nightly.
- The first test takes several seconds (framework loading), and the rest take about 100ms each.
- Locale, RTL and font scale: `@Config(qualifiers = "ar-rEG-ldrtl")`, or
  `RuntimeEnvironment.setFontScale(2f)`.
- Limitations: no real GPU (use native graphics mode), and some system UI or hardware isn't
  available. Robolectric isn't a real device: keep a few device tests.

---

## 5. Espresso interop and UI Automator

- **Espresso** (View-based) and Compose tests interoperate in the same test. That's useful for
  hybrid screens (Compose inside Fragments, `AndroidView` maps).
- **UI Automator** tests **outside your app**:
  - system permission dialogs,
  - notifications shade,
  - the share sheet,
  - pressing Home and returning,
  - the system settings for font size.

```kotlin
val device = UiDevice.getInstance(InstrumentationRegistry.getInstrumentation())
device.findObject(By.text("Allow"))?.click()                  // runtime permission dialog
device.openNotification()
device.wait(Until.hasObject(By.textContains("New message")), 5_000)
```

- Or skip permission dialogs with `GrantPermissionRule.grant(Manifest.permission.POST_NOTIFICATIONS)`.
- UI Automator 2.4 adds a newer Kotlin DSL (`uiAutomator { onElement { … } }`). Check the current
  docs.

---

## 6. Robot / page object pattern

Tests full of finders become hard to read and fragile. A **robot** wraps the screen's UI details
behind a domain language:

```kotlin
class BookingRobot(private val compose: ComposeTestRule) {
    fun selectSlot(time: String) = apply { compose.onNodeWithText(time).performClick() }
    fun confirm() = apply { compose.onNodeWithText(compose.string(R.string.confirm_booking)).performClick() }
    fun assertBooked() = apply { compose.waitUntilExactlyOneExists(hasText(compose.string(R.string.booking_confirmed))) }
    fun assertConfirmDisabled() = apply { compose.onNodeWithText(compose.string(R.string.confirm_booking)).assertIsNotEnabled() }
}

fun ComposeTestRule.booking(block: BookingRobot.() -> Unit) = BookingRobot(this).apply(block)

@Test fun happyPath() {
    setBookingContent(fakeRepo)
    compose.booking {
        assertConfirmDisabled()
        selectSlot("10:30")
        confirm()
        assertBooked()
    }
}
```

- When the UI changes (a button becomes an icon), only the robot changes.
- Use **string resources**, not hard-coded English, so tests run in every locale:
  `InstrumentationRegistry.getInstrumentation().targetContext.getString(id)` (or
  `ApplicationProvider` in Robolectric).
- `testTag` vs text: text-based finders test what users see, and they double as accessibility
  checks. `testTag` is stable for non-text elements (lists, shimmer). Use both appropriately.
  Don't tag everything.

---

## 7. Accessibility checks in UI tests

```kotlin
@Before fun enableA11yChecks() {
    compose.enableAccessibilityChecks()      // ui-test 1.8+: runs ATF checks on each action/assert
}
```

These checks find missing labels, small touch targets and low contrast automatically during your
existing tests. Also assert semantics explicitly:

```kotlin
compose.onNodeWithText("Text size").assert(hasStateDescription("Large"))
compose.onNode(hasText("Notes") and isHeading()).assertExists()
compose.onNodeWithContentDescription("Add allergy").assertHeightIsAtLeast(48.dp).assertWidthIsAtLeast(48.dp)
```

---

## 8. Running UI tests

- **Disable animations** on devices for instrumented tests:
  `android { testOptions { animationsDisabled = true } }`.
- **Orchestrator** (`execution = "ANDROIDX_TEST_ORCHESTRATOR"` + `clearPackageData`) runs each
  test in its own instrumentation, giving isolation and crash resilience.
- **Gradle Managed Devices** and **Firebase Test Lab** for CI (file 06).
- **Sharding:** split instrumented tests across devices/emulators to cut time.

---

## Pitfalls

1. Testing full screens with real ViewModels and network when a stateless test would do.
2. Hard-coded English strings in finders.
3. `Thread.sleep` instead of `waitUntil`.
4. Infinite animations causing idle timeouts.
5. Test tags on everything (tests ignore what users see).
6. Huge tests covering ten behaviors.
7. Duplicate finder code in every test (no robots).
8. Never running UI tests in RTL or at large font sizes.
9. Only device tests (slow CI) or only Robolectric (missing real-device issues).

---

## Interview questions

1. How do Compose UI tests find nodes? What is the semantics tree's role?
2. Merged vs unmerged trees in tests?
3. How does Compose test synchronization work? When do you need `waitUntil`?
4. How do you test animations?
5. Robolectric vs instrumented Compose tests?
6. When do you need UI Automator?
7. What's the robot pattern, and why use it?
8. How can UI tests also verify accessibility?

---

## Exercises

1. **Accessibility screen.** Write UI tests for Pro's Accessibility screen: toggles, text-size
   slider semantics (`setProgress` + `stateDescription`), reset, and the confirmation alert.
2. **Booking robot.** Build a robot for the booking flow and test the happy path plus "slot taken"
   error, with a fake repository.
3. **Robolectric vs device.** Run the same Compose test on Robolectric and on an emulator. Compare
   times and note differences.
4. **A11y checks.** Enable `enableAccessibilityChecks()` in five existing UI tests. Fix the issues
   found.
5. **RTL/font test.** Run one screen test with `ar-rEG-ldrtl` and font scale 2 on Robolectric and
   assert key elements are displayed (not clipped off-screen).

---

## Resources (with what you'll learn there)

### Official documentation
- **Test your Compose layout**: https://developer.android.com/develop/ui/compose/testing
  - Test rules, finders, assertions, actions, and setting content.
- **Compose testing cheat sheet**: https://developer.android.com/develop/ui/compose/testing/testing-cheatsheet
  - A single page listing every finder, matcher, action and assertion. Print it.
- **Semantics in tests**: https://developer.android.com/develop/ui/compose/testing/semantics
  - Merged vs unmerged trees, `printToLog`, and custom semantics matchers.
- **Synchronization**: https://developer.android.com/develop/ui/compose/testing/synchronization
  - Auto-sync, `mainClock`, `waitUntil`, and idling resources.
- **Common testing patterns**: https://developer.android.com/develop/ui/compose/testing/common-patterns
  - Testing in isolation, accessing the Activity and resources, custom semantics, and interop.
- **Accessibility testing in Compose**: https://developer.android.com/develop/ui/compose/accessibility/testing
  - `enableAccessibilityChecks()` and semantic assertions.
- **Robolectric strategies / Compose on Robolectric**: https://developer.android.com/training/testing/local-tests/robolectric
  - Running Android tests on the JVM, configuration, and graphics mode.
- **UI Automator**: https://developer.android.com/training/testing/other-components/ui-automator
  - Cross-app UI testing, `UiDevice`, `By` selectors, waiting.
- **AndroidX Test Orchestrator**: https://developer.android.com/training/testing/instrumented-tests/androidx-test-libraries/runner#use-android
  - Isolation per test and clearing package data.

### Articles and talks (search by exact title)
- **"Testing in Jetpack Compose"**, Jose Alcérreca & Filip Pavlis, Google I/O talk / codelab
  (https://developer.android.com/codelabs/jetpack-compose-testing)
  - A hands-on codelab: semantics, finders, synchronization, and testing navigation.
- **"Robot Pattern Testing"**, Jake Wharton (talk, 2016, "Instrumentation Testing Robots")
  - The original robot pattern talk: separating what to test from how.
- **"Fast Compose UI tests with Robolectric"**, *ProAndroidDev* (Medium)
  - Configuration, performance numbers, and limitations.
- **"Now in Android: UI tests"**: https://github.com/android/nowinandroid (see `*ScreenTest.kt` files)
  - Real stateless screen tests with test data for every UiState.

---

## Checklist

- [ ] I can use finders, matchers, actions and assertions fluently
- [ ] I test every UiState of a screen statelessly
- [ ] I built a robot for a flow
- [ ] I run Compose tests on Robolectric in CI
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
