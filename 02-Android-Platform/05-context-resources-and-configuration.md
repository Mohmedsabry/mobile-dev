# Context, Resources and Configuration

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** files 01–02

## Why it matters

`Context` is the most used and most misused object in Android. Memory leaks, wrong themes (dark
mode not applied), wrong language after switching locale, dialogs crashing with `BadTokenException`
and wrong text sizes all trace back to using the wrong Context or misunderstanding resources and
`Configuration`. Your apps support EN/AR/FR, RTL, dark mode and custom text scaling, so this is
daily work for you.

---

## 1. What a Context is

`Context` is an interface to the application environment. It's how you reach:
- resources (strings, colors, dimensions, drawables) **resolved for the current configuration**,
- system services (`getSystemService`),
- starting activities and services, sending broadcasts,
- files, databases, SharedPreferences,
- the theme.

The class hierarchy:

```
Context (abstract)
└── ContextWrapper (delegates everything to a "base" context)
    ├── Application
    ├── Service
    └── ContextThemeWrapper (adds a theme)
        └── Activity
```

`ContextImpl` is the real implementation. All the others **wrap** a base context, and `attachBaseContext()`
is where that base is set (and where per-app locale libraries used to hook in).

---

## 2. Which Context to use

| Task | Application context | Activity context |
|---|---|---|
| Long-lived objects (repositories, singletons, DataStore, Room, WorkManager) | ✅ **must** | ❌ leaks the Activity |
| Inflating UI / themed resources (colors from the theme, dark mode) | ❌ wrong theme | ✅ |
| Showing a dialog | ❌ `BadTokenException` (no window token) | ✅ |
| Starting an Activity | ⚠️ needs `FLAG_ACTIVITY_NEW_TASK` | ✅ |
| System services | ✅ mostly | ✅ |
| Strings in the current language | ⚠️ may have the old locale with some locale setups | ✅ |

**The golden leak rule:** never store an Activity (or View, or Fragment) Context in anything that
lives longer than the Activity: singletons, `companion object`s, ViewModels, static fields,
long-running coroutines, callbacks registered with system services.

```kotlin
// ❌ leaks the Activity forever
object ImageCache { lateinit var context: Context }

// ✅
class ImageCache @Inject constructor(@ApplicationContext private val context: Context)
```

Hilt's `@ApplicationContext` qualifier makes the intent explicit. `AndroidViewModel` gives an
`Application`. A plain ViewModel should not hold any Context at all. If you need strings in a
ViewModel, return resource IDs (or a `UiText` sealed type) and resolve them in the UI.

```kotlin
sealed interface UiText {
    data class Raw(val value: String) : UiText
    data class Res(@StringRes val id: Int, val args: List<Any> = emptyList()) : UiText
}
@Composable fun UiText.asString(): String = when (this) {
    is UiText.Raw -> value
    is UiText.Res -> stringResource(id, *args.toTypedArray())
}
```

That keeps ViewModels testable and makes text react to language changes.

### Context in Compose

`LocalContext.current` is **not always an Activity**. Inside dialogs, previews and some hosting
setups it's a `ContextWrapper`. Unwrap it with the `findActivity()` loop (file 04) when you need
the Activity. Don't cast directly.

---

## 3. Resources and qualifiers

Resources live in `res/` folders with **qualifiers** that select the best match for the current
`Configuration`:

```
values/               default (English in your apps)
values-ar-rEG/        Arabic (Egypt)
values-fr-rFR/        French (France)
values-night/         dark theme
values-sw600dp/       smallest width ≥ 600dp (tablets)
drawable-xxhdpi/      density bucket
layout-land/          landscape (Views)
values-ldrtl/         RTL layout direction
values-v31/           API level 31+
```

### How the best match is chosen

Android eliminates resource folders that **contradict** the configuration, then picks by qualifier
**precedence order**. Roughly:
MCC/MNC → **locale** → layout direction → smallest width → available width/height → screen size →
aspect → round → color gamut → HDR → orientation → UI mode → **night mode** → density → touchscreen →
keyboard → navigation → **API version**.

A qualifier earlier in the list wins over later ones. If nothing matches, the default (unqualified)
folder is used. That's why **every string must exist in `values/`**, or the app crashes in
languages that lack it.

### Locale fallback (Android 7+)

Android 7 added **locale fallback chains**: a device set to `ar-SA` can use `values-ar/` if
there's no `values-ar-rSA/`. But your apps use `values-ar-rEG/` **only**. A user on `ar-SA`
falls back to `values/` (English), because `ar-rEG` isn't a parent of `ar-SA`. Consider adding a
generic `values-ar/` or making `ar-rEG` the generic one.

### Density and units

| Unit | Meaning |
|---|---|
| `px` | physical pixels |
| `dp` | density-independent pixel: 1dp = 1px at 160 dpi (mdpi); `px = dp × (dpi / 160)` |
| `sp` | scale-independent pixel: like dp, but **also scaled by the user's font size setting** |

Density buckets: ldpi 120, mdpi 160, hdpi 240, xhdpi 320, xxhdpi 480, xxxhdpi 640.

**Always `sp` for text, `dp` for everything else.** Avoid `sdp`/`ssp` libraries. They scale by
screen width, ignore the user's font preference, and break accessibility (your `CLAUDE.md` already
bans them).

---

## 4. Font scaling, including Android 14 nonlinear scaling

The user chooses a font size in Settings (`Configuration.fontScale`, for example 1.0, 1.15, 1.3,
up to **2.0 on Android 14+**).

Before Android 14, scaling was **linear**: `px = sp × fontScale × density`. Big titles at 200%
became enormous.

**Android 14 introduced nonlinear font scaling.** Small text scales fully, while large text scales
less, so 24sp text doesn't simply double. It's implemented with a `FontScaleConverter`, a lookup
table from sp to dp for each scale.

What this means in code (you hit this in the accessibility work):
- `Configuration.fontScale` alone no longer tells you the final size.
- Use `TypedValue.applyDimension(COMPLEX_UNIT_SP, …)` (Views) or Compose's `Density.toPx()` /
  `toDp()` on `TextUnit`. They use the converter.
- Creating `Density(density, fontScale)` yourself in Compose drops the converter. You get linear
  scaling again. That's why the in-app text-size feature had to delegate `TextUnit.toDp()` to the
  original density.
- Line heights in sp are also converted nonlinearly. Using sp for `lineHeight` keeps it
  proportional.

### Designing for large text
- Never fix the height of anything containing text. Use `heightIn(min = …)`.
- Allow wrapping (`maxLines` > 1), or stack label/value vertically when they don't fit.
- Test at 200% on Android 14+, and at 130% on older versions.

---

## 5. Per-app language (Android 13+, with AppCompat backport)

```xml
<!-- res/xml/locales_config.xml -->
<locale-config xmlns:android="http://schemas.android.com/apk/res/android">
    <locale android:name="en" />
    <locale android:name="ar-EG" />
    <locale android:name="fr-FR" />
</locale-config>
<!-- AndroidManifest application: android:localeConfig="@xml/locales_config" -->
```

```kotlin
// Works on all API levels with AppCompat 1.6+
AppCompatDelegate.setApplicationLocales(LocaleListCompat.forLanguageTags("ar-EG"))
val current = AppCompatDelegate.getApplicationLocales()
```

- On Android 13+ the system stores the choice, and it appears in **Settings → App languages**.
- On older versions AppCompat stores it if you add the `AppLocalesMetadataHolderService` with
  `autoStoreLocales=true` in the manifest.
- Setting it **recreates activities** with the new configuration.
- AGP 8.1+ can **generate `locales_config.xml` automatically**
  (`androidResources { generateLocaleConfig = true }`, plus `resources.properties` with
  `unqualifiedResLocale=en`).

This replaces the old hacks: overriding `attachBaseContext` with a custom `createConfigurationContext`
and storing the language in SharedPreferences.

---

## 6. RTL and bidirectional text

- Enable `android:supportsRtl="true"`. Compose mirrors layouts automatically with
  `LocalLayoutDirection`.
- Use **start/end**, not left/right (`padding(start = …)`, `Alignment.Start`, `TextAlign.Start`).
  Compose's `absoluteOffset`/`AbsoluteAlignment` are the exceptions for cases that must not mirror.
- Mirror directional icons (back arrows, chevrons): `Icons.AutoMirrored.*` in Compose, or
  `android:autoMirrored="true"` on vector drawables.
- Don't mirror: media playback controls, clocks, graphs over time (debatable), logos, phone
  numbers.
- **Bidi text:** mixing Arabic with Latin text or numbers can reorder punctuation unexpectedly. Use
  `BidiFormatter.getInstance().unicodeWrap(text)` (or the Unicode isolates U+2066–U+2069) for
  user-provided names inside localized strings.
- **Numbers:** `NumberFormat.getInstance(locale)` uses Arabic-Indic digits (٠١٢) in some Arabic
  locales. Decide deliberately per field: phone numbers and IDs are often better in Western digits.

---

## 7. Configuration in Compose

| Compose local | Source |
|---|---|
| `LocalConfiguration.current` | the Activity's `Configuration` (locale, orientation, screen size, font scale, uiMode) |
| `LocalDensity.current` | density + fontScale (+ converter) |
| `LocalLayoutDirection.current` | LTR/RTL |
| `isSystemInDarkTheme()` | `uiMode` night bits |
| `LocalContext.current` | context (may be a wrapper) |
| `LocalWindowInfo` / `currentWindowAdaptiveInfo()` | window size class for adaptive layouts |

Reading `LocalConfiguration.current` subscribes the composable to configuration changes: it
recomposes when the configuration changes. For screen size, prefer **window size classes** over raw
`screenWidthDp`. They reflect the *window*, which can be smaller than the screen in split screen.

---

## 8. Strings, plurals and formatting

```xml
<string name="appointments_count">You have %1$d appointments with %2$s</string>
<plurals name="appointments">
    <item quantity="zero">No appointments</item>   <!-- used by Arabic, ignored by English -->
    <item quantity="one">%d appointment</item>
    <item quantity="two">%d appointments</item>    <!-- Arabic has a dual form -->
    <item quantity="few">%d appointments</item>
    <item quantity="many">%d appointments</item>
    <item quantity="other">%d appointments</item>
</plurals>
```

```kotlin
pluralStringResource(R.plurals.appointments, count, count)   // Compose
```

- **Arabic uses all six plural categories** (zero, one, two, few, many, other). English uses only
  one/other. Translators must fill all of them for Arabic.
- Never concatenate localized strings (`getString(R.string.hello) + name`). Word order differs
  between languages. Use placeholders with positions (`%1$s`).
- Format dates with `DateTimeFormatter.ofLocalizedDate(FormatStyle.MEDIUM).withLocale(locale)`,
  or `DateFormat.getBestDateTimePattern(locale, "dMMMy")`. Don't hardcode patterns like
  `"dd/MM/yyyy"`.

---

## Pitfalls

1. Storing Activity Context in singletons, ViewModels or long-lived callbacks.
2. Showing dialogs with the Application Context.
3. Missing default strings in `values/`.
4. `values-ar-rEG` only: users with other Arabic locales get English.
5. `sdp`/`ssp`: they ignore the user's font size.
6. Creating `Density(density, fontScale)` manually and losing nonlinear scaling.
7. Fixed heights around text.
8. Left/right instead of start/end. Not mirroring back arrows.
9. Concatenating translated strings. Missing Arabic plural forms.
10. Using `screenWidthDp` instead of window size classes.

---

## Interview questions

1. What's the difference between Application and Activity Context? Give a leak example.
2. Why does showing a dialog with the Application Context crash?
3. How does Android choose a resource among qualified folders? What's the precedence?
4. dp vs sp vs px? Why are `sdp`/`ssp` bad for accessibility?
5. What is nonlinear font scaling in Android 14? How does it affect custom density code?
6. How do you implement per-app language today on all API levels?
7. How do you handle RTL properly? What shouldn't be mirrored?
8. Why can't you concatenate translated strings? What's special about Arabic plurals?
9. How should a ViewModel provide text without holding a Context?

---

## Exercises

1. **Context leak hunt.** Add LeakCanary to a debug build of each app. Rotate and navigate through
   10 screens, then fix any Context leaks found.
2. **`UiText`.** Introduce a `UiText` sealed type in one ViewModel that currently passes strings or
   context. Write a unit test.
3. **Per-app language.** Implement language switching in MedicaLab with
   `AppCompatDelegate.setApplicationLocales` and auto-generated `locales_config`. Verify the
   **Settings → App languages** entry on Android 13+.
4. **Arabic fallback test.** Set a device to Arabic (Saudi Arabia) and open your app. Which strings
   appear? Fix it by adding `values-ar/`.
5. **Font scale math.** On an Android 14 device at 200%, measure the rendered height of 12sp, 16sp
   and 24sp text (Layout Inspector). Compare with linear scaling. Write down the ratios.
6. **Plurals.** Convert three "count" strings in the patient app to proper plurals with all six
   Arabic forms.

---

## Resources (with what you'll learn there)

### Official documentation
- **App resources overview / providing resources**: https://developer.android.com/guide/topics/resources/providing-resources
  - The complete qualifier table in **precedence order**.
  - Naming rules.
  - The best-match algorithm, step by step, with a worked example.
- **Localize your app**: https://developer.android.com/guide/topics/resources/localization
  - Default resources and why missing ones crash.
  - Testing locales, pseudolocales (`en-XA`, `ar-XB`) for finding hardcoded strings and RTL issues.
- **Per-app language preferences**: https://developer.android.com/guide/topics/resources/app-languages
  - `locales_config`, the AppCompat backport, automatic generation with AGP.
  - The Settings integration on Android 13+.
- **Resolution of locales (Android 7+)**: https://developer.android.com/guide/topics/resources/multilingual-support
  - How locale fallback chains work.
  - Why `values-ar-rEG` alone doesn't serve `ar-SA`.
- **Support different pixel densities**: https://developer.android.com/training/multiscreen/screendensities
  - The dp formula, density buckets, and why to use vector drawables.
- **Font scaling in Android 14 (nonlinear)**: https://developer.android.com/about/versions/14/features#non-linear-font-scaling
  - The 200% maximum, nonlinear scaling.
  - The guidance to always use sp and to convert with `TypedValue.applyDimension` / `TypedValue.deriveDimension`.
- **Support RTL in Compose / Views**: https://developer.android.com/training/basics/supporting-devices/languages#MirroringLayouts
  - Start/end attributes, mirroring rules, `BidiFormatter`.
- **Quantity strings (plurals)**: https://developer.android.com/guide/topics/resources/string-resource#Plurals
  - The six CLDR categories.
  - Why "zero" isn't used in English even if you define it.
- **Unicode CLDR plural rules**: https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html
  - The exact plural categories and numbers for Arabic, French and English.

### Articles and talks (search by exact title)
- **"Mastering Android context"**, freeCodeCamp
  - A clear walk through the Context hierarchy with leak examples and a table of which Context to
    use where.
- **"Locale changes and the AndroidViewModel antipattern"**, Jose Alcérreca, *Android Developers*
  (Medium)
  - Why ViewModels shouldn't hold Context or strings.
  - How locale changes produce stale text.
  - Returning resource IDs instead.
- **"Making your Android app accessible to everyone: Text scaling"**, *Android Developers*
  (Medium) / Android 14 font scaling posts
  - Practical tips for layouts that survive 200% text.
- **"Per-app language preferences"**, *Android Developers* blog (2022)
  - The motivation and migration from custom locale hacks.
- **Gabor Varadi, "Locale handling in Android"** posts (Medium)
  - The edge cases of `attachBaseContext` locale overrides, and why the new API is better.

---

## Checklist

- [ ] I can pick the right Context for any task and explain leaks
- [ ] I introduced UiText in a ViewModel
- [ ] I implemented per-app language with the official API
- [ ] I measured nonlinear font scaling on a device
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
