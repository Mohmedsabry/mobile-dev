# Background Work: WorkManager, Services, Alarms and Push

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 01–02, Phase 1 coroutines

## Why it matters

A medical app must **reliably** remind patients of appointments and medication, sync data,
upload documents and receive doctor messages, even when it's closed. Android limits background work
to save battery: Doze, App Standby Buckets, execution limits, and OEM battery killers that are even
stricter. The wrong tool means reminders that never fire, or a Play policy rejection.

---

## 1. The decision tree

```
Must the work continue if the user leaves the screen?
├── No  → coroutine in viewModelScope / lifecycleScope
└── Yes → Exact time (alarm, medication at 08:00)?
    ├── Yes → AlarmManager exact alarm (+ permission) → notification
    └── No  → Must start NOW, and the user is aware (call, navigation, music, live upload)?
        ├── Yes → Foreground service with the right type
        │         (or a user-initiated data transfer job, Android 14+)
        └── No  → Guaranteed even after app close / reboot (sync, upload, cleanup)?
            ├── Yes → WorkManager
            └── No (just "finish saving if the screen closes") → app-scoped CoroutineScope
Started by the server? → FCM → then WorkManager / notification
```

---

## 2. Battery restrictions

### Doze (Android 6+)
When the device is unplugged, stationary and the screen is off, Doze kicks in: network suspended,
wake locks ignored, normal alarms and jobs deferred to **maintenance windows** that get rarer over
time. These still work: `setExactAndAllowWhileIdle`, `setAlarmClock`, and high-priority FCM.

### App Standby Buckets (Android 9+)
Buckets: **Active, Working set, Frequent, Rare, Restricted** (the last added in Android 12). Jobs
and alarms in rarer buckets get deferred, down to about once a day in Rare. Check with
`adb shell am get-standby-bucket <pkg>`.

### Background execution limits (Android 8+)
No background services while in the background, implicit broadcast limits, and background location
limits.

### Foreground service start restrictions (Android 12+)
You can't start a foreground service from the background, except: an exact alarm firing, a
high-priority FCM message, a notification interaction, and other listed exemptions.

### OEM battery killers
Xiaomi (MIUI/HyperOS), Huawei, Samsung, OnePlus, Oppo and Vivo kill apps far more aggressively, and
sometimes block WorkManager and alarms until the user enables "Autostart" or "No restrictions".
**dontkillmyapp.com** documents each vendor. A medication reminder app needs an onboarding step for
this.

`ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` exists, but Play restricts it to specific use cases.
Linking to the battery settings screen is always allowed.

---

## 3. WorkManager in depth

WorkManager is the recommended tool for **persistent work**. Requests are stored in its own SQLite
database, so they survive restarts and reboots, and it respects Doze and buckets. It uses
`JobScheduler` underneath.

```kotlin
@HiltWorker
class SyncAppointmentsWorker @AssistedInject constructor(
    @Assisted context: Context,
    @Assisted params: WorkerParameters,
    private val repository: AppointmentRepository,
) : CoroutineWorker(context, params) {
    override suspend fun doWork(): Result = try {
        repository.sync(inputData.getLong("since", 0L))
        Result.success()
    } catch (e: IOException) {
        if (runAttemptCount < 5) Result.retry() else Result.failure()
    }
}
```

Hilt setup: the `Application` implements `Configuration.Provider` with a `HiltWorkerFactory`, and
you remove the default `WorkManagerInitializer` from the manifest's startup provider.

```kotlin
val constraints = Constraints.Builder()
    .setRequiredNetworkType(NetworkType.CONNECTED)
    .setRequiresBatteryNotLow(true)
    .build()

val upload = OneTimeWorkRequestBuilder<UploadDocumentWorker>()
    .setConstraints(constraints)
    .setInputData(workDataOf("uri" to uri.toString()))
    .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
    .build()

val sync = PeriodicWorkRequestBuilder<SyncAppointmentsWorker>(6, TimeUnit.HOURS)
    .setConstraints(constraints)
    .build()

WorkManager.getInstance(context).apply {
    enqueueUniquePeriodicWork("sync", ExistingPeriodicWorkPolicy.UPDATE, sync)
    enqueueUniqueWork("upload-$docId", ExistingWorkPolicy.KEEP, upload)
}
```

| Unique policy | Meaning |
|---|---|
| `REPLACE` | cancel existing work, start the new one |
| `KEEP` | ignore the new request if it exists |
| `APPEND` / `APPEND_OR_REPLACE` | chain after the existing work |
| `UPDATE` | update the spec without restarting (periodic and one-time) |

Other features:
- **Chaining:** `beginUniqueWork(...).then(b).then(c).enqueue()`. Each step's output becomes the
  next step's input.
- **Expedited work** (Android 12+): `.setExpedited(OutOfQuotaPolicy.RUN_AS_NON_EXPEDITED_WORK_REQUEST)`
  for short, important, user-started work. It has a quota, and on older APIs it runs as a
  foreground service (implement `getForegroundInfo()`).
- **Long-running work** (more than 10 minutes): call `setForeground(ForegroundInfo(...))`.
- **Progress:** `setProgress(...)` in the worker, observed with `getWorkInfoByIdFlow(id)`.

Limits:
- a 10-minute execution window,
- periodic work at least every **15 minutes**, and never exact,
- constraints can delay work for hours.

Testing: the `work-testing` artifact provides `TestListenableWorkerBuilder`,
`WorkManagerTestInitHelper` and `TestDriver`.

---

## 4. Exact alarms for reminders

```kotlin
val alarmManager = context.getSystemService<AlarmManager>()!!
val pending = PendingIntent.getBroadcast(
    context, appointmentId.hashCode(),
    Intent(context, ReminderReceiver::class.java).putExtra("appointmentId", appointmentId),
    PendingIntent.FLAG_IMMUTABLE or PendingIntent.FLAG_UPDATE_CURRENT,
)
if (alarmManager.canScheduleExactAlarms()) {
    alarmManager.setExactAndAllowWhileIdle(AlarmManager.RTC_WAKEUP, triggerAtMillis, pending)
} else {
    alarmManager.setWindow(AlarmManager.RTC_WAKEUP, triggerAtMillis, 10 * 60_000L, pending)
}
```

| Android | Exact alarm permission |
|---|---|
| ≤ 11 | none |
| 12 | `SCHEDULE_EXACT_ALARM`: granted by default, the user can revoke it |
| 13+ (targetSdk 33+) | `SCHEDULE_EXACT_ALARM` **denied by default** for new installs (the user grants it in settings via `ACTION_REQUEST_SCHEDULE_EXACT_ALARM`), **or** `USE_EXACT_ALARM` (auto-granted, but Play allows it only for alarm-clock and calendar apps) |
| 14+ | the same; listen for `ACTION_SCHEDULE_EXACT_ALARM_PERMISSION_STATE_CHANGED` |

- `setAlarmClock()` is the most reliable option for user-visible alarms.
- **Alarms are cleared on reboot and app update.** Re-schedule from your database in receivers for
  `BOOT_COMPLETED` (permission `RECEIVE_BOOT_COMPLETED`) and `MY_PACKAGE_REPLACED`.
- Store reminder times as UTC `Instant`s. Re-schedule on `TIMEZONE_CHANGED` and `TIME_SET`.

---

## 5. Foreground services

```xml
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_CAMERA" />
<service android:name=".CallService" android:foregroundServiceType="camera|microphone"
    android:exported="false" />
```

```kotlin
ServiceCompat.startForeground(this, ID, notification,
    ServiceInfo.FOREGROUND_SERVICE_TYPE_CAMERA or ServiceInfo.FOREGROUND_SERVICE_TYPE_MICROPHONE)
```

Since Android 14 (targetSdk 34), **types are mandatory**. Each type needs its own permission and a
Play Console declaration:

| Type | Use / note |
|---|---|
| `camera`, `microphone` | video consultations |
| `phoneCall` | VoIP |
| `location` | navigation, tracking |
| `mediaPlayback` | audio/video playback |
| `health` | fitness and health sensors |
| `connectedDevice` | Bluetooth/USB devices |
| `dataSync` | **max ~6 h per day on Android 15**; prefer WorkManager or UIDT |
| `shortService` | about 3 minutes, no permission |
| `specialUse` | requires Play review |

Users can stop foreground services from the **Task Manager** (Android 13+). The notification needs
`POST_NOTIFICATIONS`.

**User-initiated data transfer (UIDT) jobs** (Android 14+): `JobInfo.Builder.setUserInitiated(true)`
is for large user-started uploads and downloads, such as medical documents.

---

## 6. FCM push

| | Notification message | Data message |
|---|---|---|
| App in background | **system shows it**; `onMessageReceived` NOT called | `onMessageReceived` called |
| App in foreground | `onMessageReceived` | `onMessageReceived` |

For medical apps, use **data messages** carrying IDs only (no health data in the payload). Fetch the
details securely, and decide what to show yourself.

- **High priority** wakes the device from Doze. Repeatedly sending high-priority messages that
  don't show a notification can get your app's messages deprioritized.
- **Normal priority** is delivered in maintenance windows.
- `onMessageReceived` has about **20 s**. Enqueue WorkManager for longer work.
- `onNewToken`: send the token to the backend through WorkManager so it's retried. Tokens change on
  reinstall, restore and data clear. Unregister on logout.

Notifications:
- **Channels** (Android 8+), one per category. Importance can't be changed after creation.
- **`POST_NOTIFICATIONS`** permission (Android 13+). Ask in context, not at first launch.
- `PendingIntent.FLAG_IMMUTABLE` is required unless mutability is needed (Android 12+).

---

## 7. A reliable reminder system

```
Booking → save reminder rows (Room: appointmentId, triggerAt UTC, type)
        → schedule exact alarms (24h, 1h before)
        → server sends FCM data push too (backup channel)
Boot / update / timezone change / exact-alarm permission granted → re-schedule from Room
Alarm → ReminderReceiver → notification (channel "Appointments") → tap → deep link (handle onNewIntent)
Daily periodic WorkManager sync → reconcile reminders (cancel for cancelled appointments)
```

---

## Pitfalls

1. WorkManager for exact-time reminders.
2. Alarms not re-scheduled after reboot or update.
3. Non-unique periodic work enqueued on every start.
4. Expecting `onMessageReceived` for notification messages in the background.
5. Health data in push payloads.
6. Missing foreground service types (`MissingForegroundServiceTypeException`).
7. Starting a foreground service from the background (`ForegroundServiceStartNotAllowedException`).
8. Ignoring OEM battery killers.
9. A `PendingIntent` without a mutability flag (crash on 12+).

---

## Interview questions

1. Coroutine vs WorkManager vs foreground service vs AlarmManager: one example each.
2. What is Doze and what still runs during it?
3. What are App Standby Buckets?
4. How does WorkManager guarantee execution? Why 15 minutes minimum?
5. Unique work policies?
6. Exact alarm changes in Android 12, 13 and 14?
7. Why re-register alarms on boot?
8. Notification vs data FCM messages for a medical app?
9. Foreground service types: what happens without one on Android 14?
10. Design a reliable appointment reminder system.

---

## Exercises

1. Implement section 7 in MedicaLab. Inspect with `adb shell dumpsys alarm | grep <pkg>`.
2. Doze test: `adb shell dumpsys deviceidle force-idle`, then `unforce`. Which alarms and jobs
   fire?
3. Bucket test: `adb shell am set-standby-bucket <pkg> rare` and watch the sync delay.
4. Worker tests with `TestListenableWorkerBuilder` (success, retry, failure).
5. Read dontkillmyapp.com for Xiaomi and Samsung. Write the in-app instructions.
6. Audit the patient app's reminder code against the pitfalls.

---

## Resources (with what you'll learn there)

### Official documentation
- **Background tasks overview**: https://developer.android.com/develop/background-work/background-tasks
  - Google's official categorization: immediate, long-running and deferrable work.
  - Which API fits each category (a decision chart similar to section 1).
- **Persistent work with WorkManager**: https://developer.android.com/develop/background-work/background-tasks/persistent
  - Defining work requests, constraints, unique work, chaining and observing.
  - Expedited and long-running work, with code samples for each.
- **Schedule alarms**: https://developer.android.com/develop/background-work/services/alarms/schedule
  - Exact vs inexact alarms.
  - The `SCHEDULE_EXACT_ALARM` vs `USE_EXACT_ALARM` rules and who is allowed to use each.
  - Re-scheduling after boot, plus best practices to save battery.
- **Foreground services**: https://developer.android.com/develop/background-work/services/fgs
  - How to declare and start them.
  - The full list of service types with required permissions.
  - Background start restrictions and their exemptions.
- **Foreground service types are required (Android 14)**: https://developer.android.com/about/versions/14/changes/fgs-types-required
  - The exact behavior change, the exception thrown, and the Play Console declaration needed.
- **Optimize for Doze and App Standby**: https://developer.android.com/training/monitoring-device-state/doze-standby
  - What Doze restricts and what is exempt.
  - The adb commands for testing Doze and standby.
- **App Standby Buckets**: https://developer.android.com/topic/performance/appstandby
  - The bucket definitions and the job/alarm limits per bucket.
- **User-initiated data transfer jobs**: https://developer.android.com/develop/background-work/background-tasks/uidt
  - When to use UIDT instead of a `dataSync` foreground service.
  - The required permission and the notification it shows.
- **FCM on Android**: https://firebase.google.com/docs/cloud-messaging/android/client
  - Setup, `onNewToken`, handling messages in foreground and background.
- **FCM message priority**: https://firebase.google.com/docs/cloud-messaging/android/message-priority
  - High vs normal priority.
  - Deprioritization if high-priority messages don't result in user-visible notifications.
- **Notification runtime permission**: https://developer.android.com/develop/ui/views/notifications/notification-permission
  - The Android 13 permission flow and best practices for asking in context.
- **Don't kill my app!**: https://dontkillmyapp.com
  - Per-vendor ranking of how aggressive each OEM is.
  - Step-by-step settings for users.
  - Developer workarounds and their limits.

### Articles and talks (search by exact title)
- **"WorkManager — Kotlin APIs"** and the **"WorkManager" series**, Pietro Maggi, *Android
  Developers* (Medium)
  - CoroutineWorker, testing workers, unique work.
  - Migrating from Firebase JobDispatcher/GcmNetworkManager.
- **"Customizing WorkManager — Fundamentals"** and **"…with Dagger"**, Florina Muntenescu & Pietro
  Maggi (Medium)
  - Custom `WorkerFactory`, on-demand initialization, and how Hilt's integration works underneath.
- **"WorkManager: Beyond the basics"**, Google I/O 2019 talk
  - Threading in WorkManager, unique work, chaining, testing, and observing with LiveData/Flow.
- **"Android 12 foreground service launch restrictions"**, *Android Developers* blog
  - Real migration examples from foreground services to expedited work.

---

## Checklist

- [ ] I can draw the decision tree from memory
- [ ] I built a reliable reminder system with boot re-scheduling
- [ ] I tested Doze and standby buckets with adb
- [ ] I wrote WorkManager tests
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
