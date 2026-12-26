# Text Input and Forms: TextFieldState, Formatting, Autofill, Keyboard and RTL

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** files 02 (state), 04 (layouts) and 07 (accessibility and i18n) of this phase

## Why it matters

Forms are where users give you their data, and where they give up. Login, OTP, phone number, profile
and "add clinic" screens are all forms. Typical bugs are:
- the cursor jumps while typing,
- the keyboard covers the field or the button,
- an Arabic keyboard types `٠١٠` and validation rejects it,
- errors appear before the user has finished typing,
- a double tap submits twice.

---

## 1. Two APIs: value-based and state-based

| | Value-based (older) | State-based (newer) |
|---|---|---|
| Signature | `TextField(value, onValueChange)` | `TextField(state = rememberTextFieldState())` |
| Who holds the text | you, and you must write it back at once | `TextFieldState` |
| Filter input | inside `onValueChange` | `InputTransformation` |
| Format for display | `VisualTransformation` + `OffsetMapping` | `OutputTransformation` |
| Passwords | `PasswordVisualTransformation` | `SecureTextField` |

**Why the cursor jumps with the value-based API:** the keyboard sends an edit, and the field expects
the new `value` back immediately. If the text goes through a slow or asynchronous path (a repository,
a `Flow` with `debounce`, another dispatcher), the field is redrawn with old text. The state-based API
removes this problem, because the field edits its own state directly.

**Which to use:** state-based for new code, if your versions support it. The Material 3 state-based
overloads arrived in Material 3 1.4. If your components come from a shared library (such as
`newdesign`), check which Material 3 version the library was built with before switching.

```kotlin
@Composable
fun NameField(modifier: Modifier = Modifier) {
    val name = rememberTextFieldState()              // survives rotation and process death
    OutlinedTextField(
        state = name,
        label = { Text(stringResource(R.string.full_name)) },
        lineLimits = TextFieldLineLimits.SingleLine,
        modifier = modifier.fillMaxWidth(),
    )
}
```

### Reading and changing the text

```kotlin
state.text                                  // current text (observable)
state.setTextAndPlaceCursorAtEnd("Cairo")
state.edit { append("!") }                  // several changes as one edit
state.clearText()

// React to changes, for example search-as-you-type
LaunchedEffect(state) {
    snapshotFlow { state.text.toString() }
        .debounce(300)
        .distinctUntilChanged()
        .collectLatest(onSearch)
}
```

---

## 2. Filtering and formatting

- **`InputTransformation`** changes **what is stored**. Use it for limits and filters.
- **`OutputTransformation`** changes **only what is shown**. Use it for spaces and separators.

Keep stored data clean and format only for display. Then the ViewModel never has to strip spaces.

```kotlin
/** Keeps digits only and turns Arabic digits (٠١٢) into ASCII (012). */
object AsciiDigitsOnly : InputTransformation {
    override fun TextFieldBuffer.transformInput() {
        val current = asCharSequence().toString()
        val cleaned = current.mapNotNull { it.digitToIntOrNull() }.joinToString("")
        if (cleaned != current) replace(0, length, cleaned)
    }
}

/** Shows 01001234567 as "010 0123 4567". The stored text has no spaces. */
object EgyptPhoneFormat : OutputTransformation {
    override fun TextFieldBuffer.transformOutput() {
        if (length > 7) insert(7, " ")               // insert from the end, so indexes stay correct
        if (length > 3) insert(3, " ")
    }
}

OutlinedTextField(
    state = phone,
    inputTransformation = AsciiDigitsOnly.maxLength(11),
    outputTransformation = EgyptPhoneFormat,
    keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Phone, imeAction = ImeAction.Next),
)
```

**Watch out:**
- **Pasted numbers.** Users paste `+20 100 123 4567`. The filter above drops the `+`, then
  `maxLength` can reject or cut the rest. Decide what pasting should do, and test it.
- **`KeyboardType` is only a hint.** A number keyboard doesn't stop pasted letters. Always validate.
- **Don't hand-write rules for every country.** Phone lengths and prefixes change. Use Google's
  libphonenumber for international numbers, and treat the server as the final judge.

---

## 3. Keyboard, focus and insets

```kotlin
val passwordFocus = remember { FocusRequester() }

OutlinedTextField(
    state = email,
    keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Email, imeAction = ImeAction.Next),
    onKeyboardAction = { passwordFocus.requestFocus() },
)
OutlinedSecureTextField(
    state = password,
    keyboardOptions = KeyboardOptions(imeAction = ImeAction.Done),
    onKeyboardAction = { onSubmit() },
    modifier = Modifier.focusRequester(passwordFocus),
)
```

**Keep the field and the button visible:**

```kotlin
Column(
    Modifier
        .fillMaxSize()
        .imePadding()                                // before verticalScroll: the viewport shrinks
        .verticalScroll(rememberScrollState())
) { /* fields and button */ }
```

- With edge-to-edge, `imePadding()` handles the keyboard. If you also pad for the navigation bar,
  apply and consume insets in one place, or you get double padding.
- Hide the keyboard with `LocalSoftwareKeyboardController.current?.hide()` or
  `LocalFocusManager.current.clearFocus()`.
- Open the keyboard automatically only when typing is the screen's single purpose (search, OTP). Call
  `requestFocus()` from a `LaunchedEffect`, never directly in composition.
- Test with a hardware keyboard too: Tab, Shift+Tab and Enter should work.

---

## 4. Autofill and OTP

Autofill saves typing and reduces mistakes. Tell the system what each field means:

```kotlin
Modifier.semantics { contentType = ContentType.EmailAddress }
Modifier.semantics { contentType = ContentType.NewPassword }     // offers to generate and save
Modifier.semantics { contentType = ContentType.SmsOtpCode }
```

**OTP fields:** use **one** text field and draw the boxes yourself with a `decorator` on
`BasicTextField`. Six separate fields break paste, autofill, backspace and TalkBack. For reading the
SMS automatically, use the SMS Retriever or SMS User Consent API. Neither needs SMS permission.

---

## 5. Validation that helps

| When | What to check |
|---|---|
| while typing | only filter and limit; don't show new errors |
| when the field loses focus | format errors for that field, if it isn't empty |
| on submit | everything; move focus to the first field with an error |
| after an error is shown | re-check on every change, so the error disappears as soon as it's fixed |
| server response | map field errors to the same place as local ones |

Model errors as types, not strings, so the logic is testable and the UI can translate:

```kotlin
enum class PhoneError { Empty, TooShort, TooLong, WrongPrefix, AlreadyUsed }

data class AddPhoneUiState(
    val error: PhoneError? = null,
    val isSubmitting: Boolean = false,
)

fun submit(rawPhone: String) {
    if (_state.value.isSubmitting) return            // blocks double taps
    validator.validate(rawPhone)?.let { e -> _state.update { it.copy(error = e) }; return }
    _state.update { it.copy(isSubmitting = true, error = null) }
    viewModelScope.launch { /* call the API, map AlreadyUsed, set isSubmitting = false */ }
}
```

**Messages say how to fix the problem:** "Enter 11 digits, starting with 01" is better than "Invalid
phone number".

A submit button that stays disabled gives no reason. It's often better to keep it enabled and show the
errors on tap.

---

## 6. RTL and accessibility

- **Phone numbers, emails, codes and URLs are left-to-right, even in Arabic.** Without this, `+20 100`
  can appear as `100 20+`:

```kotlin
textStyle = LocalTextStyle.current.copy(textDirection = TextDirection.Ltr, textAlign = TextAlign.End)
```

  Follow your design for alignment. In an RTL layout, `TextAlign.End` is resolved from the text
  direction, so check the result in a preview.
- **Names and notes** can be Arabic or English. Use `TextDirection.Content`, so the first strong
  character decides.
- **Every field needs a real label.** A placeholder disappears when typing starts.
- **Errors need more than color.** Use `isError = true` plus `supportingText`, and check that TalkBack
  reads the message.
- Test at 200% font size: labels and errors must wrap, not cut off.

---

## 7. Security and testing

- **Passwords:** use the secure field. Don't save passwords in `rememberSaveable`, `SavedStateHandle`
  or logs.
- **Sensitive screens:** consider `FLAG_SECURE` to block screenshots (Phase 8).

```kotlin
@Test fun arabicDigits_areStoredAsAscii() {
    val state = TextFieldState()
    rule.setContent { BasicTextField(state, inputTransformation = AsciiDigitsOnly) }
    rule.onNode(hasSetTextAction()).performTextInput("٠١٠")
    assertEquals("010", state.text.toString())
}
```

Also test validation as plain unit tests, with a table of inputs: empty, short, long, wrong prefix,
spaces, pasted `+20`, Arabic digits.

---

## Pitfalls

- Sending the text through a repository or debounced Flow before showing it (cursor jumps).
- Storing formatted text, then stripping spaces everywhere.
- Trusting `KeyboardType.Number` as validation.
- Rejecting Arabic digits.
- Six separate fields for an OTP.
- Showing "invalid email" after the first letter.
- Placeholders instead of labels.
- Applying `imePadding()` twice in nested layouts.

---

## Interview questions

1. Why can the cursor jump in a value-based text field, and how does `TextFieldState` avoid it?
2. What is the difference between `InputTransformation` and `OutputTransformation`?
3. How do you keep the focused field and submit button visible above the keyboard?
4. When should a form show validation errors?
5. How would you build an accessible OTP field that supports paste and autofill?
6. How do you handle phone numbers in an Arabic, right-to-left layout?
7. How do you prevent double submission?

---

## Exercises

1. **Phone field.** Build a phone field with Arabic-digit support, display formatting and typed errors.
   Compare its behavior with Pro's current add-phone screen.
2. **Paste test.** List 8 ways a user could paste an Egyptian number, and write a test for each.
3. **Form flow.** Build a 4-field profile form where Next moves focus, Done submits, and a failed
   submit focuses the first error.
4. **OTP.** Build a 6-digit OTP with a single field and a custom decorator. Test paste, backspace and
   TalkBack.
5. **Preview matrix.** Preview the form in EN/AR, light/dark and 200% font size, and fix what breaks.

---

## Resources (with what you'll learn there)

### Official documentation
- **Configure text fields**: https://developer.android.com/develop/ui/compose/text/user-input
  - `TextFieldState`, styling, line limits, and input and output transformations.
- **Migrate to state-based text fields**: https://developer.android.com/develop/ui/compose/text/migrate-state-based
  - Side-by-side changes from `value`/`onValueChange`.
- **Autofill in Compose**: https://developer.android.com/develop/ui/compose/text/autofill
  - Content types, and saving credentials.
- **Focus in Compose**: https://developer.android.com/develop/ui/compose/touch-input/focus
  - Focus order, `FocusRequester` and keyboard navigation.
- **Keyboard (IME) animations**: https://developer.android.com/develop/ui/compose/system/keyboard-animations
  - `imePadding` and moving content with the keyboard.
- **libphonenumber**: https://github.com/google/libphonenumber
  - Parsing, validating and formatting international phone numbers.

### Articles (search by exact title)
- **"Effective state management for TextField in Compose"** (Android Developers, Medium)
  - Why asynchronous state breaks typing.

---

## Checklist

- [ ] I can explain both text field APIs and choose one for a project
- [ ] I store clean data and format only for display
- [ ] My forms handle the keyboard, focus and insets correctly
- [ ] I use autofill content types and a single-field OTP
- [ ] Errors appear at the right time and explain the fix
- [ ] My forms work in Arabic, with TalkBack, and at 200% font size

## My notes

_Write your 5-line summary here after finishing the file._
