# Theming and Building Design Systems

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01–05

## Why it matters

You maintain **`newdesign`**, a shared design system used by two apps. Doing that well means:
- tokens instead of magic values,
- well-designed component APIs,
- composition locals used correctly,
- versioning and **binary compatibility** (the Slider crash),
- documentation through previews.

These are senior-level skills that few mobile developers have.

---

## 1. Layers of a design system

```
Tokens        colors, typography, shapes, spacing, elevation, motion (raw values → semantic names)
   ▼
Theme         CompositionLocals providing tokens (MaterialTheme, MedicaTheme, ProTheme)
   ▼
Components    PrimaryButton, AppNavBar, AppSettingsRow… (use only theme tokens)
   ▼
Patterns      screens built from components (shimmer + empty state conventions)
```

### Reference vs semantic tokens

```kotlin
// Reference (palette): what the color IS
val Teal500 = Color(0xFF14B8A6)

// Semantic (role): what the color is FOR
data class AppColors(
    val primary: Color,          // = Teal500 in light, Teal300 in dark
    val textPrimary: Color,
    val textSecondary: Color,
    val separator: Color,
    val fillMedium: Color,
)
```

Components use **semantic** tokens only. That's how you got dark mode and **high contrast**
"for free" in the accessibility work: `withHighContrast()` swaps semantic values, and every
component follows.

Your `CLAUDE.md` rule ("`MaterialTheme.colorScheme` → `MedicaTheme.colors` → `ProTheme.colors`, no
raw `Color(0x…)`") is exactly this principle.

---

## 2. Material 3 theming

```kotlin
MaterialTheme(
    colorScheme = if (dark) darkColorScheme(primary = …) else lightColorScheme(primary = …),
    typography = Typography(bodyLarge = TextStyle(fontFamily = Roboto, fontSize = 16.sp, lineHeight = 24.sp)),
    shapes = Shapes(medium = RoundedCornerShape(12.dp)),
) { content() }
```

- **Color roles:** primary/onPrimary, primaryContainer/onPrimaryContainer, secondary, tertiary,
  surface variants (`surfaceContainerLowest` … `Highest`), outline, outlineVariant, error.
  The "on" colors guarantee contrast on their pair.
- **Dynamic color** (Android 12+): `dynamicLightColorScheme(context)` builds the scheme from the
  wallpaper. Health apps often keep brand colors instead, as you do.
- **Typography scale:** display / headline / title / body / label × large/medium/small.
- **Material Theme Builder** (web tool) generates full schemes from a seed color.

---

## 3. Custom tokens with CompositionLocal

When Material's slots aren't enough (your `MedicaTheme.colors.fillMedium`, `primaryTint`, spacing),
add your own locals:

```kotlin
@Immutable
data class MedicaSpacing(val small: Dp = 8.dp, val medium: Dp = 16.dp, val large: Dp = 24.dp)

val LocalMedicaSpacing = staticCompositionLocalOf { MedicaSpacing() }
val LocalMedicaColors = staticCompositionLocalOf<AppColors> { error("No MedicaTheme provided") }

object MedicaTheme {
    val colors: AppColors @Composable @ReadOnlyComposable get() = LocalMedicaColors.current
    val spacing: MedicaSpacing @Composable @ReadOnlyComposable get() = LocalMedicaSpacing.current
}

@Composable
fun MedicaDesignTheme(colors: AppColors, content: @Composable () -> Unit) {
    CompositionLocalProvider(LocalMedicaColors provides colors) {
        MaterialTheme(colorScheme = colors.toMaterialScheme(), content = content)
    }
}
```

### `staticCompositionLocalOf` vs `compositionLocalOf`

| | `staticCompositionLocalOf` | `compositionLocalOf` |
|---|---|---|
| Reads tracked | no | yes, per reader |
| When the value changes | **the whole subtree** under the provider recomposes | only composables that **read** it recompose |
| Best for | values that **rarely change** (theme, colors per theme, spacing) | values that **change often** and are read by few |

Themes change rarely (dark mode toggle), so `static` is right and cheaper on every read.

**Don't overuse CompositionLocals.** They're implicit dependencies. Use them for cross-cutting
*ambient* values (theme, locale, haptics, reduce motion). Don't use them for screen data or
ViewModels, which should be explicit parameters.

---

## 4. Component API design (the Compose API guidelines)

Google's **Compose API guidelines** (in the AndroidX repo) define how components should look.
Key rules:

1. **Name in PascalCase as a noun:** `PrimaryButton`, not `primaryButton` or `ButtonView`.
2. **Parameter order:** required params, then **`modifier: Modifier = Modifier`** (first optional
   param), then other optional params, then a trailing `content` lambda.
3. **Exactly one `modifier`** parameter, applied to the **root** element, and only once.
4. **Slots over many parameters:** take `@Composable` lambdas for content areas (icon, title,
   trailing) instead of `iconRes: Int`, `title: String`, `trailingText: String`…

   ```kotlin
   @Composable
   fun AppSettingsRow(
       title: String,
       modifier: Modifier = Modifier,
       leading: @Composable (() -> Unit)? = null,
       trailing: @Composable RowScope.() -> Unit = {},
       onClick: (() -> Unit)? = null,
   )
   ```

5. **`XxxDefaults` objects** for default values and colors, so callers can customize part of them:

   ```kotlin
   object PrimaryButtonDefaults {
       val Height = 50.dp
       @Composable fun colors(container: Color = MaterialTheme.colorScheme.primary, …) = PrimaryButtonColors(…)
   }
   ```

6. **Color classes** (`ButtonColors`) instead of one parameter per color. Resolve state-dependent
   colors (enabled/disabled) inside.
7. **Stateless by default**, with state hoisted (`checked` + `onCheckedChange`). Offer a
   `rememberXState()` for complex components.
8. **Accessibility built in:** roles, minimum touch target (`minimumInteractiveComponentSize()`),
   `contentDescription` params for icon-only components.
9. Avoid boolean "mode" parameters that change the whole component (`isOutlined = true`). Make
   separate components (`PrimaryButton`, `SecondaryButton`).
10. Don't emit **multiple root layouts**. A component emits one UI element.

---

## 5. Versioning a component library

`newdesign` is published as an AAR and consumed at a fixed version. Treat it like a public library.

### Semantic versioning
- **MAJOR**: breaking source or binary changes.
- **MINOR**: new components and parameters (with compatible overloads).
- **PATCH**: bug fixes, no API change.

Your recent changes added parameters to `BottomActionBar`, `InfoNote` and `AppIconBlob`. Source
compatible, **binary incompatible** for already-compiled consumers. Strictly, that's a major (or a
minor with hidden overloads kept).

### Binary Compatibility Validator

```kotlin
plugins { id("org.jetbrains.kotlinx.binary-compatibility-validator") version "0.16.3" }
```

- `./gradlew apiDump` writes `api/newdesign.api` (the public ABI). Commit it.
- `./gradlew apiCheck` (part of `check`) fails when the ABI changes unexpectedly.
- Reviewers see API changes as a diff of the `.api` file in the PR.
- This plugin is in maintenance mode. The Kotlin Gradle plugin has built-in `abiValidation`, still
  experimental (https://kotlinlang.org/docs/gradle-binary-compatibility-validation.html).

### Keeping compatibility when adding parameters

```kotlin
@Composable
fun InfoNote(text: String, modifier: Modifier = Modifier, textStyle: TextStyle = DefaultStyle) { … }

@Deprecated("Binary compatibility", level = DeprecationLevel.HIDDEN)
@Composable
fun InfoNote(text: String, modifier: Modifier = Modifier) = InfoNote(text, modifier, DefaultStyle)
```

### Depending on volatile APIs

Wrapping Material3 components whose signatures change between versions exposes you to binary
breaks when consumers use a newer Material3. Options:
- align versions (use a BOM in both projects),
- implement low-level pieces yourself (your custom `StepTrack`),
- build `newdesign` and the apps together (a composite build) so they always compile against the
  same versions.

---

## 6. Documentation and previews

- **Multipreview annotations** (your `@ProPreviews`, `@MedicaPreviews`): one annotation renders
  EN/AR × light/dark.
- `@PreviewParameter` for data variations (long names, empty states).
- `@PreviewFontScale`, `@PreviewLightDark`, `@PreviewScreenSizes`, `@PreviewDynamicColors`
  (built-in multipreviews).
- A **catalog app** (or a "gallery" screen) showing every component in every state. It doubles as
  manual QA and a screenshot test source (Phase 6).
- KDoc for each public component: purpose, slots, accessibility notes.

---

## 7. Theming beyond colors

- **Shapes:** small/medium/large corner tokens. Your `ControlShape`, `SmallShape`, `CardShape`.
- **Elevation and shadows:** Material 3 uses tonal elevation (surface color shifts) more than
  shadows.
- **Motion tokens:** standard durations and easings (Material's `MotionScheme` in recent M3
  versions).
- **Iconography:** one icon set, consistent sizes (20/24dp), auto-mirrored for RTL.
- **Haptics:** a `LocalAppHaptics` with semantic haptic types (your `AppHaptic`).
- **Accessibility settings as theme inputs:** text scale, high contrast and reduce motion, all
  provided at the root as you implemented with `ProvideProAccessibility`.

---

## Pitfalls

1. Raw colors and dimensions in components instead of tokens.
2. `compositionLocalOf` for rarely-changing values (or `static` for frequently-changing ones).
3. CompositionLocals used to pass screen data.
4. Components with many config parameters instead of slots.
5. Multiple `modifier` params, or applying the modifier to a non-root element.
6. Adding parameters to published components without a compatibility strategy.
7. No ABI tracking for a shared library.
8. Previews only in light, English, default font size.

---

## Interview questions

1. What's the difference between reference and semantic tokens? Why does it matter for dark mode
   and high contrast?
2. How would you add custom design tokens beyond Material?
3. `staticCompositionLocalOf` vs `compositionLocalOf`?
4. What are the main rules of the Compose component API guidelines?
5. Why use slots instead of string/icon parameters?
6. What's the role of `XxxDefaults` objects?
7. How do you version a component library? What breaks binary compatibility?
8. How would you prevent accidental API breaks in CI?

---

## Exercises

1. **ABI tracking.** Add the Binary Compatibility Validator to `newdesign` (on a branch). Run
   `apiDump`, then change a component parameter and see `apiCheck` fail. Fix it with a hidden
   overload.
2. **API review.** Review 10 `newdesign` components against the API guidelines (modifier position,
   slots, defaults objects, accessibility). Write findings and fix three.
3. **Spacing tokens.** Introduce `MedicaTheme.spacing` and replace hard-coded `16.dp`/`12.dp` in
   five components.
4. **Catalog.** Build a gallery screen listing every component with all states. Add it to the
   debug build only.
5. **Design a `Banner` component** from scratch following every guideline (slots: icon, title,
   actions; Defaults object; colors class; previews for EN/AR, light/dark, font scale 2).

---

## Resources (with what you'll learn there)

### Official documentation
- **Material Design 3 in Compose**: https://developer.android.com/develop/ui/compose/designsystems/material3
  - Color schemes, dynamic color, typography, shapes, and migrating from M2.
- **Custom design systems in Compose**: https://developer.android.com/develop/ui/compose/designsystems/custom
  - Extending Material vs replacing it.
  - Building your own theme object with CompositionLocals (exactly your MedicaTheme pattern).
- **Locally scoped data with CompositionLocal**: https://developer.android.com/develop/ui/compose/compositionlocal
  - Static vs dynamic locals, when NOT to use them, alternatives.
- **Compose API guidelines (component guidelines)**: https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-component-api-guidelines.md
  - The full rulebook used by the Compose team: naming, parameters, slots, Defaults, state, and
    accessibility. **Read all of it.**
- **Compose API guidelines (general)**: https://android.googlesource.com/platform/frameworks/support/+/androidx-main/compose/docs/compose-api-guidelines.md
  - Naming conventions for composables vs regular functions, singletons, and more.
- **Material 3 design kit and color system**: https://m3.material.io/styles/color/system/overview
  - Color roles, tonal palettes, and accessibility contrast built into the role pairs.
- **Material Theme Builder**: https://material-foundation.github.io/material-theme-builder/
  - Generates light/dark schemes and Compose code from a seed or brand color.
- **Binary Compatibility Validator**: https://github.com/Kotlin/binary-compatibility-validator
  - Setup, `.api` file format, ignoring internal packages, and Kotlin/Native support.
- **Preview your UI**: https://developer.android.com/develop/ui/compose/tooling/previews
  - Multipreview annotations, PreviewParameter, built-in preview groups.

### Articles and talks (search by exact title)
- **"Building design systems with Compose"**, Google I/O 2023 talk
  - Token layering, custom themes, and how the Compose team built Material on top of foundation.
- **"Designing a component API in Jetpack Compose"**, Louis Pullen-Freilich (Compose team), Android
  Dev Summit
  - Slots, Defaults, state hoisting and API evolution, by the person who wrote the guidelines.
- **"Jetpack Compose Theming"**, Nick Butcher & Chris Banes posts (Medium / chrisbanes.me)
  - Real-world custom theming examples (Owl, Jetsnack samples) and their trade-offs.
- **"Semantic Versioning 2.0.0"**: https://semver.org
  - The exact rules for MAJOR.MINOR.PATCH and pre-release tags.
- **"Evolving Kotlin libraries without breaking clients"**, Kotlin docs "Backward compatibility
  guidelines for library authors"
  - All the binary/source compatibility rules with Kotlin-specific examples.

---

## Checklist

- [ ] I added ABI tracking to a copy of newdesign
- [ ] I reviewed 10 components against the API guidelines
- [ ] I built a catalog screen
- [ ] I can explain static vs dynamic composition locals
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
