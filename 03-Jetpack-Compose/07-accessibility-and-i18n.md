# Accessibility and Internationalization in Compose

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01–06

## Why it matters

MedicaProf is a **health app**. Its users include older people, people with low vision, and
people with motor impairments. Accessibility is part of the product, and in many markets it's a
legal requirement:
- the EU's **European Accessibility Act** applies from June 2025,
- the US ADA is applied to apps through lawsuits.

You also ship in **English, Arabic (RTL) and French**, so i18n mistakes are visible to real users
every day.

You've already done real work here (text size, high contrast, reduce motion, large-font layout
fixes). This file gives you the full theory behind it.

---

## 1. How accessibility services see Compose: the semantics tree

Compose builds a second tree alongside the UI: the **semantics tree**. TalkBack, Switch Access,
Voice Access, autofill and UI tests all read it.

Each node can carry:
- `contentDescription`, `text`, `stateDescription`,
- `role` (Button, Checkbox, Switch, Tab, Image, DropdownList…),
- actions (`onClick`, `onLongClick`, `customActions`, `scrollBy`, `setProgress`…),
- `heading()`, `selected`, `toggleableState`, `disabled()`, `error(…)`,
- `progressBarRangeInfo`, `collectionInfo` / `collectionItemInfo`,
- `liveRegion`, `paneTitle`, `traversalIndex`, `isTraversalGroup`, `testTag`.

High-level components (`Button`, `Checkbox`, `clickable`, `toggleable`, `Text`) fill these in
automatically. Custom components drawn with `Canvas` or `pointerInput` **have no semantics** until
you add them.

### Merging

```kotlin
Row(Modifier.clickable { open(doctor) }) {   // clickable merges descendants by default
    AsyncImage(…, contentDescription = null)  // decorative: null
    Column {
        Text(doctor.name)
        Text(doctor.specialty)
    }
}
// TalkBack reads: "Dr. Sara Ali, Cardiology, double-tap to activate"
```

- `Modifier.semantics(mergeDescendants = true) { }` groups non-clickable content (a card read as
  one item).
- `Modifier.clearAndSetSemantics { contentDescription = "…" }` replaces the children's semantics
  with a custom summary. Use it for complex visuals like charts or your `ProgressRing`.
- Inspect the tree in tests with `composeTestRule.onRoot().printToLog("SEM")` (merged) or
  `onRoot(useUnmergedTree = true)`.

---

## 2. The practical checklist

### Labels
- Every meaningful icon or image gets a `contentDescription`, **localized** (`stringResource`).
- Decorative images get `contentDescription = null`.
- Icon-only buttons: the description says the **action** ("Add allergy"), not the icon ("Plus").
- Don't put the role in the label ("Save button"). TalkBack already says "button".

### Touch targets
- Minimum **48×48 dp** (Material). WCAG 2.2 AA requires at least 24×24 CSS px (2.5.8).
- `Modifier.minimumInteractiveComponentSize()` expands the touch area without changing the visual
  size. Material components apply it automatically.

### Roles and states

```kotlin
Row(
    Modifier
        .toggleable(value = enabled, role = Role.Switch, onValueChange = onToggle)  // role + state
        .padding(16.dp)
) { … }

Box(Modifier.semantics {
    role = Role.Button
    stateDescription = if (expanded) expandedLabel else collapsedLabel
    onClick(label = toggleLabel) { onToggle(); true }   // label: "double-tap to <label>"
})
```

### Headings and structure
- `Modifier.semantics { heading() }` on section titles, so TalkBack users can jump between
  headings.
- `paneTitle` for sheets and dialogs, so their appearance is announced.
- `isTraversalGroup` + `traversalIndex` to fix reading order when the visual layout confuses it
  (for example a floating action bar read before the content).

### Custom controls (your slider)

```kotlin
Modifier.semantics {
    progressBarRangeInfo = ProgressBarRangeInfo(current = step.toFloat(), range = 0f..4f, steps = 3)
    setProgress { target -> onStepChange(target.roundToInt()); true }
    stateDescription = labels[step]          // "Large" instead of "75 percent"
}
```

### Dynamic content
- `liveRegion = LiveRegionMode.Polite` announces changes (form errors, "3 results").
  `Assertive` interrupts, so keep it for urgent things.
- `error("Phone number is invalid")` on text fields: TalkBack reads it with the field.
- Snackbars are announced automatically; custom toasts aren't.

### Custom actions instead of hidden gestures

```kotlin
Modifier.semantics {
    customActions = listOf(
        CustomAccessibilityAction(cancelLabel) { onCancel(); true },
        CustomAccessibilityAction(rescheduleLabel) { onReschedule(); true },
    )
}
```

Swipe-to-reveal actions are invisible to TalkBack users unless you expose them like this.

---

## 3. Visual accessibility

- **Contrast (WCAG 1.4.3):** 4.5:1 for normal text, 3:1 for large text (≥18pt or 14pt bold).
  Non-text UI (icons, field borders, focus indicators) needs 3:1 (1.4.11). Your high-contrast mode
  goes beyond that.
- **Don't use color alone** (1.4.1): an error needs an icon or text too, not just a red border.
- **Text scaling (1.4.4):** support at least 200%.
  - Android 14+ goes up to 200% with **nonlinear scaling**: large text grows less than small text.
  - Use `sp` for text.
  - Never wrap text in a fixed `height`.
  - Never build `Density(density, fontScale)` manually: it drops the nonlinear
    `FontScaleConverter` (your `ScaledDensity` fix).
  - Test at 200%, ideally with your in-app text size on top.
- **Reflow:** content works without two-dimensional scrolling at large sizes. Wrap or stack
  instead (your `DetailsLine` fit-or-stack pattern).
- **Reduce motion** (file 05).
- **Dark theme** isn't an accessibility feature by itself, but many low-vision users rely on it.

---

## 4. Testing accessibility

| Tool | What it finds |
|---|---|
| **TalkBack** (manual) | reading order, labels, focus traps, actions. Nothing replaces it |
| **Accessibility Scanner** app | touch targets, contrast, missing labels on real screens |
| **Compose UI tests** with semantics matchers | regressions: `onNodeWithContentDescription`, `assert(hasRole(...))` |
| **`enableAccessibilityChecks()`** (Compose UI test 1.8+, Espresso ATF) | runs ATF checks automatically during tests |
| **Paparazzi/Roborazzi screenshots** at font scale 2 + RTL | layout breakage |
| **Android Studio Layout Inspector** | shows semantics properties of selected nodes |
| **Play Console pre-launch report** | automated accessibility suggestions |

Learn TalkBack gestures:
- swipe right/left: next/previous item,
- double-tap: activate,
- two-finger swipe: scroll,
- **reading controls** (swipe up/down) to navigate by headings.

Do a 10-minute TalkBack session on each key screen before a release.

---

## 5. Internationalization (i18n)

### Strings
- **All** user-visible text goes in `strings.xml`. That includes content descriptions, error
  messages and anything formatted.
- Use **placeholders**, not concatenation:
  `<string name="appointment_with">Appointment with %1$s on %2$s</string>`. Word order differs
  between languages.
- **Plurals:** `<plurals>` with `pluralStringResource(R.plurals.x, count, count)`. Arabic has
  **six plural categories** (zero, one, two, few, many, other). English has two. Never write
  `if (n == 1)`.
- **Context for translators:** add `description` comments and `translatable="false"` for
  non-translatable strings (brand names).
- `tools:ignore="MissingTranslation"` hides problems. Prefer Lint's `MissingTranslation` as an
  error.
- **Per-app language** (Android 13+, `AppCompatDelegate.setApplicationLocales` backported) plus
  `locales_config.xml`: users pick the app language in system settings.

### RTL (Arabic)
- Declare `android:supportsRtl="true"`. Compose mirrors layouts automatically through
  `LocalLayoutDirection`.
- Use **start/end**, not left/right: `padding(start =)`, `Alignment.Start`, `TextAlign.Start`,
  `placeRelative`.
- **Directional icons** (back arrows, chevrons, "send") must mirror:
  `Icons.AutoMirrored.Filled.ArrowBack`, or `Modifier.graphicsLayer { scaleX = -1f }` when
  `LayoutDirection.Rtl`. **Don't mirror** clocks, media "play" controls, checkmarks, logos or
  graphs with a time axis (time often runs left to right even in Arabic UIs; follow your design
  team).
- **Bidirectional text:** mixing Arabic with numbers, phone numbers or Latin names can reorder
  weirdly. Use `BidiFormatter.getInstance().unicodeWrap(text)` or Unicode isolates
  (`⁨…⁩`) around inserted LTR content. Phone numbers often need to be forced LTR.
- **Digits:** Arabic locales may use Arabic-Indic digits (٠١٢٣). `String.format(locale, …)` and
  `NumberFormat` follow the locale. Decide per product whether dates, times and numbers use them,
  and stay consistent. Watch out for `String.format("%d")` without a locale (it uses the
  default locale, which may not be what you expect).

### Dates, times, numbers, units
- **Never** hand-format dates. Use `DateTimeFormatter.ofLocalizedDate(FormatStyle.MEDIUM)` or
  `DateTimeFormatter.ofPattern(DateFormat.getBestDateTimePattern(locale, "dMMMy"))`.
- 12h vs 24h: `DateFormat.is24HourFormat(context)`.
- Time zones: store UTC (`Instant`), display in the user's zone. Appointment apps live and die
  by this (Phase 5).
- Calendars: some users prefer the Hijri calendar. `android.icu.util.IslamicCalendar` exists if
  the product needs it.
- Numbers and currency: `NumberFormat.getCurrencyInstance(locale)`. Units: `MeasureFormat`
  (kg vs lb, cm vs ft).

### Text expansion
- French is about **15–30% longer** than English, German even more. Arabic can be shorter but
  taller (diacritics need line height).
- Never size buttons or tabs to English text. Test with **pseudo-locales**:
  - `en-XA` (accented and expanded) catches clipping,
  - `ar-XB` (fake RTL) catches mirroring bugs without knowing Arabic.
  - Enable them with `pseudoLocalesEnabled true` in the debug build type.

---

## 6. Previews and automation for i18n and a11y

```kotlin
@Preview(name = "EN light", locale = "en")
@Preview(name = "AR dark", locale = "ar-rEG", uiMode = UI_MODE_NIGHT_YES)
@Preview(name = "FR font 2x", locale = "fr", fontScale = 2f)
annotation class ProPreviews
```

That's what your `@ProPreviews` / `@ProScreenPreviews` do. Combine them with screenshot tests
(Phase 6) so every component is verified in EN/AR/FR × light/dark × font 1/2 on every PR.

---

## Pitfalls

1. Icon buttons without `contentDescription`, or descriptions hard-coded in English.
2. Custom gesture controls without semantics or actions.
3. Fixed heights around text, and ignoring 200% font scale.
4. Manual `Density(…)` that drops nonlinear font scaling.
5. Color-only error states.
6. Concatenated strings and `if (n == 1)` plurals.
7. `left`/`right` padding, `place` instead of `placeRelative`, non-mirrored back arrows.
8. Phone numbers and Latin names broken inside Arabic sentences.
9. Hand-formatted dates and times, and local times stored instead of UTC.
10. Testing only in English, light mode, default font.

---

## Interview questions

1. What is the semantics tree? Who consumes it?
2. When do you use `mergeDescendants` vs `clearAndSetSemantics`?
3. How do you make a custom slider accessible?
4. What are WCAG's contrast and text-resize requirements?
5. What's nonlinear font scaling, and how can you accidentally break it?
6. How do you handle plurals correctly in Arabic?
7. What must and must not be mirrored in RTL?
8. How do you test accessibility automatically and manually?
9. What are pseudo-locales?
10. How would you display appointment times correctly across time zones?

---

## Exercises

1. **TalkBack audit.** Go through the patient app's booking flow with TalkBack only (screen
   curtain on: three-finger triple tap). Log every problem and fix the top five.
2. **Automatic checks.** Enable accessibility checks in Compose UI tests and run them on five
   screens.
3. **Plurals.** Find every count string ("3 appointments", "2 days") in both apps and convert them
   to `<plurals>` with all six Arabic forms.
4. **Pseudo-locales.** Enable `en-XA` and `ar-XB` in debug and fix the clipping and mirroring bugs
   you find.
5. **Bidi.** Test doctor names in Latin script, phone numbers and dates inside Arabic strings. Fix
   them with `BidiFormatter`.
6. **Custom actions.** Add custom accessibility actions to appointment cards (cancel,
   reschedule).

---

## Resources (with what you'll learn there)

### Official documentation
- **Accessibility in Compose**: https://developer.android.com/develop/ui/compose/accessibility
  - The semantics model, key APIs, merging, traversal order, and testing.
- **Semantics in Compose**: https://developer.android.com/develop/ui/compose/accessibility/semantics
  - Every semantics property, merged vs unmerged trees, and how tests and TalkBack read them.
- **Accessibility API defaults and customization**: https://developer.android.com/develop/ui/compose/accessibility/api-defaults
  - What Material components provide automatically and how to customize roles, actions and states.
- **Make apps more accessible (Android guide)**: https://developer.android.com/guide/topics/ui/accessibility/apps
  - Platform principles: labels, touch targets, contrast, and custom actions.
- **Test your app's accessibility**: https://developer.android.com/guide/topics/ui/accessibility/testing
  - Manual testing with TalkBack/Switch Access, Accessibility Scanner, and automated ATF checks.
- **Font scaling / nonlinear font scaling**: https://developer.android.com/about/versions/14/features#non-linear-font-scaling
  - What changed in Android 14, why `sp` matters, and the `TypedValue.deriveDimension` APIs.
- **WCAG 2.2 quick reference**: https://www.w3.org/WAI/WCAG22/quickref/
  - Every success criterion with techniques. Filter by level AA.
- **Mobile accessibility (W3C)**: https://www.w3.org/TR/mobile-accessibility-mapping/
  - How WCAG maps to mobile: touch targets, orientation, gestures.
- **Localize your app**: https://developer.android.com/guide/topics/resources/localization
  - Resource qualifiers, plurals, placeholders, translator context, testing locales.
- **Support different languages and cultures / RTL**: https://developer.android.com/training/basics/supporting-devices/languages
  - RTL mirroring, bidi text, and what not to mirror.
- **Per-app language preferences**: https://developer.android.com/guide/topics/resources/app-languages
  - The `locales_config`, the AppCompat API and system settings integration.
- **Material Design: Bidirectionality**: https://m3.material.io/foundations/layout/understanding-layout/bidirectionality-rtl
  - Visual rules for mirroring icons, layouts, and time-based graphics.
- **Unicode CLDR plural rules**: https://www.unicode.org/cldr/charts/latest/supplemental/language_plural_rules.html
  - The exact plural categories and rules for Arabic, French and every other language.

### Articles and talks (search by exact title)
- **"Accessibility in Jetpack Compose"**, Android Dev Summit / Google I/O talk (Compose a11y team)
  - Semantics, merging and testing, with live TalkBack demos.
- **"Accessibility for Android developers"**, Appt.org (https://appt.org/en/docs/android)
  - Per-topic guides (labels, focus, headings) with Compose and View code samples.
- **"The A11y Project checklist"**: https://www.a11yproject.com/checklist/
  - A practical, plain-language WCAG checklist. Web-oriented, but most items apply to apps.
- **"Falsehoods programmers believe about time"**, Noah Sussman (and the follow-up list)
  - Why time zone bugs happen: DST, offsets, day lengths.
- **"Supporting RTL in Android apps"**, *Android Developers* (Medium) and Airbnb engineering's
  RTL posts
  - Real-world mirroring decisions and bidi bugs in production.

---

## Checklist

- [ ] I did a full TalkBack audit of one flow and fixed the issues
- [ ] All count strings use plurals
- [ ] Pseudo-locales are enabled and clean
- [ ] I can explain the semantics tree and merging
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
