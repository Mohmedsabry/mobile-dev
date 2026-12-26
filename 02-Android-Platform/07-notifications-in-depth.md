# Notifications in Depth

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 03 (background work) and 04 (permissions, intents), Phase 16 file 04 (FCM)

## Why it matters

For a medical app, notifications are often **the most important feature**:
- "Your appointment is in 1 hour."
- "Take your medicine now."
- "New message from Dr. Sara."
- "Your lab result is ready."

A missed medication reminder can harm a patient. A notification that shows "HIV test result
ready" on a lock screen is a privacy breach. Too many notifications make users turn them off
completely.

Seniors know channels, the permission flow, styles, actions, exact alarms, Doze, the lock-screen
privacy rules, and how to test all of it.

---

## 1. Basics: channels and importance

Since Android 8 (API 26), every notification belongs to a **channel**. **The user** controls each
channel's sound, vibration and importance in settings. **After you create a channel, you can't
change its importance from code.**

```kotlin
object Channels {
    const val REMINDERS = "appointment_reminders"
    const val MEDICATION = "medication_alarms"
    const val CHAT = "chat_messages"
    const val RESULTS = "lab_results"
    const val SYNC = "background_sync"
}

fun createChannels(context: Context) {
    val nm = NotificationManagerCompat.from(context)
    val group = NotificationChannelGroupCompat.Builder("medical").setName(context.getString(R.string.group_medical)).build()
    nm.createNotificationChannelGroup(group)
    nm.createNotificationChannelsCompat(listOf(
        NotificationChannelCompat.Builder(Channels.MEDICATION, NotificationManagerCompat.IMPORTANCE_HIGH)
            .setName(context.getString(R.string.channel_medication))
            .setDescription(context.getString(R.string.channel_medication_desc))
            .setGroup("medical").build(),
        NotificationChannelCompat.Builder(Channels.REMINDERS, NotificationManagerCompat.IMPORTANCE_DEFAULT)
            .setName(context.getString(R.string.channel_reminders)).setGroup("medical").build(),
        NotificationChannelCompat.Builder(Channels.CHAT, NotificationManagerCompat.IMPORTANCE_HIGH)
            .setName(context.getString(R.string.channel_chat)).build(),
        NotificationChannelCompat.Builder(Channels.RESULTS, NotificationManagerCompat.IMPORTANCE_DEFAULT)
            .setName(context.getString(R.string.channel_results)).build(),
        NotificationChannelCompat.Builder(Channels.SYNC, NotificationManagerCompat.IMPORTANCE_LOW)
            .setName(context.getString(R.string.channel_sync)).build(),
    ))
}
```

- **Importance:**
  - **HIGH:** sound + heads-up (peeks on screen).
  - **DEFAULT:** sound.
  - **LOW:** no sound.
  - **MIN:** no sound, collapsed, no status bar icon.
- Create channels at app start (it's cheap and idempotent). Channel names are shown to users, so
  translate them (EN/AR/FR). When the language changes, call `createNotificationChannels` again
  to update the names.
- **One channel per type of message**, so users can mute chat without muting medication alarms.
- To "change" importance you must delete the channel and create a new id. The user's settings
  are lost, so plan your channels carefully.
- You can open the channel settings directly:
  `Intent(Settings.ACTION_CHANNEL_NOTIFICATION_SETTINGS).putExtra(Settings.EXTRA_APP_PACKAGE, pkg).putExtra(Settings.EXTRA_CHANNEL_ID, id)`.

---

## 2. The notification permission (Android 13+)

`POST_NOTIFICATIONS` is a **runtime permission** on API 33+.
- Apps targeting 33+ must ask for it. Until it's granted, your notifications are not shown
  (except some foreground service and media cases, which appear only in the task manager).
- **Ask in context**, not at the first launch: for example, after the patient books
  ("Get a reminder before your appointment?"). If the user denies twice, the system stops showing
  the dialog. Then send them to settings.

```kotlin
@Composable
fun ReminderOptIn(onDone: () -> Unit) {
    val context = LocalContext.current
    val launcher = rememberLauncherForActivityResult(ActivityResultContracts.RequestPermission()) { onDone() }
    Button(onClick = {
        if (Build.VERSION.SDK_INT >= 33 &&
            ContextCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS) != PackageManager.PERMISSION_GRANTED
        ) launcher.launch(Manifest.permission.POST_NOTIFICATIONS) else onDone()
    }) { Text(stringResource(R.string.remind_me)) }
}
```

- Before posting, check `NotificationManagerCompat.from(ctx).areNotificationsEnabled()`, and also
  check whether that **channel** is blocked (`getNotificationChannelCompat(id)?.importance == IMPORTANCE_NONE`).
  Show an in-app banner when medication reminders are disabled.

---

## 3. Building good notifications

```kotlin
fun showAppointmentReminder(context: Context, appt: AppointmentUi) {
    val open = PendingIntent.getActivity(
        context, appt.id.hashCode(),
        Intent(Intent.ACTION_VIEW, "medicaprof://appointments/${appt.id}".toUri(), context, MainActivity::class.java),
        PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT,
    )
    val confirm = PendingIntent.getBroadcast(
        context, appt.id.hashCode() + 1,
        Intent(context, AppointmentActionReceiver::class.java).setAction(ACTION_CONFIRM).putExtra(EXTRA_ID, appt.id),
        PendingIntent.FLAG_IMMUTABLE,
    )
    val notification = NotificationCompat.Builder(context, Channels.REMINDERS)
        .setSmallIcon(R.drawable.ic_stat_medica)              // monochrome, transparent background
        .setColor(ContextCompat.getColor(context, R.color.brand))
        .setContentTitle(context.getString(R.string.reminder_title, appt.timeLabel))
        .setContentText(context.getString(R.string.reminder_text, appt.clinicName))
        .setContentIntent(open)
        .setAutoCancel(true)
        .addAction(R.drawable.ic_check, context.getString(R.string.confirm), confirm)
        .setCategory(NotificationCompat.CATEGORY_REMINDER)
        .setVisibility(NotificationCompat.VISIBILITY_PRIVATE)  // see section 6
        .setPublicVersion(publicVersion(context))              // what the lock screen shows
        .setWhen(appt.startEpochMillis).setShowWhen(true)
        .build()

    if (ActivityCompat.checkSelfPermission(context, Manifest.permission.POST_NOTIFICATIONS) == PackageManager.PERMISSION_GRANTED) {
        NotificationManagerCompat.from(context).notify(TAG_APPOINTMENT, appt.id.hashCode(), notification)
    }
}
```

**Details that matter:**
- **Small icon:** white shape on a transparent background. Colored icons show as a white square.
- **PendingIntent:** always use `FLAG_IMMUTABLE` (required on API 31+ unless you need mutability,
  for example for inline reply). Use **unique request codes** per item, or the extras of one
  notification overwrite another's.
- **Deep links:** open the right screen with a proper back stack (Navigation deep links or
  `TaskStackBuilder`). Test the cold-start case, where the app process is dead.
- **Ids and tags:** a stable id per item (`appointmentId`), so updates replace the notification
  instead of adding a new one, and you can cancel it when the appointment is cancelled.
- **Trampolines are blocked (API 31+):** a notification tap can't start a service or receiver
  that then starts an activity. Point the `PendingIntent` directly at the activity.

### Styles
- `BigTextStyle`: long text (instructions).
- `InboxStyle`: several lines ("3 new results").
- `BigPictureStyle`: an image (not medical images: privacy).
- **`MessagingStyle`:** for chat. It's required for conversation features: people and avatars,
  the conversation section, bubbles, Android Auto and Wear replies.
- `ProgressStyle` / `setProgress`: uploads and downloads. Newer Android versions also add a
  progress-centric style for journeys like "doctor on the way". Check its availability.
- `DecoratedCustomViewStyle`: custom layout. Use rarely, and it must look right in dark mode.

### Chat: conversations, inline reply, grouping

```kotlin
val me = Person.Builder().setName(context.getString(R.string.you)).build()
val doctor = Person.Builder().setName("Dr. Sara").setKey("doctor_42").setIcon(avatarIcon).build()

val reply = RemoteInput.Builder(KEY_REPLY).setLabel(context.getString(R.string.reply)).build()
val replyIntent = PendingIntent.getBroadcast(context, threadId.hashCode(),
    Intent(context, ReplyReceiver::class.java).putExtra(EXTRA_THREAD, threadId),
    PendingIntent.FLAG_MUTABLE or PendingIntent.FLAG_UPDATE_CURRENT)   // MUTABLE: RemoteInput fills it

val style = NotificationCompat.MessagingStyle(me).also { s ->
    messages.forEach { s.addMessage(it.text, it.timeMillis, if (it.fromMe) null else doctor) }
}
NotificationCompat.Builder(context, Channels.CHAT)
    .setSmallIcon(R.drawable.ic_stat_medica)
    .setStyle(style)
    .setShortcutId(threadId)                       // links to a long-lived sharing shortcut → conversation section
    .addAction(NotificationCompat.Action.Builder(R.drawable.ic_reply, context.getString(R.string.reply), replyIntent)
        .addRemoteInput(reply).setSemanticAction(NotificationCompat.Action.SEMANTIC_ACTION_REPLY).build())
    .setGroup("chat")
    .build()
```

- After the user replies, **update the notification** with the new message (or cancel it).
  Otherwise the spinner keeps spinning.
- **Groups:** with 4+ notifications Android groups them automatically. Post a **summary**
  notification (`setGroupSummary(true)`) to control how the group looks.

---

## 4. Scheduling: WorkManager vs AlarmManager vs push

| Need | Tool |
|---|---|
| Server-driven event (new message, result ready) | **FCM data message** → build the notification in the app (Phase 16 file 04) |
| Reminder at an approximate time ("about 1 hour before") | **WorkManager** with an initial delay, or an inexact alarm |
| Must fire at an **exact** time, even in Doze (medication dose at 08:00) | **AlarmManager** `setExactAndAllowWhileIdle`, or `setAlarmClock` for user-visible alarms |
| Repeating daily reminders | schedule the **next** exact alarm each time one fires (exact repeating alarms aren't exact) |

### Exact alarms and their permissions
- `SCHEDULE_EXACT_ALARM`: on Android 14+ it's **denied by default** for new installs of most apps.
  The user grants it in settings. Check with `alarmManager.canScheduleExactAlarms()`, and listen
  for `ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED`.
- `USE_EXACT_ALARM`: granted automatically, but **Play allows it only for alarm clock and
  calendar apps** as the core function. A medication reminder app may qualify. Check the policy
  and declare it carefully.
- `setAlarmClock()` shows an alarm icon in the status bar and is the most reliable. Use it for
  real medication alarms.

```kotlin
fun scheduleDose(context: Context, dose: Dose) {
    val am = context.getSystemService<AlarmManager>()!!
    val pi = PendingIntent.getBroadcast(context, dose.id.hashCode(),
        Intent(context, DoseAlarmReceiver::class.java).putExtra(EXTRA_DOSE_ID, dose.id),
        PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT)
    if (Build.VERSION.SDK_INT < 31 || am.canScheduleExactAlarms()) {
        am.setExactAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, dose.atEpochMillis, pi)
    } else {
        am.setAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, dose.atEpochMillis, pi)  // inexact fallback + in-app banner
    }
}
```

**Alarms are lost** on reboot, on app update, and when the user changes the time or time zone.
- Re-schedule them from a receiver for `BOOT_COMPLETED` (`RECEIVE_BOOT_COMPLETED`),
  `MY_PACKAGE_REPLACED`, `TIME_SET` and `TIMEZONE_CHANGED`.
- Keep the schedule in **Room** as the source of truth.
- A user who **force-stops** the app loses all alarms until they open it again.

### Time zones
Store dose times as **local wall-clock times** ("08:00 every day") plus a zone rule, and compute
the next `Instant` with `java.time` (`ZonedDateTime`). A patient who travels from Cairo to Paris
probably still wants "08:00 local". An appointment, by contrast, is a fixed instant in the
clinic's zone (Phase 11 file 04, time zones).

### Full-screen intents (alarm-like UI)
- `setFullScreenIntent(pi, true)` shows an activity over the lock screen, like an incoming call or
  alarm.
- On Android 14+, `USE_FULL_SCREEN_INTENT` is only granted by default to calling and alarm apps
  (Play policy). Check `NotificationManager.canUseFullScreenIntent()`. Otherwise it falls back to
  a heads-up notification.

### Doze, App Standby and OEM battery killers
- In Doze, normal alarms, jobs and network access are delayed. Only `…AllowWhileIdle`,
  `setAlarmClock`, and **high-priority FCM** messages get through (with limits).
- **High-priority FCM** is only for messages that show a user-visible notification. If you abuse
  it, it gets downgraded to normal priority.
- **OEM battery optimizations** (Xiaomi, Huawei, Samsung, Oppo, …) can kill reminders. For
  critical reminders, show a guide to allow the app in battery settings (see dontkillmyapp.com),
  or ask to be exempt (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`, but Play allows it only for
  specific use cases).

---

## 5. Notifications from FCM

- Prefer **data messages**, and build the notification in the app: localized text, correct
  channel, privacy rules, grouping, and dedupe with the same id.
- **Notification messages** are shown by the system when the app is in the background, without
  your code. They're simpler, but you lose control.
- Your `FirebaseMessagingService.onMessageReceived` has about **10 seconds**. Do heavy work in
  WorkManager (an expedited job).
- **Don't put PHI in the push payload.** Send `{type: "result_ready", id: "r_123"}` and fetch the
  details over an authenticated API. Push payloads go through Google's servers.

---

## 6. Privacy on the lock screen

- `VISIBILITY_PRIVATE` + `setPublicVersion(...)`: the lock screen shows a generic version ("New
  update from MedicaLab"). The full content appears after unlock.
- `VISIBILITY_SECRET`: nothing on the lock screen.
- **Default for medical content:** no diagnosis, no test name, no medicine name on the lock screen.
  Offer a setting: "Show details on lock screen".
- Users can also hide sensitive content globally in system settings. Respect that, don't work
  around it.
- Android 15+ can hide notification content from screen sharing and recording. Still, never put
  OTP codes or PHI in notifications that don't need them.
- Cancel notifications on **logout**: `NotificationManagerCompat.cancelAll()`, and cancel the
  scheduled alarms of that user.

---

## 7. Foreground service notifications

- A foreground service must show a notification. Android 14+ requires a **foreground service
  type** (`dataSync`, `location`, `mediaPlayback`, `camera`, `microphone`, `phoneCall`,
  `shortService`, …) and its permission.
- On Android 13+ users can dismiss foreground service notifications. The service keeps running.
- Make it useful: upload progress, "Sharing location with patient", a stop action.
- Prefer WorkManager (`setForeground` for long work, which builds this notification for you).

---

## 8. Measuring and testing

- **Measure:** notification opt-in rate, channel blocks (`getNotificationChannel(id).importance`),
  open rate per type, and "notifications disabled" events. If users block chat, maybe it's too
  noisy.
- **Unit tests:** test the "what to show" logic (texts, privacy, ids, channels) as pure functions.
- **Robolectric:** `ShadowNotificationManager` to check posted notifications.
- **Instrumented tests:** UI Automator can open the shade (`device.openNotification()`) and click
  actions.
- **Manual matrix:** foreground / background / killed, Doze (`adb shell dumpsys deviceidle
  force-idle`), locked screen, Android 12/13/14/15+, RTL, dark mode, and Xiaomi/Samsung devices.
- **Alarms:** `adb shell dumpsys alarm | grep com.medicaprof` lists scheduled alarms. Test reboot
  and time zone changes.

---

## Pitfalls

- One channel for everything, so users mute the critical reminders too.
- Asking for `POST_NOTIFICATIONS` on first launch, without context.
- Mutable `PendingIntent` without need, or the same request code for different items.
- Notification trampolines (tap → service → activity), which are blocked on API 31+.
- PHI in push payloads or on the lock screen.
- Medication reminders with WorkManager or inexact alarms, so they fire late in Doze.
- Not re-scheduling alarms after reboot, update or time zone change.
- Assuming `SCHEDULE_EXACT_ALARM` is granted on Android 14+.
- Abusing high-priority FCM.
- Forgetting to update the notification after an inline reply.
- Not cancelling notifications and alarms on logout.

---

## Interview questions

1. What are notification channels, and why can't you change a channel's importance later?
2. How do you handle the notification permission on Android 13+?
3. How would you build reliable medication reminders? Which APIs, and what can break them?
4. `SCHEDULE_EXACT_ALARM` vs `USE_EXACT_ALARM`: what's the difference?
5. What happens to alarms after a reboot or an app update?
6. Data vs notification FCM messages: which do you prefer, and why?
7. How do you protect medical information on the lock screen?
8. What is a notification trampoline, and why is it blocked?
9. How does `MessagingStyle` improve chat notifications?
10. How do you test notifications in Doze?

---

## Exercises

1. **Channels.** Define the channel set for MedicaProf / Pro (reminders, chat, results, sync) with
   translated names, and a settings row that opens each channel's system settings.
2. **Permission in context.** Ask for `POST_NOTIFICATIONS` after the first booking. Show an
   in-app banner when reminders are disabled (globally or per channel).
3. **Medication alarms.** Store doses in Room. Schedule exact alarms with fallback. Re-schedule on
   boot, update and time zone change. Write a test for the "next fire time" calculation across
   DST and travel.
4. **Chat notifications.** `MessagingStyle` with avatars, inline reply, grouping with a summary,
   and an update after reply.
5. **Privacy.** Add public versions to all medical notifications and a "show details on lock
   screen" setting. Cancel everything on logout.
6. **Test matrix.** Run your notifications through foreground, background, killed, Doze and
   reboot. Write down the results.

---

## Resources (with what you'll learn there)

### Official documentation
- **Notifications overview**: https://developer.android.com/develop/ui/views/notifications
  - Anatomy, lock screen behavior, heads-up, grouping, and the history of changes per version.
- **Create and manage notification channels**: https://developer.android.com/develop/ui/views/notifications/channels
  - Importance levels, groups, opening channel settings, and deleting channels.
- **Notification runtime permission**: https://developer.android.com/develop/ui/views/notifications/notification-permission
  - API 33+ behavior, best practices for asking, and exemptions.
- **Create a notification / Expandable notifications / Group notifications**: https://developer.android.com/develop/ui/views/notifications/build-notification
  - Builders, actions, styles, summaries and auto-grouping.
- **Conversations / People and conversations**: https://developer.android.com/develop/ui/views/notifications/conversations
  - `MessagingStyle`, sharing shortcuts, the conversation section, and bubbles.
- **Schedule alarms**: https://developer.android.com/develop/background-work/services/alarms/schedule
  - Exact vs inexact alarms, `setAlarmClock`, the exact alarm permissions, and Doze behavior.
- **Behavior changes: Android 14 (exact alarms denied by default, full-screen intent limits)**: https://developer.android.com/about/versions/14/behavior-changes-14
  - The permission changes that affect reminder apps.
- **Optimize for Doze and App Standby**: https://developer.android.com/training/monitoring-device-state/doze-standby
  - What's restricted in Doze, and how to test with adb.
- **Notification trampoline restrictions**: https://developer.android.com/about/versions/12/behavior-changes-12#notification-trampolines
  - Why taps must open activities directly.
- **Foreground service types**: https://developer.android.com/develop/background-work/services/fgs/service-types
  - Required types and permissions on Android 14+.
- **Play Console: Exact alarm permission policy / Full-screen intent policy**: https://support.google.com/googleplay/android-developer/answer/12253906
  - Which apps may use `USE_EXACT_ALARM` and full-screen intents.
- **FCM: Message types and Android message priority**: https://firebase.google.com/docs/cloud-messaging/android/message-priority
  - High vs normal priority, Doze, and deprioritization.

### Articles and tools (search by exact title)
- **"Don't kill my app!"**: https://dontkillmyapp.com/
  - Device-by-device guides to OEM battery killers, with workarounds for users and developers.
- **"Notifying your users with FCM"** / **"Best practices for notifications"** (Android Developers Medium)
  - Data vs notification messages, channels, and keeping users opted in.
- **"Android Notifications: an elegant way to build and display"** (community articles on ProAndroidDev; search by title)
  - Practical patterns for a notification layer with Hilt and testing.
- **Material Design: Notifications** (m3.material.io and Android design guidelines)
  - Content guidelines: what to say, when to notify, and how to avoid notification fatigue.

---

## Checklist

- [ ] My channels separate critical from non-critical notifications, with translated names
- [ ] I ask for the permission in context and detect disabled channels
- [ ] My medication reminders use exact alarms with fallbacks and survive reboot / time changes
- [ ] My notifications are private on the lock screen and cleared on logout
- [ ] I tested in background, killed, Doze and after reboot

## My notes

_Write your 5-line summary here after finishing the file._
