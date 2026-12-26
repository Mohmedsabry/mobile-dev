# Bluetooth Low Energy and Health Connect

> **Status:** ✅ Written in full · **Time:** ~7 hours · **Prerequisites:** Phase 2 files 03 (background work) and 04 (permissions), Phase 1 file 09 (Flow), Phase 8 file 04 (privacy)

## Why it matters

Health apps increasingly read data from **devices**: blood pressure monitors, glucose meters,
pulse oximeters, scales, thermometers, smartwatches. There are two ways to get this data:

1. **Directly over Bluetooth Low Energy (BLE):** your app talks to the device. You have full
   control, but BLE on Android is famously hard.
2. **Through Health Connect:** Android's on-device health data hub. Other apps (Samsung Health,
   Fitbit, device makers' apps) write data there, and your app reads it with the user's
   permission.

For MedicaLab, a patient could share home blood pressure readings with their doctor before a
visit. Seniors know both paths, the permissions, the **privacy rules**, and how to make BLE
reliable.

---

## Part A: Bluetooth Low Energy

### 1. The BLE model (GATT)

```
Peripheral (BP monitor)                    Central (phone)
  GATT server                                GATT client
   └─ Service  0x1810 Blood Pressure
       ├─ Characteristic 0x2A35 BP Measurement   (indicate)
       │    └─ Descriptor 0x2902 CCCD            (write 0x0200 to enable indications)
       └─ Characteristic 0x2A49 BP Feature       (read)
   └─ Service  0x180A Device Information
   └─ Service  0x180F Battery
```

- **Advertising:** the peripheral broadcasts small packets with its name and service UUIDs. The
  phone **scans** for them.
- **Connection → service discovery → read / write / notify / indicate.**
  - **Notify:** no acknowledgment, fast.
  - **Indicate:** acknowledged, reliable. Medical profiles often use indications.
- **Standard health profiles** (defined by the Bluetooth SIG), with 16-bit UUIDs:

| Service | UUID | Main characteristic |
|---|---|---|
| Blood Pressure | `0x1810` | BP Measurement `0x2A35` (indicate) |
| Glucose | `0x1808` | Glucose Measurement `0x2A18` + Record Access Control Point `0x2A52` |
| Heart Rate | `0x180D` | Heart Rate Measurement `0x2A37` (notify) |
| Health Thermometer | `0x1809` | Temperature Measurement `0x2A1C` (indicate) |
| Pulse Oximeter | `0x1822` | PLX Spot-Check / Continuous Measurement |
| Weight Scale | `0x181D` | Weight Measurement `0x2A9D` |

  16-bit UUIDs expand to `0000XXXX-0000-1000-8000-00805F9B34FB`. Many cheap devices use
  **proprietary** services instead. Then you need the vendor's protocol documentation or SDK.

### 2. Permissions

```xml
<!-- Android 12+ (API 31+) -->
<uses-permission android:name="android.permission.BLUETOOTH_SCAN"
    android:usesPermissionFlags="neverForLocation" tools:targetApi="s"/>
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT"/>
<!-- Android 11 and below -->
<uses-permission android:name="android.permission.BLUETOOTH" android:maxSdkVersion="30"/>
<uses-permission android:name="android.permission.BLUETOOTH_ADMIN" android:maxSdkVersion="30"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" android:maxSdkVersion="30"/>
<uses-feature android:name="android.hardware.bluetooth_le" android:required="false"/>
```

- `neverForLocation` says that you don't use scans to find the user's location. Then you don't
  need location permission on API 31+ (but some beacon results are filtered out).
- **Companion Device Manager (CDM)** is often better. The system shows a device picker
  (filtered by name or service), and your app gets that **one** device without the scan
  permission. It also lets your app run in the background when the device is nearby. Use it for
  "pair my BP monitor".

### 3. Scan, connect, subscribe

```kotlin
val BP_SERVICE: UUID = UUID.fromString("00001810-0000-1000-8000-00805f9b34fb")
val BP_MEASUREMENT: UUID = UUID.fromString("00002a35-0000-1000-8000-00805f9b34fb")
val CCCD: UUID = UUID.fromString("00002902-0000-1000-8000-00805f9b34fb")

@RequiresPermission(Manifest.permission.BLUETOOTH_SCAN)
fun scanForBpMonitors(scanner: BluetoothLeScanner): Flow<ScanResult> = callbackFlow {
    val callback = object : ScanCallback() {
        override fun onScanResult(callbackType: Int, result: ScanResult) { trySend(result) }
        override fun onScanFailed(errorCode: Int) { close(IllegalStateException("scan failed $errorCode")) }
    }
    val filters = listOf(ScanFilter.Builder().setServiceUuid(ParcelUuid(BP_SERVICE)).build())
    val settings = ScanSettings.Builder().setScanMode(ScanSettings.SCAN_MODE_LOW_LATENCY).build()
    scanner.startScan(filters, settings, callback)
    awaitClose { scanner.stopScan(callback) }   // always stop: scans drain battery
}.timeout(15.seconds)   // never scan forever
```

```kotlin
@SuppressLint("MissingPermission") // checked by the caller
class BpMonitorConnection(private val context: Context, private val device: BluetoothDevice) {
    private var gatt: BluetoothGatt? = null
    val readings = MutableSharedFlow<BloodPressureReading>(extraBufferCapacity = 16)

    private val callback = object : BluetoothGattCallback() {
        override fun onConnectionStateChange(g: BluetoothGatt, status: Int, newState: Int) {
            if (status == BluetoothGatt.GATT_SUCCESS && newState == BluetoothProfile.STATE_CONNECTED) {
                g.discoverServices()
            } else {
                g.close(); gatt = null   // ALWAYS close on disconnect/error (status 133 is common: retry later)
            }
        }
        override fun onServicesDiscovered(g: BluetoothGatt, status: Int) {
            val ch = g.getService(BP_SERVICE)?.getCharacteristic(BP_MEASUREMENT) ?: return
            g.setCharacteristicNotification(ch, true)
            val cccd = ch.getDescriptor(CCCD)
            if (Build.VERSION.SDK_INT >= 33) g.writeDescriptor(cccd, BluetoothGattDescriptor.ENABLE_INDICATION_VALUE)
            else { @Suppress("DEPRECATION") cccd.value = BluetoothGattDescriptor.ENABLE_INDICATION_VALUE; @Suppress("DEPRECATION") g.writeDescriptor(cccd) }
        }
        override fun onCharacteristicChanged(g: BluetoothGatt, ch: BluetoothGattCharacteristic, value: ByteArray) {
            if (ch.uuid == BP_MEASUREMENT) readings.tryEmit(parseBloodPressure(value))
        }
    }

    fun connect() { gatt = device.connectGatt(context, false, callback, BluetoothDevice.TRANSPORT_LE) }
    fun disconnect() { gatt?.disconnect() }   // onConnectionStateChange → close()
}
```

### 4. Parsing the data: real binary formats

The BP Measurement characteristic: a **flags** byte, then systolic, diastolic and mean arterial
pressure as **SFLOAT** (16 bits: a 4-bit signed exponent and a 12-bit signed mantissa), then
optional fields depending on the flags.

```kotlin
data class BloodPressureReading(val systolic: Float, val diastolic: Float, val map: Float,
                                val unit: String, val pulse: Float?, val time: LocalDateTime?)

fun parseBloodPressure(v: ByteArray): BloodPressureReading {
    val flags = v[0].toInt()
    var i = 1
    fun sfloat(): Float {
        val raw = (v[i].toInt() and 0xFF) or ((v[i + 1].toInt() and 0xFF) shl 8); i += 2
        var mantissa = raw and 0x0FFF
        var exponent = raw shr 12
        if (mantissa >= 0x0800) mantissa -= 0x1000   // sign-extend 12 bits
        if (exponent >= 0x8) exponent -= 0x10        // sign-extend 4 bits
        return (mantissa * 10.0.pow(exponent)).toFloat()
    }
    val sys = sfloat(); val dia = sfloat(); val map = sfloat()
    val unit = if (flags and 0x01 == 0) "mmHg" else "kPa"
    val time = if (flags and 0x02 != 0) {
        val year = (v[i].toInt() and 0xFF) or ((v[i + 1].toInt() and 0xFF) shl 8)
        LocalDateTime.of(year, v[i + 2].toInt(), v[i + 3].toInt(), v[i + 4].toInt(), v[i + 5].toInt(), v[i + 6].toInt())
            .also { i += 7 }
    } else null
    val pulse = if (flags and 0x04 != 0) sfloat() else null
    return BloodPressureReading(sys, dia, map, unit, pulse, time)
}
```

Unit-test parsers with **byte arrays from the specification examples** and from real devices.
Special SFLOAT values (NaN, NRes, ±infinity) also exist. Handle them as "invalid reading".

### 5. Making BLE reliable

- **One GATT operation at a time.** Android doesn't queue them. A second `writeDescriptor`
  before the first finishes **fails silently**. Build a **command queue** (a `Channel` or a
  `Mutex`, Phase 1 files 07–09) that waits for each callback.
- **Always `close()` the `BluetoothGatt`** when you are done or after errors. There's a limited
  number of GATT clients. Leaked ones cause the famous **status 133** errors.
- **Retry with backoff** on connection failures. Turning Bluetooth off and on (asking the user)
  sometimes fixes a stuck stack.
- **MTU:** the default payload is 20 bytes. Call `requestMtu(247)` for bigger transfers.
- **Bonding (pairing):** some medical devices require it (encrypted link). Handle the system
  pairing dialog and `ACTION_BOND_STATE_CHANGED`.
- **Device behavior:** many BP monitors connect only for a few seconds after a measurement, then
  send stored readings and disconnect. Your app must be listening (CDM presence observing, or a
  foreground service while the user is measuring).
- **Use a library:** **Nordic's Kotlin BLE Library** (Android) or **Kable** (Kotlin Multiplatform)
  give you coroutine APIs and queuing. They save weeks.
- **Testing:**
  - unit-test parsers and the state machine with fakes,
  - use **nRF Connect** (on a second phone) as a **simulated peripheral** with a BP service
    (GATT server configuration),
  - test with real devices from several brands.

### 6. Medical device considerations
- If your app **controls** a medical device or **makes clinical decisions** from its data, the app
  may itself be regulated (SaMD, file 07). Displaying and sharing readings is usually lower risk,
  but ask.
- Validate readings (physiological ranges). Show the device's timestamp **and** the receive
  time. Mark manual entries vs device readings.
- Standards you may hear about: the IEEE 11073 personal health device family and the Continua
  guidelines.

---

## Part B: Health Connect

### 7. What Health Connect is

- An **on-device** store of health and fitness data, with per-data-type permissions controlled
  by the user. It's **part of the system on Android 14+**. On Android 9–13 it's an app from Play.
- Apps write records (steps, heart rate, blood pressure, blood glucose, weight, sleep, exercise,
  nutrition, …). Other apps read them with permission.
- It replaces the **Google Fit APIs**, which are deprecated and being shut down. Migrate any Fit
  code.
- No cloud: data stays on the device, unless an app uploads it (your app must explain that to
  the user).

### 8. Setup and permissions

```kotlin
// Availability
when (HealthConnectClient.getSdkStatus(context)) {
    HealthConnectClient.SDK_UNAVAILABLE -> { /* not supported: hide the feature */ }
    HealthConnectClient.SDK_UNAVAILABLE_PROVIDER_UPDATE_REQUIRED -> {
        // Android 13 and below: open Play to install/update Health Connect
        val uri = "market://details?id=com.google.android.apps.healthdata&url=healthconnect%3A%2F%2Fonboarding"
        context.startActivity(Intent(Intent.ACTION_VIEW).setPackage("com.android.vending").setData(Uri.parse(uri)))
    }
    else -> { /* SDK_AVAILABLE */ }
}
val client = HealthConnectClient.getOrCreate(context)

val permissions = setOf(
    HealthPermission.getReadPermission(BloodPressureRecord::class),
    HealthPermission.getReadPermission(HeartRateRecord::class),
    HealthPermission.getWritePermission(BloodPressureRecord::class),
)

@Composable
fun ConnectHealthButton(onGranted: () -> Unit) {
    val launcher = rememberLauncherForActivityResult(
        PermissionController.createRequestPermissionResultContract(),
    ) { granted -> if (granted.containsAll(permissions)) onGranted() }
    Button(onClick = { launcher.launch(permissions) }) { Text(stringResource(R.string.connect_health_connect)) }
}
```

**Manifest requirements:**
- `<uses-permission android:name="android.permission.health.READ_BLOOD_PRESSURE"/>` (and one per
  data type and access).
- A **privacy policy / rationale screen**: an activity that handles
  `androidx.health.ACTION_SHOW_PERMISSIONS_RATIONALE` (Android 13 and below), and an activity-alias
  for `android.intent.action.VIEW_PERMISSION_USAGE` with category
  `android.intent.category.HEALTH_PERMISSIONS` (Android 14+). Without it, the permission dialog
  won't appear.
- **Play Console:** a Health apps declaration explaining why you need each data type. Ask
  only for what you use. Reviewers check this.

### 9. Reading, aggregating, writing, syncing

```kotlin
suspend fun lastWeekBloodPressure(client: HealthConnectClient): List<BloodPressureRecord> {
    val end = Instant.now()
    val response = client.readRecords(
        ReadRecordsRequest(
            recordType = BloodPressureRecord::class,
            timeRangeFilter = TimeRangeFilter.between(end.minus(7, ChronoUnit.DAYS), end),
        )
    )
    return response.records   // page with response.pageToken for large ranges
}
// record.systolic.inMillimetersOfMercury, record.diastolic…, record.time, record.metadata.dataOrigin.packageName

suspend fun weeklySteps(client: HealthConnectClient, start: Instant, end: Instant): Long? =
    client.aggregate(
        AggregateRequest(metrics = setOf(StepsRecord.COUNT_TOTAL), timeRangeFilter = TimeRangeFilter.between(start, end))
    )[StepsRecord.COUNT_TOTAL]
// Use aggregate for totals: it removes duplicates when several apps write steps
```

- **Writing:** `client.insertRecords(listOf(BloodPressureRecord(...)))` with **metadata**: the
  recording method (manual entry vs device), the device info, and a `clientRecordId` for
  idempotent upserts. (Metadata construction changed in recent versions. Check the current API.)
- **Syncing changes:** `getChangesToken(ChangesTokenRequest(setOf(BloodPressureRecord::class)))`,
  then `getChanges(token)` later returns inserts and deletes since the token. Use it in a periodic
  WorkManager job to sync new readings to your server (with consent).
- **History limit:** by default, apps can read data from **30 days before** the first permission
  grant. Older data needs the history read permission (`PERMISSION_READ_HEALTH_DATA_HISTORY`).
- **Background reads** need the background read permission (`READ_HEALTH_DATA_IN_BACKGROUND`).
  Check feature availability with `client.features`.
- **Rate limits:** Health Connect limits API calls, especially in the background. Batch reads
  and use the changes API.
- **Medical records (FHIR):** newer Android versions add a medical records API for personal
  health records in FHIR format (immunizations, lab results, …), with its own permissions.
  It's newer, so check its status and availability.

### 10. Privacy and product design
- Show **where data came from** (`dataOrigin`: "from Omron Connect") and when.
- **Consent for leaving the device:** "Share my blood pressure readings with Dr. Ahmed" is a
  separate, explicit, revocable consent. Log it in your audit trail (Phase 11 file 05).
- Handle **revoked permissions** at any time (the user can remove them in settings). Check
  `getGrantedPermissions()` before each sync.
- Health data is **special category** data (GDPR art. 9, Egypt's PDPL sensitive data). Encrypt it
  at rest on your server, minimize retention, and don't use it for ads (file 05).
- Doctors must see clearly whether readings are home readings (device or manual) or clinic
  readings.

---

## Pitfalls

- Running several GATT operations at once without a queue.
- Not closing `BluetoothGatt`, which leads to status 133 and stuck connections.
- Scanning without filters or a timeout.
- Asking for location permission on API 31+ when `neverForLocation` is enough, or using a scan
  when CDM would avoid the permission.
- Parsing SFLOAT wrongly (missing sign extension) or ignoring the flag bits.
- Health Connect: missing rationale activity, so the permission dialog never shows.
- Asking for every data type "just in case", which leads to Play rejection.
- Summing step records yourself (double counting) instead of using `aggregate`.
- Uploading health data without separate consent.
- Still using the Google Fit APIs.

---

## Interview questions

1. Explain GATT: services, characteristics, descriptors, notify vs indicate.
2. What permissions does BLE need on Android 12+ vs Android 11?
3. Why do you need a GATT operation queue, and what is status 133?
4. How does Companion Device Manager help?
5. How would you parse a Blood Pressure Measurement packet?
6. What is Health Connect, and how is it different from Google Fit?
7. What does an app need in the manifest and in Play Console to use Health Connect?
8. How do you sync new Health Connect data to a server efficiently and with consent?
9. Why use `aggregate` instead of summing records?

---

## Exercises

1. **Simulated device.** Configure nRF Connect on a second phone as a GATT server with the Blood
   Pressure service. Send indications with sample readings.
2. **BLE client.** Build a CDM-based pairing flow and a connection with a coroutine command queue
   (or Nordic's Kotlin BLE library / Kable). Collect readings as a Flow.
3. **Parser tests.** Unit-test `parseBloodPressure` with at least 6 byte arrays: mmHg/kPa, with
   and without timestamp and pulse, negative exponent, and an invalid value.
4. **Health Connect read.** Add "Import my home blood pressure" to MedicaLab: availability check,
   permissions with a rationale screen, last 30 days of readings, and the data origin shown.
5. **Share with doctor.** Add an explicit "share with my doctor" consent. Sync new readings with
   the changes API in a daily WorkManager job. Revoke and check that sync stops.
6. **Write back.** When a patient types a reading manually, write it to Health Connect with
   manual-entry metadata and a `clientRecordId`.

---

## Resources (with what you'll learn there)

### Official documentation
- **Bluetooth Low Energy overview**: https://developer.android.com/develop/connectivity/bluetooth/ble/ble-overview
  - GATT concepts, roles, and the Android BLE API.
- **Bluetooth permissions**: https://developer.android.com/develop/connectivity/bluetooth/bt-permissions
  - The API 31+ permissions, `neverForLocation`, and legacy permissions.
- **Find BLE devices / Connect to a GATT server / Transfer BLE data**: https://developer.android.com/develop/connectivity/bluetooth/ble/find-ble-devices and https://developer.android.com/develop/connectivity/bluetooth/ble/connect-gatt-server
  - Scanning with filters, connecting, discovering services, and notifications.
- **Companion device pairing**: https://developer.android.com/develop/connectivity/bluetooth/companion-device-pairing
  - The system device picker, associations, and presence observing.
- **Bluetooth SIG: Assigned Numbers and GATT specifications**: https://www.bluetooth.com/specifications/assigned-numbers/ and https://www.bluetooth.com/specifications/specs/
  - Official UUIDs and the exact byte formats of the Blood Pressure, Glucose and Heart Rate profiles.
- **Health Connect overview / Get started**: https://developer.android.com/health-and-fitness/guides/health-connect and https://developer.android.com/health-and-fitness/guides/health-connect/develop/get-started
  - Availability, permissions, the rationale activity, and the client setup.
- **Health Connect: Read data / Aggregate data / Write data / Sync data**: https://developer.android.com/health-and-fitness/guides/health-connect/develop/read-data
  - Reading with time filters and paging, aggregates, metadata, and the changes API.
- **Health Connect data types**: https://developer.android.com/health-and-fitness/guides/health-connect/plan/data-types
  - Every record type and its fields (blood pressure, glucose, heart rate, …).
- **Health Connect: Migrate from Google Fit**: https://developer.android.com/health-and-fitness/guides/health-connect/migrate/migration-guide
  - The Fit deprecation and the mapping from Fit APIs to Health Connect.
- **Play Console: Health apps declaration / Health Connect permissions policy**: https://support.google.com/googleplay/android-developer/answer/14738291
  - What Play reviewers check, and the allowed uses of health data.

### Libraries, articles and tools (search by exact title)
- **Nordic "Kotlin BLE Library for Android"**: https://github.com/NordicSemiconductor/Kotlin-BLE-Library
  - Coroutine-based scanning, connections and queued GATT operations.
- **Kable**: https://github.com/JuulLabs/kable
  - Kotlin Multiplatform BLE with coroutines (Android, iOS, JavaScript).
- **nRF Connect for Mobile** (Nordic, Play Store)
  - Scanning, debugging, and simulating GATT servers.
- **"Making Android BLE work"** (Martijn van Welie, Medium, 4-part series)
  - The best practical guide to Android BLE problems: queues, status 133, bonding and threading.
- **"Android BLE: the ultimate guide"** (Punch Through blog)
  - A deep reference on scanning, connections, MTU, bonding and device quirks.
- **"Health Connect samples"** (github.com/android/health-samples)
  - Official samples for reading, writing and permissions.

---

## Checklist

- [ ] I can explain GATT and the standard health profiles
- [ ] My BLE code uses CDM or correct permissions, a command queue, timeouts and `close()`
- [ ] I can parse SFLOAT-based measurements with tests
- [ ] I can read, aggregate, write and sync Health Connect data with the right permissions
- [ ] Health data leaves the device only with explicit, revocable consent

## My notes

_Write your 5-line summary here after finishing the file._
