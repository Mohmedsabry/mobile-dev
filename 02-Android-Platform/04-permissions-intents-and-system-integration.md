# Permissions, Intents and System Integration

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01–03

## Why it matters

Permissions are one of the top reasons for **Play rejections** and **1-star reviews** ("why does a
clinic app want my location?"). Intents and deep links are how your app talks to the rest of the
phone: opening maps, sharing a PDF, receiving an appointment link from an SMS. Get them wrong and
you get crashes (`ActivityNotFoundException`), security holes (exported components), or links that
open in the browser instead of your app.

---

## 1. Permission types

| Type | Granted | Examples |
|---|---|---|
| **Install-time (normal)** | automatically at install | `INTERNET`, `ACCESS_NETWORK_STATE`, `VIBRATE`, `RECEIVE_BOOT_COMPLETED` |
| **Runtime (dangerous)** | the user grants it in a dialog | `CAMERA`, `RECORD_AUDIO`, `ACCESS_FINE_LOCATION`, `POST_NOTIFICATIONS`, `READ_MEDIA_IMAGES` |
| **Special (appop)** | the user toggles it in a Settings screen | `SCHEDULE_EXACT_ALARM`, `SYSTEM_ALERT_WINDOW`, `MANAGE_EXTERNAL_STORAGE`, `REQUEST_INSTALL_PACKAGES` |
| **Signature** | only apps signed with the same key | custom permissions between your own apps |

Runtime permissions belong to **permission groups**. Since Android 10, granting one permission in a
group no longer silently grants the others. Never rely on group behavior.

---

## 2. The runtime permission flow, done right

```
Need the feature (user tapped "Video consultation")
   │
   ├─ Already granted? ── yes ─▶ use it
   │
   ├─ shouldShowRequestPermissionRationale() == true?
   │     └─ show YOUR explanation first (why, what for) ─▶ request
   │
   └─ request the permission
          ├─ granted ─▶ use it
          └─ denied
               ├─ rationale now true  → "denied once": explain, allow retry
               └─ rationale still false after a request → "permanently denied"
                     (user chose "Don't ask again", or denied twice on Android 11+)
                     → show a message with a button to the app's settings page
```

Since **Android 11**, denying a permission **twice** counts as "don't ask again". The system
won't show the dialog anymore, and `launch()` returns denied immediately.

### Compose implementation

```kotlin
@Composable
fun rememberCameraPermission(onGranted: () -> Unit): () -> Unit {
    val context = LocalContext.current
    val activity = context.findActivity()
    var showRationale by remember { mutableStateOf(false) }
    var showSettings by remember { mutableStateOf(false) }
    var askedBefore by rememberSaveable { mutableStateOf(false) }

    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted ->
        when {
            granted -> onGranted()
            activity.shouldShowRequestPermissionRationale(Manifest.permission.CAMERA) -> showRationale = true
            else -> showSettings = true          // permanently denied
        }
        askedBefore = true
    }

    if (showRationale) RationaleDialog(
        onConfirm = { showRationale = false; launcher.launch(Manifest.permission.CAMERA) },
        onDismiss = { showRationale = false },
    )
    if (showSettings) OpenSettingsDialog(
        onConfirm = {
            showSettings = false
            context.startActivity(
                Intent(Settings.ACTION_APPLICATION_DETAILS_SETTINGS, Uri.fromParts("package", context.packageName, null))
            )
        },
        onDismiss = { showSettings = false },
    )

    return {
        when {
            ContextCompat.checkSelfPermission(context, Manifest.permission.CAMERA) ==
                PackageManager.PERMISSION_GRANTED -> onGranted()
            activity.shouldShowRequestPermissionRationale(Manifest.permission.CAMERA) -> showRationale = true
            else -> launcher.launch(Manifest.permission.CAMERA)
        }
    }
}

tailrec fun Context.findActivity(): Activity = when (this) {
    is Activity -> this
    is ContextWrapper -> baseContext.findActivity()
    else -> error("No Activity in context chain")
}
```

The Accompanist permissions library (`rememberPermissionState`) wraps this logic too. It's still
marked experimental, so check its status before adopting it.

### Re-check every time

Users can revoke permissions in Settings at any time, and **Android 11+ auto-resets permissions of
apps unused for months** ("permission auto-reset" / app hibernation). Always check before use. Never
cache "granted".

---

## 3. Permission changes by Android version

| Version | Change |
|---|---|
| 10 | background location became a separate permission (`ACCESS_BACKGROUND_LOCATION`); scoped storage introduced |
| 11 | one-time permissions ("Only this time") for location, camera, mic; double denial = permanent; auto-reset of unused apps' permissions; background location must be requested separately, from Settings |
| 12 | approximate vs precise location choice (`ACCESS_COARSE_LOCATION` must be requested together with fine); Bluetooth permissions (`BLUETOOTH_SCAN`, `BLUETOOTH_CONNECT`); exact alarms |
| 13 | **`POST_NOTIFICATIONS`** runtime permission; granular media: `READ_MEDIA_IMAGES`, `READ_MEDIA_VIDEO`, `READ_MEDIA_AUDIO` replace `READ_EXTERNAL_STORAGE`; `NEARBY_WIFI_DEVICES` |
| 14 | **partial media access**: the user can pick "Select photos" (`READ_MEDIA_VISUAL_USER_SELECTED`); foreground service type permissions; `USE_FULL_SCREEN_INTENT` restricted to calling/alarm apps |
| 15 | further restrictions on background activity launches; `dataSync` foreground service time limit |

### Media: prefer the Photo Picker (no permission needed)

```kotlin
val pickMedia = rememberLauncherForActivityResult(ActivityResultContracts.PickVisualMedia()) { uri ->
    uri?.let { viewModel.onPhotoPicked(it) }
}
pickMedia.launch(PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly))
```

- The Photo Picker needs **no permission**, works back to Android 4.4 via Google Play services, and
  Google Play now **requires** apps with one-off photo needs to use it instead of
  `READ_MEDIA_IMAGES`.
- For documents (PDF lab results): `ActivityResultContracts.OpenDocument()` (Storage Access
  Framework), also without permissions.
- Persist access to a document URI across restarts with
  `contentResolver.takePersistableUriPermission(uri, Intent.FLAG_GRANT_READ_URI_PERMISSION)`.

---

## 4. Intents

An `Intent` is a message asking the system to do something: start an Activity, start a Service, or
deliver a broadcast.

### Explicit vs implicit

```kotlin
// Explicit: a specific component in your app
startActivity(Intent(context, AppointmentActivity::class.java))

// Implicit: "anyone who can handle this"
val maps = Intent(Intent.ACTION_VIEW, Uri.parse("geo:0,0?q=$lat,$lng(${Uri.encode(clinicName)})"))
val dial = Intent(Intent.ACTION_DIAL, Uri.parse("tel:$phone"))           // no permission needed (vs ACTION_CALL)
val email = Intent(Intent.ACTION_SENDTO, Uri.parse("mailto:")).apply {
    putExtra(Intent.EXTRA_EMAIL, arrayOf("support@clinic.example"))
    putExtra(Intent.EXTRA_SUBJECT, "Appointment")
}
```

**Always handle "no app can handle this":**

```kotlin
try { context.startActivity(intent) }
catch (e: ActivityNotFoundException) { showToast(R.string.no_app_found) }
```

### Package visibility (Android 11+)

Apps can't see other installed apps by default. `resolveActivity()` returns `null` and
`queryIntentActivities()` returns empty **unless** you declare what you need:

```xml
<queries>
    <intent><action android:name="android.intent.action.VIEW" /><data android:scheme="geo" /></intent>
    <intent><action android:name="android.intent.action.DIAL" /></intent>
    <package android:name="com.google.android.apps.maps" />
</queries>
```

`startActivity` with an implicit intent still works without `<queries>`. Only *querying* is
restricted. So prefer try/catch over `resolveActivity()` checks.
`QUERY_ALL_PACKAGES` requires Play approval and is almost never justified.

### Intent filters and exported components

```xml
<activity android:name=".DeepLinkActivity" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <category android:name="android.intent.category.BROWSABLE" />
        <data android:scheme="https" android:host="medicaprof.example" android:pathPrefix="/appointment" />
    </intent-filter>
</activity>
```

- Since Android 12, any component with an intent filter **must** declare `android:exported`.
- **Security:** an exported component can be started by *any* app with *any* extras. Validate all
  input. Never perform sensitive actions (delete, pay, share data) just because an Intent arrived.
- Use `exported="false"` for everything internal.

### PendingIntent

A `PendingIntent` lets *another app or the system* (notifications, alarms, widgets) execute an
Intent **as your app**.
- Android 12+ requires `FLAG_IMMUTABLE` or `FLAG_MUTABLE`. Prefer **IMMUTABLE**.
- A mutable PendingIntent with an implicit inner intent is a known vulnerability, because another
  app can fill in the target.
- Request codes and extras: `PendingIntent`s are matched by action, data, type, component and
  categories, but **not extras**. Two pending intents that differ only in extras are "the same". Use
  different request codes, or `FLAG_UPDATE_CURRENT`.

---

## 5. Deep links vs App Links

| | Deep link (custom scheme or unverified https) | Android App Link (verified https) |
|---|---|---|
| Example | `medicaprof://appointment/42` | `https://medicaprof.example/appointment/42` |
| Disambiguation dialog | yes, the user picks an app | no, opens your app directly |
| Works if app not installed | no | yes: opens the website |
| Verification | none | `assetlinks.json` on your domain |

### Setting up verified App Links

1. Intent filter with `android:autoVerify="true"` and `https` scheme.
2. Host `https://medicaprof.example/.well-known/assetlinks.json`:

```json
[{
  "relation": ["delegate_permission/common.handle_all_urls"],
  "target": {
    "namespace": "android_app",
    "package_name": "com.medicaprof.pro",
    "sha256_cert_fingerprints": ["AB:CD:…"]
  }
}]
```

Use the **Play App Signing** key's fingerprint (from the Play Console), not just your upload key.
That's the most common verification failure.

3. Test:
   ```bash
   adb shell pm verify-app-links --re-verify com.medicaprof.pro
   adb shell pm get-app-links com.medicaprof.pro
   adb shell am start -a android.intent.action.VIEW -d "https://medicaprof.example/appointment/42"
   ```

### Handling with Navigation Compose

```kotlin
composable<AppointmentRoute>(
    deepLinks = listOf(navDeepLink<AppointmentRoute>(basePath = "https://medicaprof.example/appointment"))
) { … }
```

Remember `onNewIntent` (file 01) and **validate** the ID: the link may point to an appointment the
user isn't allowed to see.

---

## 6. Activity Result APIs

`startActivityForResult`/`onActivityResult` are deprecated. Use contracts instead:

```kotlin
val takePicture = rememberLauncherForActivityResult(ActivityResultContracts.TakePicture()) { saved ->
    if (saved) viewModel.onPhotoTaken(photoUri)
}
```

Built-in contracts: `RequestPermission`, `RequestMultiplePermissions`, `TakePicture`,
`PickVisualMedia`, `OpenDocument`, `CreateDocument`, `GetContent`, `StartActivityForResult`.
You can write your own `ActivityResultContract<I, O>`.

**Process death:** the launcher must be registered unconditionally, at the same point in
composition (or before `STARTED` for Activities), so the result can be delivered after the process
is recreated.

---

## 7. Sharing content and FileProvider

Never share `file://` URIs (`FileUriExposedException` on Android 7+). Use a **FileProvider** to
grant temporary access to a `content://` URI:

```xml
<provider android:name="androidx.core.content.FileProvider"
    android:authorities="${applicationId}.fileprovider"
    android:exported="false" android:grantUriPermissions="true">
    <meta-data android:name="android.support.FILE_PROVIDER_PATHS" android:resource="@xml/file_paths" />
</provider>
```

```kotlin
val uri = FileProvider.getUriForFile(context, "${context.packageName}.fileprovider", pdfFile)
val share = Intent(Intent.ACTION_SEND).apply {
    type = "application/pdf"
    putExtra(Intent.EXTRA_STREAM, uri)
    addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
}
context.startActivity(Intent.createChooser(share, context.getString(R.string.share_report)))
```

Keep `file_paths.xml` narrow (a specific `cache/reports/` directory, not the whole files dir).
That prevents leaking other files.

---

## Pitfalls

1. Asking for permissions at app launch without context.
2. Not handling "permanently denied" (the button does nothing forever).
3. Caching permission state (it can be revoked or auto-reset).
4. Requesting `READ_MEDIA_IMAGES` for a one-off avatar (use the Photo Picker; Play policy).
5. Exported components that trust incoming extras.
6. Mutable PendingIntents with implicit intents.
7. `resolveActivity()` returning null on Android 11+ because of package visibility.
8. assetlinks.json with the upload key instead of the app signing key.
9. Sharing `file://` URIs.

---

## Interview questions

1. Describe the full runtime permission flow including "permanently denied".
2. What changed with permissions in Android 11, 13 and 14?
3. Why should you use the Photo Picker? Does it need a permission?
4. Explicit vs implicit intents. What is package visibility and how does it affect
   `resolveActivity`?
5. What does `android:exported` mean, and why is it a security concern?
6. Why must PendingIntents be immutable? How are they matched?
7. Deep links vs App Links: how does verification work?
8. Why is `onActivityResult` deprecated? How do launchers survive process death?
9. How do you share a PDF securely with another app?

---

## Exercises

1. **Permission helper.** Build `rememberPermissionRequester(permission)` handling all four states
   (granted, rationale, first request, permanently denied). Test it manually by denying twice on
   Android 11+.
2. **App Link.** Set up a verified App Link for MedicaLab with a free static host (GitHub Pages can
   serve `/.well-known/assetlinks.json`). Verify with `pm get-app-links`.
3. **Permission audit.** List every permission in both apps' merged manifests (Android Studio →
   Merged Manifest tab). For each, write why it's needed. Remove the unnecessary ones. Libraries
   often add some, which you can remove with `tools:node="remove"`.
4. **Photo Picker migration.** Replace any `READ_EXTERNAL_STORAGE`/`READ_MEDIA_IMAGES` avatar or
   document flow with `PickVisualMedia` / `OpenDocument`.
5. **Share a report.** Generate a PDF in `cache/reports/` and share it through FileProvider.

---

## Resources (with what you'll learn there)

### Official documentation
- **Request runtime permissions**: https://developer.android.com/training/permissions/requesting
  - The official flow diagram: check, rationale, request.
  - How to handle denial.
  - Best practices: ask in context, explain before asking, degrade gracefully.
- **Permissions on Android (overview)**: https://developer.android.com/guide/topics/permissions/overview
  - Permission types: install-time, runtime, special.
  - Permission groups and protection levels.
- **Photo picker**: https://developer.android.com/training/data-storage/shared/photopicker
  - `PickVisualMedia`/`PickMultipleVisualMedia`.
  - Backport availability through Google Play services.
  - Persisting URI access.
- **Partial photo and video access (Android 14)**: https://developer.android.com/about/versions/14/changes/partial-photo-video-access
  - `READ_MEDIA_VISUAL_USER_SELECTED` behavior.
  - How to re-prompt for more photos.
- **Package visibility**: https://developer.android.com/training/package-visibility
  - Which queries are filtered.
  - The `<queries>` element.
  - Common use cases that don't need visibility.
- **Intents and intent filters**: https://developer.android.com/guide/components/intents-filters
  - Intent resolution rules: action, category, data matching.
  - Explicit vs implicit intents, and PendingIntent basics.
- **Verify Android App Links**: https://developer.android.com/training/app-links/verify-android-applinks
  - The assetlinks.json format, autoVerify, and the adb verification commands.
  - Troubleshooting failed verification.
- **Activity Result APIs**: https://developer.android.com/training/basics/intents/result
  - Contracts, launchers, custom contracts.
  - Why registration must happen before STARTED.
- **FileProvider / sharing files**: https://developer.android.com/training/secure-file-sharing/setup-sharing
  - FileProvider setup, path configuration, granting URI permissions.
- **Android 12 PendingIntent mutability**: https://developer.android.com/about/versions/12/behavior-changes-12#pending-intent-mutability
  - The required flags, and when `FLAG_MUTABLE` is legitimately needed.

### Articles and talks (search by exact title)
- **"Android permissions: a practical guide"**-style posts on *ProAndroidDev* (Medium); search for
  "Jetpack Compose runtime permissions"
  - Several practical Compose implementations of the four-state flow.
  - Comparisons with Accompanist.
- **"Deep Links vs App Links"**, Google Developer Experts posts on Medium
  - Diagrams of disambiguation dialogs and verification.
  - Common assetlinks mistakes.
- **"Securing Android Intents" / "Android security: exported components"**, OWASP MASTG chapter
  "Android Platform APIs" (https://mas.owasp.org/MASTG/)
  - How attackers abuse exported activities, receivers and providers.
  - How to test with `adb am start` and drozer-style tools.
- **"Photo Picker Everywhere"**, *Android Developers* blog
  - The backport strategy and the Play policy push away from broad media permissions.

---

## Checklist

- [ ] I built a four-state permission helper
- [ ] I set up and verified an App Link
- [ ] I audited both apps' merged manifest permissions
- [ ] I can explain PendingIntent mutability and matching
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
