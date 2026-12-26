# Screenshot Testing

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** file 04, Phase 3 (Compose, previews, i18n)

## Why it matters

Your recent work shows why screenshot tests matter. The large-font fixes, RTL mirroring, dark
mode, high contrast, and the newdesign migration are all **visual** changes. A unit test can't
tell you that a label wraps badly at 200% font in Arabic. A screenshot test can, on every PR, for
every component, in every combination.

For a **design system shared by two apps** (newdesign), screenshot tests are the highest-value
tests you can write.

---

## 1. How screenshot testing works

1. **Record:** render each composable and save PNG "golden" images to the repo.
2. **Verify:** on every run, render again and compare pixel by pixel (with a tolerance). Fail on
   differences and output a **diff image**.
3. **Review:** if the change is intentional, re-record and commit new goldens. Reviewers see
   before/after images in the PR.

---

## 2. The tools

| Tool | How it renders | Runs on | Pros | Cons |
|---|---|---|---|---|
| **Paparazzi** (Cash App) | **layoutlib** (Android Studio's preview renderer) on the JVM | JVM, no emulator | very fast, no device, deterministic | layoutlib differences from real devices; no Robolectric APIs; some components (e.g., certain shadows, `Dialog`s) render differently |
| **Roborazzi** (takahirom) | **Robolectric** native graphics | JVM | same Robolectric environment as your Compose tests (can screenshot *during* interaction tests), Activity/Hilt support | slower than Paparazzi; Robolectric setup |
| **Compose Preview Screenshot Testing** (Google, AGP plugin) | layoutlib, driven by `@Preview` functions | JVM | official, uses previews directly, no test code | newer, fewer features; separate `screenshotTest` source set |
| **Shot** (Karumi) / Facebook screenshot-tests-for-android | instrumented on device/emulator | device | real rendering | slow, needs emulators, device variance |
| Dropshots (Dropbox) | instrumented | device | real device rendering | same as above |

**Recommendation:**
- **Paparazzi** for newdesign (a pure component library: fast, simple).
- **Roborazzi** if you want screenshots inside interaction tests or of full Hilt screens.
- **Compose Preview Screenshot Testing** if you want zero test code and you already maintain
  thorough previews (as you do with `@MedicaPreviews`/`@ProPreviews`).

---

## 3. Paparazzi example

```kotlin
// newdesign/build.gradle.kts
plugins { id("app.cash.paparazzi") version "1.3.5" }   // check latest

// newdesign/src/test/kotlin/.../PrimaryButtonScreenshotTest.kt
@RunWith(TestParameterInjector::class)
class PrimaryButtonScreenshotTest(
    @TestParameter private val locale: TestLocale,
    @TestParameter private val theme: TestTheme,
    @TestParameter private val fontScale: TestFontScale,
) {
    @get:Rule val paparazzi = Paparazzi(
        deviceConfig = DeviceConfig.PIXEL_6.copy(
            locale = locale.tag,
            layoutDirection = if (locale.rtl) LayoutDirection.RTL else LayoutDirection.LTR,
            nightMode = if (theme == TestTheme.Dark) NightMode.NIGHT else NightMode.NOTNIGHT,
            fontScale = fontScale.scale,
        ),
        maxPercentDifference = 0.1,
    )

    @Test fun states() = paparazzi.snapshot {
        MedicaDesignTheme(darkTheme = theme == TestTheme.Dark) {
            Column(Modifier.padding(16.dp), verticalArrangement = Arrangement.spacedBy(12.dp)) {
                PrimaryButton(text = stringResource(R.string.sample_book), onClick = {})
                PrimaryButton(text = stringResource(R.string.sample_book), onClick = {}, enabled = false)
                PrimaryButton(text = stringResource(R.string.sample_long_label), onClick = {}, loading = true)
            }
        }
    }
}

enum class TestLocale(val tag: String, val rtl: Boolean) { EN("en", false), AR("ar-rEG", true), FR("fr", false) }
enum class TestTheme { Light, Dark }
enum class TestFontScale(val scale: Float) { Normal(1f), Large(1.5f), Max(2f) }
```

That's **3 × 2 × 3 = 18 screenshots** for one test. It catches the exact bugs you fixed manually
(wrapping, clipping, RTL).

```bash
./gradlew :newdesign:recordPaparazziDebug    # write goldens to src/test/snapshots/images/
./gradlew :newdesign:verifyPaparazziDebug    # compare; diffs in build/paparazzi/failures/
```

---

## 4. Roborazzi example

```kotlin
@RunWith(AndroidJUnit4::class)
@GraphicsMode(GraphicsMode.Mode.NATIVE)
@Config(sdk = [34], qualifiers = RobolectricDeviceQualifiers.Pixel7)
class DoctorsScreenScreenshotTest {
    @get:Rule val compose = createComposeRule()

    @Test fun content() {
        compose.setContent { ProTheme { DoctorsScreen(state = sampleContentState) } }
        compose.onRoot().captureRoboImage()           // src/test/screenshots/… by default (configurable)
    }

    @Test fun afterTappingFilter() {
        compose.setContent { ProTheme { DoctorsScreen(state = sampleContentState) } }
        compose.onNodeWithText("Filter").performClick()
        compose.onRoot().captureRoboImage()           // screenshot after an interaction
    }
}
```

```bash
./gradlew recordRoborazziDebug
./gradlew verifyRoborazziDebug
./gradlew compareRoborazziDebug     # generates comparison images without failing
```

Roborazzi also supports Compose Preview scanning through the `roborazzi-compose-preview-scanner`
support.

---

## 5. Turning previews into tests

You already write `@MedicaPreviews`/`@ProPreviews` that render EN/AR × Light/Dark. Reuse them.

### Option A: Compose Preview Screenshot Testing (official)

```kotlin
// build.gradle.kts
plugins { id("com.android.compose.screenshot") version "<latest>" }
android { experimentalProperties["android.experimental.enableScreenshotTest"] = true }

// src/screenshotTest/kotlin/…/ButtonScreenshots.kt
class ButtonScreenshots {
    @MedicaPreviews            // your multipreview annotation works here
    @Composable fun PrimaryButtonPreview() { PrimaryButtonSamples() }
}
```

```bash
./gradlew updateDebugScreenshotTest      # record
./gradlew validateDebugScreenshotTest    # verify; HTML report in build/reports/screenshotTest
```

### Option B: ComposablePreviewScanner (Sergio Sastre) + Paparazzi/Roborazzi
It scans your source for `@Preview` functions (including multipreviews) and generates
parameterized screenshot tests automatically. **Every new preview becomes a test with no extra
code.**

---

## 6. The test matrix

Choose dimensions that catch real bugs, without exploding the count:

| Dimension | Values | Catches |
|---|---|---|
| Locale | EN, **AR (RTL)**, FR (long text) | mirroring, expansion, truncation |
| Theme | light, dark (+ **high contrast**) | wrong tokens, unreadable text |
| Font scale | 1.0, 1.5, **2.0** | clipping, overlapping, fixed heights |
| Device size | phone (compact), small phone (320dp), tablet/foldable (expanded) | adaptive layouts |
| States | enabled, disabled, loading, error, empty | missing state handling |

A practical approach:
- **Components:** full matrix (they're small and fast).
- **Screens:** a smaller matrix (EN light 1.0, AR dark 2.0, FR light tablet).

Use pairwise combinations if the count gets too big.

---

## 7. Handling non-determinism

Screenshot tests must produce **identical pixels** every run.

| Source | Fix |
|---|---|
| Current date/time ("Today, 10:42") | inject a fixed `Clock`. Previews take formatted strings or sample data |
| Network images (Coil) | `LocalInspectionMode` → placeholders, or Coil's `FakeImageLoaderEngine` / a test `ImageLoader` returning local drawables |
| Animations (shimmer, marquee, progress) | `reduceMotion = true` via `ProvideReduceMotion`, Paparazzi renders a static frame. Roborazzi: `compose.mainClock.autoAdvance = false` |
| Random data | fixed seeds and sample data |
| Fonts | bundle fonts in the app (not downloadable Google Fonts at runtime) |
| Rendering differences across OS (macOS vs Linux CI) | **record goldens on the same OS as CI** (record in CI, or in Docker). Allow a small `maxPercentDifference` |
| Cursor blink, ripples | avoid capturing focused text fields mid-blink. Disable indication in tests |

---

## 8. Storing goldens and reviewing diffs

- **Git LFS** for PNGs (`git lfs track "**/snapshots/**/*.png"`). Hundreds of images would bloat
  the normal git history.
- **CI job:**
  1. Run `verifyPaparazziDebug` / `verifyRoborazziDebug` on every PR.
  2. On failure, upload `build/paparazzi/failures` (diff images) as artifacts.
  3. Optionally, post the diffs as a PR comment (the Roborazzi GitHub Action / companion-branch
     approach, or a custom script).
- **Intentional changes:** the developer runs `record` locally (or via a CI "record" workflow
  triggered by a label) and commits the new goldens in the same PR. Reviewers inspect the image
  diffs (GitHub renders image diffs with swipe and onion-skin views).
- **Ownership:** design reviewers can approve visual diffs too. Screenshot PR reviews are a great
  bridge between developers and designers.

```yaml
# .github/workflows/screenshots.yml (sketch)
- name: Verify screenshots
  run: ./gradlew :newdesign:verifyPaparazziDebug
- name: Upload diffs
  if: failure()
  uses: actions/upload-artifact@v4
  with: { name: paparazzi-diffs, path: newdesign/build/paparazzi/failures }
```

---

## Pitfalls

1. Recording goldens on macOS and verifying on Linux CI (font and anti-aliasing diffs).
2. Dates, images and animations making tests flaky.
3. Goldens in plain git (repo bloat). Use LFS.
4. Huge matrices nobody reviews. Choose dimensions that catch real bugs.
5. Re-recording everything blindly when tests fail (hiding real regressions).
6. Screenshotting entire screens with live ViewModels and network.
7. A tolerance set so high it hides real changes.

---

## Interview questions

1. How do Paparazzi and Roborazzi render without a device? Trade-offs?
2. What does a good screenshot test matrix look like for a design system?
3. How do you handle dates, images and animations in screenshot tests?
4. Where do you store golden images, and how are diffs reviewed?
5. How can previews double as tests?
6. When would you still need device-based screenshot tests?

---

## Exercises

1. **Paparazzi in newdesign.** Add Paparazzi to `newdesign` with a locale × theme × font-scale
   matrix for 10 components (`PrimaryButton`, `AppNavBar`, `DetailsCard`, `DoctorCard`,
   `MedicaCheckboxRow`, `BottomActionBar`…).
2. **Previews as tests.** Turn `@MedicaPreviews` into screenshot tests automatically (Compose
   Preview Screenshot Testing or ComposablePreviewScanner).
3. **CI job.** Add a CI job that fails on visual diffs and uploads diff images. Make a deliberate
   padding change and see the PR diff.
4. **Determinism.** Add a fake Coil image loader and a fixed clock for screenshot tests of
   `DoctorCard`.
5. **Regression proof.** Revert one of your large-font fixes on a branch and confirm the
   screenshot test catches it.

---

## Resources (with what you'll learn there)

### Official documentation and tools
- **Paparazzi**: https://github.com/cashapp/paparazzi
  - Setup, `DeviceConfig`, recording and verifying, accessibility snapshots, Git LFS advice, and
    known limitations.
- **Roborazzi**: https://github.com/takahirom/roborazzi
  - Setup with Robolectric, capturing composables, views and the screen. Comparison options, the
    preview scanner, and the GitHub Actions setup for PR diffs.
- **Compose Preview Screenshot Testing**: https://developer.android.com/studio/preview/compose-screenshot-testing
  - The official AGP plugin: source set setup, update/validate tasks, HTML reports.
- **ComposablePreviewScanner**: https://github.com/sergio-sastre/ComposablePreviewScanner
  - Scanning `@Preview`s (including multipreviews) to drive Paparazzi or Roborazzi tests
    automatically.
- **Screenshot testing overview (Android docs)**: https://developer.android.com/training/testing/ui-tests/screenshot
  - Concepts, tool comparison, and where screenshot tests fit in the strategy.
- **Git LFS**: https://git-lfs.com/
  - Tracking binary files, quotas, and CI checkout with LFS.
- **Coil testing (FakeImageLoaderEngine)**: https://coil-kt.github.io/coil/testing/
  - Deterministic images in tests and previews.

### Articles and talks (search by exact title)
- **"Screenshot testing with Paparazzi"**, John Rodriguez (Cash App), Droidcon talk
  - How Paparazzi uses layoutlib, why it's fast, and how Cash App uses it at scale.
- **"Roborazzi: screenshot testing with Robolectric"**, takahirom (Medium / talk)
  - Design motivations, interaction screenshots, and the comparison with Paparazzi.
- **"Android screenshot testing: Paparazzi vs Roborazzi vs Compose Preview Screenshot Testing"**,
  Sergio Sastre (sergiosastre.hashnode.dev / Droidcon)
  - A detailed, up-to-date comparison by the author of the preview scanner and
    "Android screenshot testing playground".
- **"Android Screenshot Testing Playground"**: https://github.com/sergio-sastre/Android-screenshot-testing-playground
  - Working examples of every major library side by side.
- **"Testing your design system"**, *ProAndroidDev* (Medium)
  - Strategies for component libraries: matrix design, ownership, and review flow.

---

## Checklist

- [ ] I added screenshot tests with a meaningful matrix to newdesign
- [ ] Previews generate screenshot tests automatically
- [ ] CI fails on visual diffs and shows them
- [ ] My screenshot tests are deterministic
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
