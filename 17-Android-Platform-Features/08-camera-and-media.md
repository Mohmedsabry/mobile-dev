# Camera and Media: CameraX, Photo Picker and Media3

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 2 file 04 (permissions, intents), Phase 3 file 02 (side effects), Phase 5 file 04 (files and storage)

## Why it matters

Medical apps work with a lot of images and media:
- photos of prescriptions, skin conditions, X-ray films,
- profile photos and scanned IDs,
- voice notes in chat,
- health education videos,
- video consultations.

Camera and media code has many traps: device differences, rotation, memory, permissions that
Play now restricts, and **privacy** (a photo's metadata includes GPS location). Seniors pick the
lightest tool that works (photo picker → camera intent → CameraX), manage resources with the
lifecycle, and protect medical images.

---

## 1. Pick the lightest option

| Need | Use | Permission |
|---|---|---|
| Choose an existing photo or video | **Photo picker** (`PickVisualMedia`) | **none** |
| Choose any document (PDF lab report) | `OpenDocument` (Storage Access Framework) | none |
| Scan a document | ML Kit document scanner (file 07) | none |
| Scan a barcode or QR code | Google code scanner (file 07) | none |
| Take one photo with the system camera app | `TakePicture` contract + `FileProvider` | none (only if you don't declare CAMERA, see below) |
| Custom camera UI (overlay, live analysis, guided capture) | **CameraX** | `CAMERA` |
| Play video or audio | **Media3 ExoPlayer** | none |
| Record a voice note | `MediaRecorder` | `RECORD_AUDIO` |

**Rule:** if a no-permission option works, use it. Each permission prompt loses users, and
**Play restricts broad photo/video access** (`READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO`) to apps
whose core purpose needs it. A medical app that only attaches photos must use the photo picker.

---

## 2. Photo picker and documents

```kotlin
@Composable
fun AttachPhotoButton(onPicked: (List<Uri>) -> Unit) {
    val picker = rememberLauncherForActivityResult(
        ActivityResultContracts.PickMultipleVisualMedia(maxItems = 5),
    ) { uris -> if (uris.isNotEmpty()) onPicked(uris) }

    Button(onClick = {
        picker.launch(PickVisualMediaRequest(ActivityResultContracts.PickVisualMedia.ImageOnly))
    }) { Text(stringResource(R.string.attach_photo)) }
}
```

- It works on old Android versions too (backported through Google Play services).
- The URIs are **temporary**. Read or copy the file right away, or call
  `takePersistableUriPermission` if you need access later.
- For PDFs: `ActivityResultContracts.OpenDocument()` with `arrayOf("application/pdf", "image/*")`.
- **Android 14 partial access:** if you really need broad media access, users can grant only
  "selected photos" (`READ_MEDIA_VISUAL_USER_SELECTED`). Your app must handle it.

### Taking a photo with the system camera

```kotlin
val photoUri = remember {
    FileProvider.getUriForFile(context, "${context.packageName}.fileprovider",
        File(context.cacheDir, "captures/${UUID.randomUUID()}.jpg").apply { parentFile?.mkdirs() })
}
val takePicture = rememberLauncherForActivityResult(ActivityResultContracts.TakePicture()) { saved ->
    if (saved) onPhoto(photoUri)
}
```

- Store captures in app-private storage (`cacheDir` / `filesDir`), **not** in the public gallery.
  A photo of a skin condition shouldn't appear in Google Photos backups.
- Remember the URI across process death (`rememberSaveable` or `SavedStateHandle`). The camera
  app can cause your process to be killed.
- **Gotcha:** if your manifest declares `CAMERA`, then `ACTION_IMAGE_CAPTURE` requires the CAMERA
  permission to be granted too.

---

## 3. CameraX

CameraX is a Jetpack library on top of Camera2. It handles device quirks, rotation and lifecycle.

### Use cases
- **Preview:** the live viewfinder.
- **ImageCapture:** take photos (quality vs latency modes, flash, JPEG or in-memory).
- **ImageAnalysis:** a frame stream for ML (barcode, document edge, "is the photo blurry?").
- **VideoCapture:** record video with the `Recorder` API.

### Compose viewfinder

```kotlin
@Composable
fun CameraScreen(onCaptured: (Uri) -> Unit) {
    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current
    var surfaceRequest by remember { mutableStateOf<SurfaceRequest?>(null) }
    val imageCapture = remember {
        ImageCapture.Builder().setCaptureMode(ImageCapture.CAPTURE_MODE_MINIMIZE_LATENCY).build()
    }

    LaunchedEffect(lifecycleOwner) {
        val provider = ProcessCameraProvider.awaitInstance(context)
        val preview = Preview.Builder().build().apply {
            setSurfaceProvider { request -> surfaceRequest = request }
        }
        provider.unbindAll()
        provider.bindToLifecycle(lifecycleOwner, CameraSelector.DEFAULT_BACK_CAMERA, preview, imageCapture)
        // camera closes automatically when the lifecycle stops
    }

    Box(Modifier.fillMaxSize()) {
        surfaceRequest?.let { CameraXViewfinder(surfaceRequest = it, modifier = Modifier.fillMaxSize()) } // camera-compose
        DocumentFrameOverlay()   // guide the user: "fit the prescription inside the frame"
        CaptureButton(Modifier.align(Alignment.BottomCenter)) {
            val file = File(context.cacheDir, "rx_${System.currentTimeMillis()}.jpg")
            imageCapture.takePicture(
                ImageCapture.OutputFileOptions.Builder(file).build(),
                ContextCompat.getMainExecutor(context),
                object : ImageCapture.OnImageSavedCallback {
                    override fun onImageSaved(output: ImageCapture.OutputFileResults) = onCaptured(Uri.fromFile(file))
                    override fun onError(e: ImageCaptureException) { /* show error */ }
                },
            )
        }
    }
}
```

- `camera-compose` (`CameraXViewfinder`) is the Compose-native viewfinder. Before it existed,
  people wrapped `PreviewView` in `AndroidView`.
- `LifecycleCameraController` is a simpler high-level API (tap to focus, pinch to zoom, use-case
  switching) if you don't need full control.

### ImageAnalysis for live ML

```kotlin
val analysis = ImageAnalysis.Builder()
    .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST) // drop frames if analysis is slow
    .setOutputImageFormat(ImageAnalysis.OUTPUT_IMAGE_FORMAT_YUV_420_888)
    .build()
analysis.setAnalyzer(analysisExecutor) { image: ImageProxy ->
    try { analyzeBlur(image) } finally { image.close() }   // ALWAYS close, or the stream stops
}
```

- **Always `close()` the `ImageProxy`**, or no more frames arrive.
- Use `MlKitAnalyzer` to connect ML Kit scanners directly. It handles coordinate transforms.
- **Rotation:** use `image.imageInfo.rotationDegrees`. With Android 16's large-screen changes
  (file 01), never assume portrait.

### Extensions and quality
- **CameraX Extensions:** night mode, HDR, bokeh, when the device supports them
  (`ExtensionsManager`).
- **Resolution:** use `ResolutionSelector`. Don't capture 50 MP photos to upload a prescription.
  Aim for about 2–4 MP, and compress.

---

## 4. Processing images before upload

- **Downscale and compress:** decode with sampling (`ImageDecoder` with `setTargetSize`, or
  Coil), and compress to JPEG/WebP at about 80% quality. A 12 MB photo → about 500 KB.
- **Fix the orientation** from EXIF, then **remove metadata**. EXIF can contain **GPS location**,
  device info and timestamps. Strip it before upload, except the fields you need.
- Do the work off the main thread (`Dispatchers.Default`). For big uploads, use **WorkManager**
  with an expedited or long-running job and progress notifications (Phase 2 file 03), with
  resumable uploads (Phase 16 file 06 for Firebase Storage).
- **Large images in the UI:** load with Coil at display size, never decode full-resolution
  bitmaps into memory (Phase 7 file 02, OOM).
- **Zoom for medical images:** use a zoomable image composable (pinch, double tap). Doctors need
  to zoom into X-ray photos.

---

## 5. Protecting medical images

- **Private storage only.** Delete temporary captures after upload.
- **`FLAG_SECURE`** on screens that show medical images or results. It blocks screenshots and
  hides the content in the recent-apps screen:
  `window.setFlags(WindowManager.LayoutParams.FLAG_SECURE, WindowManager.LayoutParams.FLAG_SECURE)`.
  Make it a product decision, because some users want screenshots of their own results.
- Android 14+ can tell you when a screenshot is taken (`registerScreenCaptureCallback`), for
  example to log it in an audit trail.
- **Cache:** image caches (Coil disk cache) can keep medical images on disk. Use a separate
  cache for sensitive images, or disable the disk cache for them, and clear it on logout.
- Authenticated, short-lived download URLs (signed URLs, Phase 8 file 05).

---

## 6. Media3: playing video and audio

**Media3** replaces ExoPlayer v2 and the old media APIs. It has one `Player` interface,
`ExoPlayer`, `MediaSession`, UI and `Transformer` (editing).

```kotlin
@Composable
fun EducationVideo(url: String) {
    val context = LocalContext.current
    val player = remember {
        ExoPlayer.Builder(context).build().apply {
            setMediaItem(MediaItem.fromUri(url))   // HLS/DASH supported with media3-exoplayer-hls / -dash
            prepare()
        }
    }
    DisposableEffect(Unit) { onDispose { player.release() } }  // ALWAYS release

    // Pause when the app goes to the background
    LifecycleEventEffect(Lifecycle.Event.ON_STOP) { player.pause() }

    PlayerSurface(player = player, modifier = Modifier.fillMaxWidth().aspectRatio(16f / 9f)) // media3-ui-compose
    // plus your own controls (play/pause, seek) built on the Player state; or PlayerView via AndroidView
}
```

**Senior topics:**
- **Lifecycle:** release on dispose. Keep the player in a ViewModel or service if playback should
  survive configuration changes. Save and restore the position.
- **Background audio** (for example a guided breathing session): use a `MediaSessionService` with
  `foregroundServiceType="mediaPlayback"`. The media notification and lock-screen controls come
  from `MediaSession` automatically.
- **Streaming:** use HLS/DASH with adaptive bitrate for long videos, not one big MP4.
- **Caching:** `SimpleCache` + `CacheDataSource` for offline or repeat playback. Limit the size,
  and clear it on logout if the content is private.
- **DRM** (Widevine) for protected content, if you sell video courses for doctors.
- **Accessibility:** subtitles / captions (`MediaItem.SubtitleConfiguration`) in EN/AR/FR.
- **Transformer:** compress or trim videos on the device before upload (for example, a patient
  records a 30-second video of a tremor).

### Voice notes
- `MediaRecorder` (AAC in an MP4/M4A container) with `RECORD_AUDIO`. Ask for the permission at
  the moment of use.
- Show recording time, stop on interruptions (phone calls: audio focus), and limit the length.
- Play voice notes with ExoPlayer.

### Video consultations
- Live video calls use **WebRTC**, not Media3. Teams usually use a provider SDK (for example
  LiveKit, Agora, Twilio, Daily) or their own WebRTC stack.
- Plan for: a foreground service of type `camera|microphone` during the call (Android 14+ rules),
  picture-in-picture, Bluetooth headsets, poor networks, and end-to-end encryption options.
- Recording consultations needs explicit consent from both sides and a legal basis.

---

## 7. Testing

- **Photo picker / documents:** in UI tests, replace the launcher with a fake
  (`ActivityResultRegistry` test override) that returns a test URI.
- **CameraX:** use `camera-testing` fakes (`FakeCamera`) for logic, and test real devices for
  quality. The emulator's virtual scene camera is useful for manual testing.
- **Image processing:** unit-test resize, compression and EXIF stripping with sample files
  (Robolectric or instrumented tests).
- **Media3:** `TestExoPlayerBuilder` and `FakeClock` in the `media3-test-utils` artifacts. Test
  lifecycle (rotate while playing, go to the background).

---

## Pitfalls

- Asking for `READ_MEDIA_IMAGES` when the photo picker is enough (Play rejection).
- Not closing `ImageProxy`, so analysis stops after a few frames.
- Saving medical photos to the public gallery.
- Uploading full-size photos with GPS in the EXIF data.
- Losing the capture URI after process death.
- Not releasing ExoPlayer, which leaks codecs and causes "no decoder" errors later.
- Decoding full-resolution bitmaps in the UI (OOM).
- Caching sensitive images on disk without clearing them on logout.
- Assuming portrait orientation in camera code.

---

## Interview questions

1. Photo picker vs `READ_MEDIA_IMAGES`: when is each appropriate, and what does Play require?
2. When would you use the system camera intent vs CameraX?
3. What does `STRATEGY_KEEP_ONLY_LATEST` do, and why must you close `ImageProxy`?
4. How do you prepare a photo for upload (size, orientation, metadata)?
5. How do you protect medical images on the device?
6. How do you manage ExoPlayer in Compose without leaks?
7. How do you keep audio playing in the background correctly?
8. Why is a video consultation different from video playback?

---

## Exercises

1. **Attachments.** Replace any broad media permission in MedicaProf / Pro with the photo picker
   and `OpenDocument` for PDFs. Remove the permission from the manifest.
2. **Guided capture.** Build a CameraX prescription capture screen with `CameraXViewfinder`, a
   frame overlay, and a blur check in `ImageAnalysis` that disables the capture button while the
   image is blurry.
3. **Upload pipeline.** Resize to about 2 MP, fix the orientation, strip EXIF (keep none), and
   upload with WorkManager and a progress notification. Write unit tests for the processing.
4. **Secure viewer.** Build a zoomable image viewer for lab images with `FLAG_SECURE` (behind a
   setting), a private cache cleared on logout, and signed URLs.
5. **Education video.** Play an HLS stream with Media3 in Compose, with captions in EN/AR,
   position saved across rotation, and pause on background.

---

## Resources (with what you'll learn there)

### Official documentation
- **Photo picker**: https://developer.android.com/training/data-storage/shared/photopicker
  - The contracts, the backport, persisted access, and why it needs no permission.
- **Grant partial access to photos and videos (Android 14)**: https://developer.android.com/about/versions/14/changes/partial-photo-video-access
  - How "selected photos" access works and how to handle it.
- **Play Console: Photo and Video Permissions policy**: https://support.google.com/googleplay/android-developer/answer/14115180
  - Which apps may request broad media access, and why others must use the photo picker.
- **CameraX overview**: https://developer.android.com/media/camera/camerax
  - Architecture, use cases, lifecycle binding, and device compatibility.
- **CameraX in Compose (camera-compose)**: https://developer.android.com/media/camera/camerax/compose (and the CameraX release notes)
  - `CameraXViewfinder` and the Compose integration.
- **CameraX image analysis**: https://developer.android.com/media/camera/camerax/analyze
  - Backpressure strategies, output formats, and closing images.
- **ML Kit Analyzer**: https://developer.android.com/media/camera/camerax/mlkitanalyzer
  - Connecting ML Kit to CameraX with correct coordinates.
- **CameraX Extensions**: https://developer.android.com/media/camera/camerax/extensions-api
  - Night, HDR and bokeh on supported devices.
- **Media3 overview / ExoPlayer**: https://developer.android.com/media/media3 and https://developer.android.com/media/media3/exoplayer
  - Players, media items, streaming formats, caching, DRM and the migration from ExoPlayer v2.
- **Media3 UI in Compose**: https://developer.android.com/media/media3/ui/compose
  - `PlayerSurface` and building controls from player state.
- **Background playback with MediaSessionService**: https://developer.android.com/media/media3/session/background-playback
  - Services, notifications, and lock-screen controls.
- **Media3 Transformer**: https://developer.android.com/media/media3/transformer
  - Trimming and compressing video on the device.
- **Secure sensitive activities / FLAG_SECURE and screenshot detection**: https://developer.android.com/security/fraud-prevention/activities and https://developer.android.com/about/versions/14/features/screenshot-detection
  - Preventing screenshots and detecting them on Android 14+.

### Articles, samples and talks (search by exact title)
- **"camera-samples"** (github.com/android/camera-samples)
  - Official CameraX samples: basic capture, video, extensions and ML.
- **"Getting started with CameraX in Jetpack Compose"** (Jolanda Verhoef, Android Developers Medium, multi-part series)
  - Building a viewfinder, tap to focus and zoom with `camera-compose`.
- **"Media3 is ready to play!"** (Android Developers blog)
  - Why Media3 replaced ExoPlayer v2 and the old media libraries.
- **"Strip EXIF metadata before sharing"** / **"The privacy risks of photo metadata"** (security community articles)
  - What EXIF contains (GPS, device, time), and how leaks happened in real apps.
- **"socialite" sample** (github.com/android/socialite)
  - A modern media app sample with CameraX, Media3, Transformer and photo picker in Compose.

---

## Checklist

- [ ] I use the photo picker / documents / scanners before asking for permissions
- [ ] I can build a CameraX screen with preview, capture and analysis, bound to the lifecycle
- [ ] My uploads are resized, oriented and stripped of metadata, and run in WorkManager
- [ ] Medical images stay private on the device
- [ ] I manage Media3 players without leaks, with background playback done properly

## My notes

_Write your 5-line summary here after finishing the file._
