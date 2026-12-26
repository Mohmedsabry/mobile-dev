# Widgets (Glance), Wear OS, Android TV and Android Auto

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 3 (Compose), Phase 2 file 03 (WorkManager), Phase 4 file 06 (modularization)

## Why it matters

Your app's UI is not only the phone screen:
- **Home-screen widgets** show "next appointment at 10:30" without opening the app.
- **Wear OS** watches show reminders, a tile with today's schedule, and heart rate readings.
- **Android TV** can run a clinic waiting-room queue display.
- **Android Auto / Automotive** has strict rules about what apps may appear in a car at all.

A senior knows what each surface is good for, which APIs to use (Glance, Compose for Wear OS,
Tiles, Compose for TV, the Car App Library), how to **share code** across them (modules), and,
just as important, when **not** to build for a surface.

---

## Part A: Home-screen widgets with Jetpack Glance

### 1. How widgets work
- Widgets are drawn by the **launcher**, not by your app. Your app sends **RemoteViews**
  (descriptions of views). **Glance** lets you write them with a Compose-like API, but they are
  **not** normal Compose. You get `GlanceModifier`, `Row`, `Column`, `Text`, `Image`,
  `LazyColumn`, `Button`, and a limited set of other components.
- Your code runs only to **produce** the UI. Then the process can die. The widget doesn't
  "observe" state live. **You must push updates.**

### 2. A "next appointment" widget

```kotlin
class NextAppointmentWidget : GlanceAppWidget() {

    override val sizeMode = SizeMode.Responsive(setOf(SMALL, MEDIUM))   // 2 layouts, launcher picks

    override suspend fun provideGlance(context: Context, id: GlanceId) {
        // load data BEFORE provideContent (suspend); Hilt: use an @EntryPoint to get the repository
        val repo = EntryPointAccessors.fromApplication<WidgetEntryPoint>(context).appointments()
        val next = repo.nextAppointmentForWidget()   // already privacy-filtered, see below

        provideContent {
            GlanceTheme {   // uses dynamic colors on Android 12+
                val size = LocalSize.current
                Column(
                    GlanceModifier.fillMaxSize().background(GlanceTheme.colors.widgetBackground)
                        .padding(12.dp).clickable(actionStartActivity<MainActivity>()),
                ) {
                    Text(context.getString(R.string.next_appointment),
                        style = TextStyle(color = GlanceTheme.colors.onSurfaceVariant, fontSize = 12.sp))
                    if (next == null) {
                        Text(context.getString(R.string.no_more_appointments_today))
                    } else {
                        Text(next.timeLabel, style = TextStyle(fontSize = 22.sp, fontWeight = FontWeight.Bold))
                        if (size.width >= MEDIUM.width) Text(next.clinicName)
                    }
                    Button(context.getString(R.string.refresh), onClick = actionRunCallback<RefreshAction>())
                }
            }
        }
    }

    companion object {
        val SMALL = DpSize(110.dp, 60.dp)
        val MEDIUM = DpSize(250.dp, 110.dp)
    }
}

class NextAppointmentReceiver : GlanceAppWidgetReceiver() {
    override val glanceAppWidget: GlanceAppWidget = NextAppointmentWidget()
}

class RefreshAction : ActionCallback {
    override suspend fun onAction(context: Context, glanceId: GlanceId, parameters: ActionParameters) {
        NextAppointmentWidget().update(context, glanceId)
    }
}
```

```xml
<!-- AndroidManifest.xml -->
<receiver android:name=".widget.NextAppointmentReceiver" android:exported="true">
    <intent-filter><action android:name="android.appwidget.action.APPWIDGET_UPDATE"/></intent-filter>
    <meta-data android:name="android.appwidget.provider" android:resource="@xml/next_appointment_widget_info"/>
</receiver>
<!-- res/xml/next_appointment_widget_info.xml: minWidth/minHeight, targetCellWidth/Height (Android 12+),
     resizeMode, updatePeriodMillis (minimum 30 min — prefer 0 and push updates), previewLayout, description -->
```

### 3. Updating widgets
- **Push updates when data changes:** after a booking or cancellation, or a sync job finishes,
  call `NextAppointmentWidget().updateAll(context)`.
- **Periodic refresh:** `updatePeriodMillis` has a minimum of 30 minutes and wakes the device.
  Prefer a **WorkManager** periodic job, or schedule a one-time job at the next appointment time
  ("starts in 10 min").
- **Glance state** (`PreferencesGlanceStateDefinition`) stores small per-widget state, for example
  which clinic a widget shows (chosen in a **configuration activity** when the widget is added).
- **Generated previews (Android 15+):** publish a real preview of the widget for the widget
  picker with `AppWidgetManager.setWidgetPreview` (Glance has helpers). Users choose widgets
  that look useful in the picker.

### 4. Widget privacy and quality
- Home screens are **visible to anyone near the phone**. Don't show patient names or diagnoses
  by default. "10:30, 3 patients waiting" is fine. Offer a "show details on widget" setting, and
  hide data when the user is logged out.
- Clear the widget content on logout (`updateAll` with an empty state).
- Follow the **widget quality guidelines**: rounded corners (system radius), dynamic colors,
  correct resizing, an RTL layout for Arabic, and no tiny touch targets.
- Test with `GlanceAppWidget` previews (`@OptIn(ExperimentalGlancePreviewApi::class) @Preview`)
  and with the `glance-appwidget-testing` unit test library.

---

## Part B: Wear OS

### 5. Do you need a Wear app?
- **Notifications are bridged automatically** from the phone to the watch. Appointment reminders
  with good `NotificationCompat` actions ("Confirm" / "Reschedule") may be **all you need**.
  Add `WearableExtender` options for a better watch layout.
- Build a Wear app when you need: a **tile** (glanceable schedule), a **complication** on watch
  faces (next appointment time), **health sensors** (heart rate), or standalone use without the
  phone.

### 6. Building blocks

| Part | Technology | Example |
|---|---|---|
| App UI | **Compose for Wear OS** (Material 3 for Wear), `TransformingLazyColumn` / `ScalingLazyColumn`, `AppScaffold`, `ScreenScaffold`, Horologist helpers | today's appointments list |
| Tiles | **Tiles + ProtoLayout** (`TileService`), not Compose | "Next: 10:30 · 3 waiting" |
| Complications | `ComplicationDataSourceService` | next appointment time on the watch face |
| Phone ↔ watch | **Data Layer API** (`DataClient` for synced data, `MessageClient` for messages, `ChannelClient` for big files) | send today's schedule to the watch |
| Sensors | **Health Services** (`MeasureClient`, `ExerciseClient`, `PassiveMonitoringClient`) | heart rate, steps |
| Long tasks | Ongoing Activity API | an active workout or timer on the watch face |

**Wear-specific rules:**
- Round screens, small size: **one main action per screen**, big touch targets, short text.
- **Rotary input** (crown or bezel) must scroll lists. The Wear Compose components support it.
- **Battery:** a few hundred mAh. Avoid continuous network and sensor use. Batch work and prefer
  the phone for heavy tasks.
- **Standalone vs non-standalone** (`com.google.android.wearable.standalone` meta-data): decide if
  the watch app works without the phone app.
- Watch faces now use the declarative **Watch Face Format**. Most apps don't need a watch face.
- Medical: watch heart rate is **not** a medical device reading unless certified. Label it
  "wellness data".

### 7. Sharing code
```
:core:model, :core:data, :core:domain     ← shared by phone, wear, tv
:app (phone)    :wear (Wear OS app)    :tv (TV app)
```
Each form factor has its own **UI** module and its own `applicationId` suffix or flavor, with
the same signing key and package name for Wear (required for Data Layer pairing).

---

## Part C: Android TV (clinic waiting room)

- **Use case:** a TV in the waiting room shows the live queue ("Now serving: 23 · Dr. Sara, room
  2"), powered by the Realtime Database queue from Phase 16 file 03.
- **Compose for TV** (`androidx.tv:tv-material`): components built for D-pad navigation and a
  "10-foot UI" (large text, focus states, overscan-safe padding).
- **Focus is everything:** every interactive element must be reachable with D-pad. Test with the
  remote or a keyboard. Use `Modifier.focusRequester` and `focusProperties` for the order.
- **Kiosk mode:** for a dedicated display, use **lock task mode** with a device owner app (Android
  Enterprise / dedicated devices) so staff can't leave the app. Keep the screen on
  (`FLAG_KEEP_SCREEN_ON`), and auto-start after a reboot.
- **Privacy:** show ticket numbers, not patient names, on public screens.

---

## Part D: Android Auto and Android Automotive OS

- **Android Auto:** the phone app projects to the car screen. **Android Automotive OS (AAOS):**
  apps run on the car itself.
- Only certain **app categories** are allowed in cars, through **templates** from the **Car App
  Library**:
  - media (audio),
  - messaging (via notifications with `MessagingStyle` and reply actions),
  - navigation,
  - points of interest (parking, charging, and in newer versions more POI types),
  - IoT,
  - weather,
  - plus some video and games on parked AAOS cars.
- You can't design your own UI. Templates (`ListTemplate`, `PaneTemplate`, `MessageTemplate`,
  `MapWithContentTemplate`, …) limit content to reduce **driver distraction**, and Google reviews
  every car app.
- **For MedicaProf:** a medical app is generally **not** an allowed category. Doctor chat messages
  can still appear through the messaging notification path if you implement it correctly.
  Usually the right senior decision is **"no car app"**, and you should be able to explain why.

---

## Part E: Other surfaces (awareness)

- **Android XR** (headsets and glasses) uses Compose spatial APIs. It's new. Watch for it, but don't
  build for it without a product reason.
- **ChromeOS / desktop windows:** covered by adaptive layouts (file 01): keyboard, mouse,
  resizable windows.
- **Quick Settings tiles** (`TileService` on the phone): for example "Start clinic shift".
- **App shortcuts** (static and dynamic, `ShortcutManagerCompat`): long-press the icon → "New
  appointment", "Today's schedule". Cheap and useful, and they also feed Google Assistant and
  launcher suggestions.

---

## Pitfalls

- Thinking Glance is normal Compose (no arbitrary composables, no live state collection).
- Relying on `updatePeriodMillis` for fresh data, or forgetting to update widgets after data changes.
- Showing patient names on home-screen widgets or waiting-room screens.
- Not clearing widgets on logout.
- Building a Wear app when bridged notifications would be enough.
- Ignoring rotary input and battery limits on Wear.
- Phone and Wear apps with different package names or signing keys (Data Layer fails).
- TV UI that can't be fully used with a D-pad.
- Planning an Android Auto app for a category that isn't allowed.

---

## Interview questions

1. How is Glance different from Jetpack Compose?
2. How do you keep a widget up to date without draining the battery?
3. What data is safe to show on a widget in a medical app?
4. When does an app need a dedicated Wear OS app vs bridged notifications?
5. What are tiles and complications, and how are they built?
6. How do the phone and watch apps exchange data?
7. What's special about building UI for TV?
8. Why can't most apps appear in Android Auto, and what can they do instead?

---

## Exercises

1. **Glance widget.** Build the "next appointment" widget with two responsive sizes, dynamic
   colors, RTL support, a refresh action, and updates after booking changes. Clear it on logout.
2. **Widget scheduling.** Schedule a WorkManager one-time job that updates the widget 10 minutes
   before each appointment ("starts in 10 min").
3. **Bridged notifications.** Improve appointment reminder notifications with actions and a
   `WearableExtender`. Test them on a Wear emulator paired with the phone emulator.
4. **Wear tile (optional).** Build a tile showing today's next two appointments, with data sent
   from the phone through `DataClient`.
5. **Waiting-room TV (optional).** Build a Compose for TV screen showing the live queue from
   your Phase 16 Realtime Database, with ticket numbers only, in EN/AR.
6. **App shortcuts.** Add static and dynamic shortcuts ("New appointment", "Today") to Pro.

---

## Resources (with what you'll learn there)

### Official documentation
- **Jetpack Glance: Create an app widget**: https://developer.android.com/develop/ui/compose/glance/create-app-widget
  - `GlanceAppWidget`, the receiver, manifest and provider info.
- **Glance: Manage and update widgets / Glance state**: https://developer.android.com/develop/ui/compose/glance/glance-app-widget
  - `update`/`updateAll`, state definitions, and WorkManager integration.
- **Glance: Build UI / Handle user interaction / Theming / Testing**: https://developer.android.com/develop/ui/compose/glance
  - Components, actions (`actionStartActivity`, `actionRunCallback`), `GlanceTheme`, and unit
    testing.
- **App widget quality guidelines** and **Generated previews**: https://developer.android.com/docs/quality-guidelines/widget-quality and https://developer.android.com/develop/ui/compose/glance/generated-previews
  - Visual and behavior standards, and the Android 15 picker previews.
- **Wear OS developer guide**: https://developer.android.com/training/wearables
  - App types (standalone), principles, and the Wear app quality guidelines.
- **Compose for Wear OS (Material 3)**: https://developer.android.com/training/wearables/compose
  - Lists, scaffolds, rotary input, and navigation on the watch.
- **Tiles**: https://developer.android.com/training/wearables/tiles
  - `TileService`, ProtoLayout, and refreshing tiles.
- **Complications**: https://developer.android.com/training/wearables/complications
  - Building data sources for watch faces.
- **Data Layer API**: https://developer.android.com/training/wearables/data/data-layer
  - `DataClient`, `MessageClient`, capabilities, and pairing requirements.
- **Health Services on Wear OS**: https://developer.android.com/health-and-fitness/guides/health-services
  - Measuring heart rate, exercises, and passive monitoring.
- **Notifications on Wear OS (bridging)**: https://developer.android.com/training/wearables/notifications
  - How phone notifications appear on the watch and how to improve them.
- **Compose for TV**: https://developer.android.com/training/tv/playback/compose
  - TV Material components, focus handling, and layout for the 10-foot UI.
- **Lock task mode (dedicated devices)**: https://developer.android.com/work/dpc/dedicated-devices/lock-task-mode
  - Kiosk setups for waiting-room displays.
- **Android for Cars: Car App Library and app categories**: https://developer.android.com/training/cars
  - Allowed categories, templates, and the review process.
- **App shortcuts**: https://developer.android.com/develop/ui/views/launch/shortcuts
  - Static, dynamic and pinned shortcuts with `ShortcutManagerCompat`.

### Samples, articles and talks (search by exact title)
- **"Glance samples"** (github.com/android/user-interface-samples, `AppWidget` folder) and **"platform-samples"**
  - Official widget samples with responsive layouts and actions.
- **"Wear OS samples"** (github.com/android/wear-os-samples) and **Horologist** (github.com/google/horologist)
  - Compose for Wear OS, tiles and Data Layer examples, plus the helper library Google uses.
- **"tv-samples"** (github.com/android/tv-samples)
  - Compose for TV catalog and focus examples.
- **"Building widgets with Glance"** / **"What's new in widgets"** (Android Developers Medium, Google I/O)
  - Glance architecture, updates, and the newer picker preview features.
- **"Designing for Wear OS"** (Wear OS design guidelines, developer.android.com/design/ui/wear)
  - Round screen layouts, glanceability and Material 3 for Wear.

---

## Checklist

- [ ] I can build a Glance widget, update it correctly, and keep it private
- [ ] I can decide when a Wear app is needed, and I know tiles, complications and the Data Layer
- [ ] I can build a D-pad friendly TV screen and set up kiosk mode
- [ ] I can explain the Android Auto category rules and decide "no car app" when right
- [ ] I share core modules across form factors

## My notes

_Write your 5-line summary here after finishing the file._
