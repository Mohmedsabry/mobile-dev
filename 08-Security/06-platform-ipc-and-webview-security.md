# Android Platform Security: IPC, Intents, Deep Links, WebView and UI Attacks

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** file 01 (threat model, section 4), Phase 2 file 04 (intents, permissions)

## Why it matters

Android apps talk to each other all the time: activities, services, broadcast receivers, content
providers, `PendingIntent`s, deep links, shared files. **Every one of these is an entry point**
that another app on the same phone (including malware) can use.

Many real Android vulnerabilities come from this layer:
- an exported activity that opens any URL in a privileged WebView,
- an "intent redirection" that gives an attacker access to private components,
- a `FileProvider` that shares the whole app folder,
- a deep link that cancels an appointment without asking.

File 01 listed these risks in a few bullets. Here you learn **how each attack works and how to
prevent it**, with code. This is what a security reviewer checks first in a medical app.

---

## 1. Exported components

A component is **exported** when other apps can start or bind to it.
- Since Android 12, any component with an `<intent-filter>` **must** declare `android:exported`
  explicitly.
- **Default rule: `exported="false"`**, unless another app (or the system launcher) really needs it.

```xml
<!-- The launcher activity must be exported -->
<activity android:name=".MainActivity" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN"/>
        <category android:name="android.intent.category.LAUNCHER"/>
    </intent-filter>
</activity>

<!-- Internal screens: never exported -->
<activity android:name=".feature.prescription.SignPrescriptionActivity" android:exported="false"/>

<!-- Shared with your OWN other apps only (patient app ↔ Pro): signature permission -->
<permission android:name="com.medicaprof.permission.INTERNAL_SYNC" android:protectionLevel="signature"/>
<service android:name=".sync.SyncBridgeService" android:exported="true"
    android:permission="com.medicaprof.permission.INTERNAL_SYNC"/>
```

- **Audit the merged manifest** (Android Studio → Merged Manifest tab, or
  `build/intermediates/merged_manifests`). Libraries add components and permissions you didn't write.
  Remove unwanted ones with `tools:node="remove"`.
- **Treat every extra from an exported component as untrusted input:** validate ids, check auth on
  the server, and never trust a "userId" from an intent.
- A **signature permission** allows only apps signed with the same key. That's the right way to let
  your own apps talk to each other.

---

## 2. Intent redirection and unsafe intent launches

**The attack:** your exported activity reads an `Intent` from its extras and launches it:

```kotlin
// ❌ VULNERABLE: an attacker sends an intent with an extra "next" pointing to YOUR non-exported
// activity or a FileProvider URI with grant flags → they reach private components/files
val next = intent.getParcelableExtra<Intent>("next")
startActivity(next)
```

Because **your app** starts the nested intent, it can reach your private components, and it can
grant URI permissions on your private files to the attacker.

**Fixes:**
- Don't launch intents that come from outside. Pass **data** (an id, a route string that you
  validate) instead of an `Intent`.
- If you must, check where it goes:

```kotlin
val next = IntentCompat.getParcelableExtra(intent, "next", Intent::class.java) ?: return
val target = next.resolveActivity(packageManager)
val allowed = target != null && target.packageName == packageName && target.className in ALLOWED_TARGETS
if (allowed) {
    next.removeFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION or Intent.FLAG_GRANT_WRITE_URI_PERMISSION)
    startActivity(next)
}
```

- **StrictMode** can detect it in debug builds: `StrictMode.VmPolicy.Builder().detectUnsafeIntentLaunch()`
  (API 31+).
- **Android 14 (target 34):** implicit intents are only delivered to **exported** components. Use
  **explicit** intents (`setPackage` / `setClass`) for internal communication.

### Implicit intents leak data
An implicit intent (`Intent("com.medicaprof.ACTION_RESULT")`) can be received by **any** app with a
matching filter. Never put PHI or tokens in implicit intents or broadcasts. Use explicit intents,
or keep the data inside the app (Flow, Room).

---

## 3. PendingIntent security

A `PendingIntent` lets another app (the notification system, the alarm manager, a widget host)
perform an action **as your app**.

- **Always `FLAG_IMMUTABLE`** unless the receiver must fill in data (inline reply, bubbles). Required
  to choose on API 31+.
- **A mutable PendingIntent with an implicit base intent** is dangerous: the receiving app can fill
  in the component and the data, and launch anything **with your app's identity**. Android 14
  blocks creating mutable PendingIntents with implicit intents for apps targeting 34.
- If it must be mutable: use an **explicit** component, and set the other fields so they can't be
  changed (`FLAG_MUTABLE` + an explicit `setClass` / `setPackage`, minimal extras).
- Use **unique request codes** per item to avoid confusion (Phase 2 file 07).

---

## 4. Deep links and App Links

- **Custom schemes** (`medicaprof://`) can be **claimed by any app**. An attacker app can register
  the same scheme and receive your links (for example, an OAuth redirect with a code). Prefer
  **verified App Links** (`https://medicaprof.com/...` with `android:autoVerify="true"` and
  `assetlinks.json`, Phase 17 file 10). For OAuth, use App Links or PKCE with the redirect (Phase 8
  file 03).
- **Deep links are untrusted input.** Anyone can send `adb shell am start -d "medicaprof://appointments/123/cancel"`,
  or a web page can link to it.
  - Validate every parameter (format, length, allowed values).
  - **Never perform a state-changing action directly from a deep link.** Open the screen, and ask
    for confirmation: "Cancel appointment with Dr. Sara on Monday?"
  - Check that the user is logged in and is allowed to see the target (on the **server**, IDOR).
  - Don't open arbitrary URLs from a parameter (`medicaprof://open?url=https://evil.com` → an open
    redirect or WebView exploit).
- Test with `adb shell am start -W -a android.intent.action.VIEW -d "<url>" com.medicaprof.pro` and
  with malformed values.

---

## 5. WebView security

A WebView is a browser engine inside your app. The danger is **combining** web content with app
privileges.

```kotlin
fun WebView.configureSecurely(allowedHosts: Set<String>) {
    settings.apply {
        javaScriptEnabled = needsJs            // only if needed
        allowFileAccess = false                // default false since API 30; set explicitly
        allowContentAccess = false
        @Suppress("DEPRECATION") allowFileAccessFromFileURLs = false
        @Suppress("DEPRECATION") allowUniversalAccessFromFileURLs = false
        mixedContentMode = WebSettings.MIXED_CONTENT_NEVER_ALLOW
        setGeolocationEnabled(false)
        safeBrowsingEnabled = true             // the default, keep it
    }
    webViewClient = object : WebViewClientCompat() {
        override fun shouldOverrideUrlLoading(view: WebView, request: WebResourceRequest): Boolean {
            val uri = request.url
            val ok = uri.scheme == "https" && uri.host in allowedHosts
            if (!ok) { openInCustomTab(uri); return true }   // external links leave the WebView
            return false
        }
        // never: onReceivedSslError { handler.proceed() }
    }
}
```

**Rules:**
- **Load only trusted content** (your own HTTPS origin). For third-party pages (articles, payment
  pages, terms), use **Custom Tabs**, not a WebView.
- **Local content:** use `WebViewAssetLoader` (serves assets as `https://appassets.androidplatform.net/...`)
  instead of `file://` URLs. File URLs plus JavaScript is a classic way to steal local files.
- **JavaScript bridges:**
  - `addJavascriptInterface` exposes Kotlin methods to **every** page loaded in that WebView,
    including iframes and redirected pages.
  - Prefer **`WebViewCompat.addWebMessageListener`** (androidx.webkit) with an **allowed origin
    list**. It only receives messages from the origins you allow.
  - Expose the smallest API possible. Validate every argument. Never expose "get token" or
    "run SQL" methods.
- **No tokens in URLs.** Use cookies (`CookieManager`, HttpOnly, Secure) or headers. **Clear cookies,
  cache and storage on logout** (`CookieManager.removeAllCookies`, `WebStorage.deleteAllData`).
- **Exported activity + WebView + URL from an intent** is the classic critical bug. Never load a URL
  that comes from an intent or a deep link without an allow-list.
- Keep **WebView updated** (it updates via Play). Check `WebViewCompat.getCurrentWebViewPackage()`
  for very old versions if your feature depends on modern security.

---

## 6. Content providers and FileProvider

### FileProvider (sharing files with other apps)

```xml
<!-- res/xml/file_paths.xml — share ONLY a dedicated subfolder -->
<paths>
    <cache-path name="shared_reports" path="shared/reports/"/>
    <!-- ❌ never: <root-path name="root" path="."/>  or  <files-path path="."/> -->
</paths>
```

```kotlin
val uri = FileProvider.getUriForFile(ctx, "${ctx.packageName}.fileprovider", reportFile)
val share = Intent(Intent.ACTION_SEND).apply {
    type = "application/pdf"
    putExtra(Intent.EXTRA_STREAM, uri)
    addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)   // temporary, per-URI, read-only
}
startActivity(Intent.createChooser(share, null))
```

- Keep `android:exported="false"` with `android:grantUriPermissions="true"` (the standard setup).
- Delete shared copies when they're no longer needed.

### Your own ContentProviders
- **Avoid them** unless other apps truly need your data. Internal data access doesn't need a
  provider.
- If you have one:
  - protect it with signature permissions,
  - use **parameterized queries** (`selectionArgs`) to avoid SQL injection,
  - in `openFile()`, check **canonical paths**, so `../../databases/medica.db` can't escape the
    allowed folder (path traversal).

### Receiving files from other apps
- Files received via `ACTION_SEND`, the photo picker or `OpenDocument` are **untrusted**.
  - Check the size and the type (by content, not only the MIME type).
  - Don't trust the file name: `../../shared_prefs/x.xml` is a valid display name for an attacker.
  - Copy to your own folder with a name **you** generate.

---

## 7. Broadcast receivers

- **Runtime-registered receivers** (Android 14, target 34) must specify `RECEIVER_EXPORTED` or
  `RECEIVER_NOT_EXPORTED`. Use `ContextCompat.registerReceiver(ctx, receiver, filter,
  ContextCompat.RECEIVER_NOT_EXPORTED)` for internal events.
- For in-app events, don't use broadcasts at all: use `Flow`s / a shared repository.
  (`LocalBroadcastManager` is deprecated.)
- Protect exported receivers with permissions, and validate their extras.
- Don't send sensitive data in broadcasts. Any app with the right filter or permission can receive it.

---

## 8. UI-level attacks

### Tapjacking (overlay attacks)
A malicious app draws a transparent or misleading overlay over your app, so the user taps a
button they can't see (for example "Confirm payment" or "Grant access").
- Android 12+ **blocks touches** that pass through **untrusted overlays** from other apps (with
  some exceptions, such as accessibility and low-opacity cases).
- For critical buttons on all versions, ignore touches when the window is obscured:

```kotlin
// Views: android:filterTouchesWhenObscured="true"
// Compose: check the MotionEvent flags
Modifier.pointerInteropFilter { event ->
    val obscured = event.flags and (MotionEvent.FLAG_WINDOW_IS_OBSCURED or MotionEvent.FLAG_WINDOW_IS_PARTIALLY_OBSCURED) != 0
    obscured   // true = consume (block) the touch
}
```

- **`Window.setHideOverlayWindows(true)`** (API 31+, permission `HIDE_OVERLAY_WINDOWS`) hides other
  apps' overlays while your sensitive screen is shown (payments, prescription signing).

### Task hijacking (StrandHogg-style)
Malware places its own activity into **your app's task** (using `taskAffinity` tricks), so that when
the user opens your app, a fake login screen appears.
- Set `android:taskAffinity=""` on activities (or at the application level), and avoid unusual
  `launchMode` / `allowTaskReparenting` settings.
- Newer Android versions have mitigations, but the manifest settings are cheap.

### Screens, clipboard, keyboard and accessibility
- **Screenshots and recent apps:** `FLAG_SECURE` on sensitive screens (Phase 17 file 08).
  Android 15 can notify you when the screen is **being recorded** (`addScreenRecordingCallback`),
  so you can hide content during recording.
- **Clipboard:** other apps (and the keyboard) may read it. On Android 13+, mark sensitive copies so
  the preview is hidden:
  `clip.description.extras = PersistableBundle().apply { putBoolean(ClipDescription.EXTRA_IS_SENSITIVE, true) }`.
  Avoid "copy" buttons for passwords and tokens.
- **Keyboards:** third-party keyboards learn typed words. For passwords and OTPs, use the password
  keyboard type, turn off autocorrect, and use **`SecureTextField`** in Compose (no copy, masked).
  `IME_FLAG_NO_PERSONALIZED_LEARNING` asks keyboards not to learn from a field.
- **Accessibility data:** malware abuses accessibility services to **read screens**. On Android 14+,
  `View.setAccessibilityDataSensitive(true)` (`Modifier.semantics` has an equivalent in newer
  Compose versions) hides a view's content from accessibility services that **aren't** real
  accessibility tools, while TalkBack still works. Use it for PHI, OTPs and payment fields. File 09
  covers malware more.

---

## 9. Files, archives and code loading

### Zip Slip (path traversal in archives)

```kotlin
fun unzipSafely(zip: File, destDir: File) {
    val destCanonical = destDir.canonicalFile
    ZipInputStream(zip.inputStream().buffered()).use { zis ->
        generateSequence { zis.nextEntry }.forEach { entry ->
            val out = File(destDir, entry.name).canonicalFile
            require(out.toPath().startsWith(destCanonical.toPath())) { "Blocked zip entry: ${entry.name}" }
            if (entry.isDirectory) out.mkdirs()
            else { out.parentFile?.mkdirs(); out.outputStream().use { zis.copyTo(it) } }
        }
    }
}
```

- Android 14 (target 34) throws a `ZipException` for entry names with `..` or a leading `/`. Still
  validate it yourself, since `minSdk` devices don't have this protection.
- Also limit the **total uncompressed size** and the number of entries ("zip bombs").

### Dynamic code loading
- Loading code at runtime (`DexClassLoader`, downloaded `.so` files or scripts) is a big risk: if the
  download or the storage is tampered with, the attacker runs code as your app.
- **Play policy forbids** downloading executable code from outside Play (with narrow exceptions,
  such as JavaScript in a WebView).
- Android 14 requires dynamically loaded files to be **read-only**, or loading fails.
- Use **Play Feature Delivery** (Phase 17 file 06) for on-demand code.

### Other storage-related checks (covered in file 02, repeated here as a checklist)
- No world-readable files.
- No sensitive data on external storage.
- Backup rules (`dataExtractionRules`) exclude tokens and caches.
- `debuggable=false` in release builds.

---

## 10. Tools that help

- **Android Lint security checks:** exported components, insecure WebView settings, mutable
  `PendingIntent`s, `SetJavaScriptEnabled`, unsafe `TrustManager`s, and more. Run them in CI with
  `warningsAsErrors` for the security IDs.
- **StrictMode** (debug): `detectUnsafeIntentLaunch()`, `detectContentUriWithoutPermission()`,
  `detectFileUriExposure()`.
- **Semgrep / Detekt custom rules** for team-specific patterns (for example "no
  `addJavascriptInterface`").
- **drozer / adb** to attack your own components (file 07).

---

## Pitfalls

- Exporting components "just in case", or never reviewing the merged manifest.
- Launching intents taken from extras (intent redirection).
- Mutable PendingIntents with implicit intents.
- Custom-scheme deep links for OAuth or sensitive actions; actions executed directly from deep links.
- WebViews loading untrusted URLs, file URLs with JavaScript, or `addJavascriptInterface` on
  untrusted pages. Ignoring SSL errors.
- `FileProvider` sharing the root or the whole files directory.
- Trusting file names from other apps; unzipping without path checks.
- No protection against overlays on payment and signing screens.
- Copy buttons for secrets; normal keyboards for OTP fields.

---

## Interview questions

1. What does `android:exported` mean, and how do you let only your own apps call a component?
2. Explain intent redirection and how to prevent it.
3. Why are mutable PendingIntents with implicit intents dangerous?
4. Custom schemes vs App Links: what's the security difference?
5. What WebView settings and patterns do you use for safe hybrid screens?
6. `addJavascriptInterface` vs `addWebMessageListener`: which is safer, and why?
7. How do you configure `FileProvider` safely?
8. What is tapjacking, and how do you defend against it?
9. What is Zip Slip?
10. Why is dynamic code loading risky, and what does Play say about it?

---

## Exercises

1. **Manifest audit.** Export the merged manifest of Pro. For each exported component, write who
   needs it and why. Set `exported="false"` for the rest, and remove unwanted library components.
2. **Intent redirection lab.** In a test app, create the vulnerable pattern and exploit it with a
   second "attacker" app that reaches a non-exported activity. Then fix it with the allow-list
   check and `detectUnsafeIntentLaunch()`.
3. **Deep link hardening.** List every deep link in MedicaProf. Add validation, auth checks and
   confirmation for actions. Fuzz them with `adb am start` and malformed values.
4. **WebView review.** For every WebView in the apps: switch untrusted content to Custom Tabs, apply
   the secure settings, replace `addJavascriptInterface` with `addWebMessageListener`, and clear
   storage on logout.
5. **Sensitive UI.** On the payment and prescription signing screens, add overlay hiding,
   obscured-touch filtering, `FLAG_SECURE`, `SecureTextField` for PINs, and accessibility data
   sensitivity for PHI.
6. **Lint gate.** Turn Lint security checks into errors in CI.

---

## Resources (with what you'll learn there)

### Official documentation
- **Android: Security risks (the "Risks" pages)**: https://developer.android.com/privacy-and-security/risks
  - One page per vulnerability with explanations and fixes: intent redirection, pending intents,
    unsafe deep links, WebView risks, tapjacking, task hijacking, zip path traversal, FileProvider
    paths, content resolvers, and more. **The best single reference for this file.**
- **App security best practices**: https://developer.android.com/privacy-and-security/security-tips
  - Google's checklist for IPC, permissions, WebViews, data storage and updates.
- **Intent and intent filters / Safer intents (Android 14)**: https://developer.android.com/guide/components/intents-filters and https://developer.android.com/about/versions/14/behavior-changes-14#safer-intents
  - Explicit vs implicit intents and the Android 14 restrictions.
- **PendingIntent (API reference and mutability guidance)**: https://developer.android.com/reference/android/app/PendingIntent
  - Mutability flags and safe usage.
- **Verify Android App Links**: https://developer.android.com/training/app-links/verify-android-applinks
  - `autoVerify`, `assetlinks.json`, and testing verification.
- **WebView: Manage WebView objects / WebViewAssetLoader / addWebMessageListener**: https://developer.android.com/develop/ui/views/layout/webapps/managing-webview and https://developer.android.com/reference/androidx/webkit/WebViewCompat
  - Safe Browsing, loading local content safely, and origin-restricted messaging.
- **FileProvider**: https://developer.android.com/reference/androidx/core/content/FileProvider
  - Path configuration and granting URI permissions.
- **Tapjacking risk and `setHideOverlayWindows`**: https://developer.android.com/privacy-and-security/risks/tapjacking
  - Overlay attacks and the available defenses per Android version.
- **Untrusted touch events (Android 12 behavior change)**: https://developer.android.com/about/versions/12/behavior-changes-all#untrusted-touch-events
  - Which overlays block touches.
- **Zip path traversal (Android 14)**: https://developer.android.com/about/versions/14/behavior-changes-14#zip-path-traversal
  - The new protection and its limits.
- **Safer dynamic code loading (Android 14)**: https://developer.android.com/about/versions/14/behavior-changes-14#safer-dynamic-code-loading
  - The read-only requirement for dynamically loaded files.
- **OWASP MASTG: Android platform interaction tests**: https://mas.owasp.org/MASTG/
  - Test cases for IPC, WebViews, deep links and UI-related weaknesses (MASVS-PLATFORM).

### Articles and research (search by exact title)
- **"Android security: intent redirection"** / **"Remediation for Intent Redirection Vulnerability"** (Google Play Console Help)
  - Google's own explanation of the issue it flags in apps, and how to fix it.
- **Oversecured blog** (blog.oversecured.com), e.g. "Android: arbitrary code execution via third-party package contexts", "Interception of Android implicit intents", "Android: Access to app protected components"
  - Detailed real-world exploits of IPC and WebView bugs in popular apps.
- **"StrandHogg: the Android vulnerability"** (Promon research)
  - How task hijacking was used by real malware.
- **"Zip Slip vulnerability"** (Snyk research)
  - The original research on archive path traversal across many libraries.
- **"Attacking Android WebViews"** (talks from Black Hat / DEF CON, and MASTG WebView chapter)
  - JavaScript bridge abuse, file access and universal XSS in WebViews.

---

## Checklist

- [ ] My exported components are minimal and protected; I review the merged manifest
- [ ] I never launch untrusted intents; my PendingIntents are immutable or explicit
- [ ] My deep links are validated, authorized, and never perform actions directly
- [ ] My WebViews load only trusted content with safe settings and origin-restricted bridges
- [ ] My FileProvider shares only a dedicated folder; I handle received files and zips safely
- [ ] My sensitive screens resist overlays, screenshots, clipboard and accessibility abuse

## My notes

_Write your 5-line summary here after finishing the file._
