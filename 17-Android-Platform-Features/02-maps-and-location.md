# Maps and Location

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** Phase 2 files 03 (background work) and 04 (permissions), Phase 3 file 02 (side effects)

## Why it matters

"Find a clinic near me", "show the clinic on a map", "directions to the lab", and "the home-visit
doctor is 5 minutes away" are common features in medical apps. Location is also **sensitive
personal data**. Play reviews background location strictly, users deny precise location often,
and battery drain gets apps uninstalled. Seniors know which accuracy they really need, how to
ask for it, and how to keep the map fast with thousands of markers.

---

## 1. Location permissions

| Permission | What it gives |
|---|---|
| `ACCESS_COARSE_LOCATION` | approximate (about 1–3 km at city-block level) |
| `ACCESS_FINE_LOCATION` | precise (GPS) |
| `ACCESS_BACKGROUND_LOCATION` | location while the app is not visible (API 29+) |

**Rules since Android 12:**
- If you ask for FINE, you **must** also ask for COARSE in the same request. The user can choose
  "Approximate" anyway. **Your feature must work with approximate location.**
- Background location must be asked **separately, after** foreground location was granted. On
  Android 11+ the user grants it on the settings page, not in a dialog.
- Play requires a **declaration form and a video** for background location, and it's only allowed
  for core features that the user clearly understands. "Clinics near me" does **not** need
  background location.

```kotlin
@Composable
fun NearbyClinicsEntry(onLocation: (LatLng?) -> Unit) {
    val launcher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions(),
    ) { results ->
        val fine = results[Manifest.permission.ACCESS_FINE_LOCATION] == true
        val coarse = results[Manifest.permission.ACCESS_COARSE_LOCATION] == true
        // fine or coarse → continue; neither → fall back to "choose your city/area"
    }
    Button(onClick = {
        launcher.launch(arrayOf(
            Manifest.permission.ACCESS_FINE_LOCATION,
            Manifest.permission.ACCESS_COARSE_LOCATION,
        ))
    }) { Text(stringResource(R.string.use_my_location)) }
}
```

**UX:** always offer a manual fallback (city/area picker or search). Many users, especially in
low-trust situations, will deny location.

---

## 2. Fused Location Provider

Use `FusedLocationProviderClient` (Google Play services). It combines GPS, Wi-Fi, cell and
sensors, and it saves battery compared with the raw `LocationManager`.

### One-time location (most features need only this)

```kotlin
class LocationRepository(private val client: FusedLocationProviderClient) {

    @RequiresPermission(anyOf = [ACCESS_COARSE_LOCATION, ACCESS_FINE_LOCATION])
    suspend fun current(): Location? {
        val request = CurrentLocationRequest.Builder()
            .setPriority(Priority.PRIORITY_BALANCED_POWER_ACCURACY) // ~100 m, enough for "nearby"
            .setMaxUpdateAgeMillis(2 * 60_000)  // a 2-minute-old cached fix is fine
            .setDurationMillis(10_000)          // give up after 10 s
            .build()
        return client.getCurrentLocation(request, null).await() // kotlinx-coroutines-play-services
    }
}
```

- `lastLocation` can be `null` (new device, location was off) or very old. Don't rely on it
  alone.
- `getCurrentLocation` with a max age returns a cached fix when it's fresh enough. That's fast
  and cheap.

### Continuous updates (tracking a home-visit doctor, for example)

```kotlin
@RequiresPermission(ACCESS_FINE_LOCATION)
fun updates(): Flow<Location> = callbackFlow {
    val request = LocationRequest.Builder(Priority.PRIORITY_HIGH_ACCURACY, 10_000L)
        .setMinUpdateDistanceMeters(20f)
        .setWaitForAccurateLocation(false)
        .build()
    val callback = object : LocationCallback() {
        override fun onLocationResult(result: LocationResult) {
            result.lastLocation?.let { trySend(it) }
        }
    }
    client.requestLocationUpdates(request, callback, Looper.getMainLooper())
    awaitClose { client.removeLocationUpdates(callback) }
}
```

- Collect it with `collectAsStateWithLifecycle()` (or `repeatOnLifecycle`), so updates stop when
  the screen is not visible.
- **Priorities:** `HIGH_ACCURACY` (GPS, high battery use), `BALANCED_POWER_ACCURACY`,
  `LOW_POWER` (city level), `PASSIVE` (only gets locations that other apps requested).
- **Tracking in the background:** use a **foreground service** with type `location` and a
  visible notification ("Sharing your location with the patient"). Android 14+ requires the
  foreground service type in the manifest and the matching permission.
- **Location settings:** check whether location is turned off with `SettingsClient.checkLocationSettings`,
  and show the system dialog (`ResolvableApiException`) instead of failing silently.

### Geofencing
- `GeofencingClient` notifies you when the device enters or leaves a circle.
- There are limits: **100 geofences per app per device user**. A radius of at least 100–150 m
  works best. Events can be delayed by minutes.
- Geofencing needs background location to work when the app is closed, so think twice. Example
  use: "You arrived at the clinic, check in now?". A QR code at reception often does the job
  better, without the location permission.

### Geocoding
- `Geocoder` (address ↔ coordinates) runs on the device with Play services. On API 33+ use the
  asynchronous `getFromLocation(lat, lng, max, listener)`. The old synchronous method blocks.
- Results can be poor in some regions. For addresses, Places Autocomplete is usually more reliable.

---

## 3. Google Maps in Compose

Use the **Maps Compose** library (`com.google.maps.android:maps-compose`).

```kotlin
@Composable
fun ClinicsMap(clinics: List<ClinicUi>, myLocation: LatLng?, onClinicClick: (String) -> Unit) {
    val cameraPositionState = rememberCameraPositionState {
        position = CameraPosition.fromLatLngZoom(myLocation ?: CAIRO, 12f)
    }

    GoogleMap(
        modifier = Modifier.fillMaxSize(),
        cameraPositionState = cameraPositionState,
        properties = MapProperties(isMyLocationEnabled = myLocation != null), // needs the permission
        uiSettings = MapUiSettings(zoomControlsEnabled = false, mapToolbarEnabled = false),
        contentPadding = WindowInsets.safeDrawing.asPaddingValues(), // keep the logo and controls visible
    ) {
        clinics.forEach { clinic ->
            Marker(
                state = rememberUpdatedMarkerState(position = clinic.latLng),
                title = clinic.name,
                snippet = clinic.address,
                onClick = { onClinicClick(clinic.id); false },
            )
        }
    }
}
```

**Performance:**
- **Clustering** (`maps-compose-utils`) is a must with many markers:
  `Clustering(items = clinics, onClusterItemClick = { … })`. Hundreds of individual `Marker`
  composables are slow.
- Load markers for the **visible region** only: watch `cameraPositionState.isMoving` and, when
  the camera stops, query the server with `projection.visibleRegion.latLngBounds` (debounced).
- Custom marker icons: create `BitmapDescriptor` objects once and cache them. Don't create them
  in every recomposition. `MarkerComposable` (Compose content as a marker) is convenient but
  costly. Use it for a few markers only.
- **Lite mode** (`GoogleMapOptions().liteMode(true)`) or a **Static Maps image** for a small,
  non-interactive map in a list row or on the clinic details card. A full map in every list item
  is very slow.
- The map itself is heavy (memory and startup). Don't put it on the first screen unless it is the
  main feature.

**Map ID and cloud styling:** style the map (for example, a dark style matching the dark theme)
from the Cloud Console with a Map ID, instead of large JSON styles in the app.

### Opening navigation in Google Maps
Don't build turn-by-turn navigation. Hand off to the Maps app:

```kotlin
val uri = Uri.parse("google.navigation:q=${lat},${lng}&mode=d")
val intent = Intent(Intent.ACTION_VIEW, uri).setPackage("com.google.android.apps.maps")
if (intent.resolveActivity(packageManager) != null) startActivity(intent)
else startActivity(Intent(Intent.ACTION_VIEW, Uri.parse("https://www.google.com/maps/dir/?api=1&destination=$lat,$lng")))
```

(Declare `<queries>` in the manifest for package visibility on Android 11+.)

---

## 4. Places, routes and API keys

- **Places SDK (New):** autocomplete for addresses and place details. Use **session tokens**:
  autocomplete requests + one details request = one billed session. Without tokens, every
  keystroke is billed separately.
- **Routes API** (distance, ETA, "doctor arrives in 7 minutes"): call it **from your server**,
  not from the app, so you can cache results and keep the key private.
- **API keys:**
  - The Maps SDK key is in the APK, and anyone can extract it. **Restrict it** in the Cloud
    Console to Android apps (package name + SHA-1 of your **signing** key, including the Play
    App Signing key) and to the APIs you use.
  - Server-side keys (Routes, Geocoding web service) stay on the server, restricted by IP.
  - Keep keys out of git: use the Secrets Gradle Plugin with `local.properties` / CI secrets
    (Phase 9).
- **Billing:** Maps Platform charges per map load / request beyond the free usage. Set **quotas
  and budget alerts**. A bug that calls Places on every recomposition can cost real money.

---

## 5. Alternatives to Google Maps

| Option | When |
|---|---|
| **MapLibre Native** (open source, vector tiles) | no Google Play services (Huawei, de-Googled devices), custom styling, cost control |
| **OpenStreetMap + osmdroid** | simple raster maps, offline tiles |
| **Mapbox** | advanced styling, navigation SDK (commercial) |
| **HMS Map Kit** | Huawei devices without GMS |

**Check for Play services** with `GoogleApiAvailability.isGooglePlayServicesAvailable()`, and
hide map features (or fall back) when they are missing.

---

## 6. Privacy and medical context

- Location history combined with clinic visits reveals **health information** (for example,
  visits to an oncology or psychiatric clinic). Treat it as sensitive:
  - Don't send precise location to analytics.
  - Round coordinates before storing them for search (about 3 decimals ≈ 100 m).
  - Don't log coordinates in Crashlytics.
- **Data safety form:** declare location collection, the purpose, and whether it's shared.
- **Doctor tracking:** only during an active home visit, with clear consent, a visible
  notification, and auto-stop when the visit ends.

---

## 7. Testing

- **Emulator:** Extended controls → Location: set points, load GPX/KML routes.
- **Abstract** location behind a `LocationRepository` interface, and use a fake in ViewModel
  tests (Phase 6). Never call the fused client in unit tests.
- **Mock locations on a device:** developer options → "Select mock location app", or
  `FusedLocationProviderClient.setMockMode(true)` in instrumented tests.
- Test "permission denied", "approximate only", "location turned off", and "no Play services".
- Maps Compose UI: test your state and camera logic. Don't write UI tests that click on map
  markers (the map renders in a separate view and is flaky to test).

---

## Pitfalls

- Asking for FINE only (or crashing when the user picks approximate).
- Asking for background location when foreground location is enough. This leads to Play rejection.
- Not removing location updates, which drains the battery.
- Trusting `lastLocation` without a freshness check.
- Hundreds of markers without clustering, or a full `GoogleMap` inside list items.
- An unrestricted Maps key in the APK.
- Places Autocomplete without session tokens, which causes a big bill.
- No fallback when Play services are missing.
- Logging precise coordinates in analytics or crash reports.

---

## Interview questions

1. Coarse vs fine vs background location: what does each allow, and how do you ask for them?
2. Why is the Fused Location Provider better than raw GPS?
3. How do you get a single location quickly and cheaply?
4. How do you stream location updates as a Flow and stop them correctly?
5. How would you show 5,000 clinics on a map smoothly?
6. How do you protect a Maps API key that is inside the APK?
7. When do you need a foreground service for location?
8. Why is location data sensitive in a medical app?
9. How do you test location features?

---

## Exercises

1. **Nearby clinics.** Build a "clinics near me" screen: permission flow (fine + coarse), manual
   area fallback, `getCurrentLocation` with balanced accuracy, and a list sorted by distance
   (`Location.distanceBetween`).
2. **Map with clustering.** Show 2,000 generated clinics with `Clustering`. Load only the
   visible region after the camera stops (debounce 300 ms). Measure jank with the Profiler
   (Phase 7).
3. **Directions hand-off.** Add a "Directions" button on the clinic details screen with the
   Google Maps intent and a web fallback.
4. **Address autocomplete.** Add Places Autocomplete (New) with session tokens to the "Add
   Clinic" flow in Pro. Restrict the key and set a budget alert.
5. **Tracking (optional).** Build a home-visit tracking demo: a foreground service of type
   `location`, a notification, a Flow of updates sent to a fake server, and auto-stop.

---

## Resources (with what you'll learn there)

### Official documentation
- **Request location permissions**: https://developer.android.com/develop/sensors-and-location/location/permissions
  - Coarse vs fine, approximate location on Android 12+, and the separate background request.
- **Get the last known location / current location**: https://developer.android.com/develop/sensors-and-location/location/retrieve-current
  - `lastLocation` caveats and `getCurrentLocation` with `CurrentLocationRequest`.
- **Request location updates**: https://developer.android.com/develop/sensors-and-location/location/request-updates
  - `LocationRequest.Builder`, priorities, intervals and removing updates.
- **Change location settings**: https://developer.android.com/develop/sensors-and-location/location/change-location-settings
  - `SettingsClient` and showing the system dialog to turn on location.
- **Create and monitor geofences**: https://developer.android.com/develop/sensors-and-location/location/geofencing
  - Limits, radius advice, and handling transitions.
- **Optimize location for battery**: https://developer.android.com/develop/sensors-and-location/location/battery
  - How accuracy and interval choices affect battery, with recommended settings per use case.
- **Maps Compose library**: https://developers.google.com/maps/documentation/android-sdk/maps-compose and https://github.com/googlemaps/android-maps-compose
  - `GoogleMap`, `Marker`, camera state, clustering in `maps-compose-utils`, and samples.
- **Maps SDK: API security best practices**: https://developers.google.com/maps/api-security-best-practices
  - Restricting keys by app and API, and keeping server keys on the server.
- **Places SDK for Android (New)**: https://developers.google.com/maps/documentation/places/android-sdk/overview
  - Autocomplete, session tokens and billing.
- **Routes API**: https://developers.google.com/maps/documentation/routes
  - Distance, ETA and route matrices from your server.
- **Play Console: Location permissions policy**: https://support.google.com/googleplay/android-developer/answer/9799150
  - What counts as an acceptable use of background location, and the declaration process.
- **Secrets Gradle Plugin**: https://github.com/google/secrets-gradle-plugin
  - Keeping API keys out of version control.

### Articles and samples (search by exact title)
- **"android-maps-compose" samples** (in the repository above)
  - Ready examples for clustering, custom markers, map styling and camera animation.
- **"Location permission best practices"** / **"Approximate location in Android 12"** (Android Developers blog)
  - How to design for users who choose approximate location.
- **"Background location access in Android 11"** (Android Developers blog)
  - Why background location moved to the settings page, and how to explain it to users.
- **MapLibre Native Android docs**: https://maplibre.org/maplibre-native/android/examples/getting-started/
  - The open-source alternative, for devices without Play services or for cost control.

---

## Checklist

- [ ] My location features work with approximate location and with a manual fallback
- [ ] I use the fused provider with the lowest accuracy that works, and I stop updates
- [ ] My maps use clustering, visible-region loading and lite mode where needed
- [ ] My API keys are restricted, and server-only APIs are called from the server
- [ ] I treat location as sensitive data in analytics and logs
- [ ] I can test location with fakes and emulator routes

## My notes

_Write your 5-line summary here after finishing the file._
