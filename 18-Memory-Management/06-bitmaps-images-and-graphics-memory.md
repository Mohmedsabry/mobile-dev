# Bitmaps, Images and Graphics Memory

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** Phase 7 file 02 section 5, files 01, 03 and 04, Phase 17 file 08 (camera and media)

## Why it matters

Images are usually the **biggest memory consumer** in an app. One 12 MP photo decoded at full size
is about **48 MB**. A list of doctor avatars decoded at the wrong size can use hundreds of MB.
Graphics buffers (the screen, layers, textures) add more memory that the Java heap never shows.

In MedicaLab, patients upload photos of prescriptions and lab results, and doctors zoom into X-ray
photos. Seniors know how to calculate bitmap memory, where pixels live on each Android version,
how image loaders and caches work, how to show huge images with **tiling**, and what "Graphics"
memory in `dumpsys meminfo` is.

---

## 1. Bitmap memory math

**Memory = width × height × bytes per pixel.** The file size (JPEG, PNG, WebP) doesn't matter:
compression is undone when decoding.

| `Bitmap.Config` | Bytes/pixel | Notes |
|---|---|---|
| `ARGB_8888` | 4 | default, full quality |
| `RGB_565` | 2 | no alpha, some banding. Fine for photos in lists on low-RAM devices |
| `ALPHA_8` | 1 | masks |
| `RGBA_F16` | 8 | wide color / HDR |
| `HARDWARE` | (GPU memory only) | immutable, pixels live only in graphics memory |
| `RGBA_1010102` | 4 | 10-bit color (newer API levels) |

**Examples:**
- 4000 × 3000 photo, `ARGB_8888` → 4000 × 3000 × 4 = **48 MB**.
- The same photo shown in a 360 × 270 dp thumbnail at density 3 → 1080 × 810 × 4 ≈ **3.5 MB**.
- A 48 × 48 dp avatar at density 3 → 144 × 144 × 4 ≈ **81 KB**.

**Rule:** decode at the size you **display**, never at the source size.

**Drawable density scaling:** an image in `drawable/` (mdpi) shown on an xxxhdpi device is scaled
**4×** in each dimension at decode time, which is 16× the memory. Put large images in the right
density folders, or in `drawable-nodpi` and size them yourself. Better: use vectors for icons, and
load photos with an image loader.

---

## 2. Where pixels live

| Android version | Pixel storage |
|---|---|
| 2.3 and earlier | native heap (needed manual `recycle()`) |
| 3.0 – 7.1 | **Java heap** (`byte[]` inside the Bitmap), counted against `memoryClass`. This is the source of most classic OOMs |
| **8.0+** | **native heap**, tied to the Java `Bitmap` object through `NativeAllocationRegistry`; freed when the `Bitmap` is collected. Native allocations also trigger GCs (file 03) |
| 8.0+ `HARDWARE` config | **GPU memory only**: no copy in the native or Java heap |

**Consequences today:**
- The Java heap can look small while **Native Heap** (or **Graphics**) is huge. Always look at all
  rows of `dumpsys meminfo` (file 09).
- **`recycle()`** is rarely needed since Android 8. Dropping references is enough. Image loaders
  handle it for you.
- **Hardware bitmaps** save memory and make drawing faster (no texture upload per frame). Coil uses
  them by default when it can. You **can't** read their pixels, draw them in a software `Canvas`,
  or use them for some transformations. Then request a software config for that image.

---

## 3. Decoding efficiently

### With an image loader (normal case): Coil in Compose

```kotlin
AsyncImage(
    model = ImageRequest.Builder(LocalContext.current)
        .data(doctor.avatarUrl)
        .size(Size(144, 144))          // or let Coil resolve the size from the layout (default)
        .crossfade(true)
        .memoryCacheKey("avatar:${doctor.id}")
        .build(),
    contentDescription = null,
    contentScale = ContentScale.Crop,
    modifier = Modifier.size(48.dp).clip(CircleShape),
)
```

- **Coil resolves the target size from the composable's constraints** and decodes with
  downsampling. Avoid `Size.ORIGINAL` unless you really need the original pixels.
- Give the image a **bounded size** (`Modifier.size`, `aspectRatio`). An image with unbounded
  constraints (for example in a `LazyRow` without a fixed width) may decode at full size.
- **`painterResource()` for large PNG/JPG resources** decodes the **full** image on the main thread.
  Use it for small images and vectors. For big photos, use Coil with a resource id.

### Without a loader: decode with a target size

```kotlin
// API 28+: ImageDecoder handles downsampling, rotation and HEIF/AVIF
fun decodeForDisplay(context: Context, uri: Uri, maxPx: Int): Bitmap =
    ImageDecoder.decodeBitmap(ImageDecoder.createSource(context.contentResolver, uri)) { decoder, info, _ ->
        val (w, h) = info.size.width to info.size.height
        val scale = maxOf(1, maxOf(w, h) / maxPx)
        decoder.setTargetSize(w / scale, h / scale)
        decoder.allocator = ImageDecoder.ALLOCATOR_DEFAULT   // HARDWARE where possible
    }

// Older API: BitmapFactory with inJustDecodeBounds + inSampleSize (a power of 2)
fun decodeSampled(path: String, reqW: Int, reqH: Int): Bitmap? {
    val bounds = BitmapFactory.Options().apply { inJustDecodeBounds = true }
    BitmapFactory.decodeFile(path, bounds)                      // reads only the header
    var sample = 1
    while (bounds.outWidth / (sample * 2) >= reqW && bounds.outHeight / (sample * 2) >= reqH) sample *= 2
    return BitmapFactory.decodeFile(path, BitmapFactory.Options().apply {
        inSampleSize = sample
        inPreferredConfig = Bitmap.Config.ARGB_8888
    })
}
```

- Decode **off the main thread** (`Dispatchers.IO` / `Default`).
- **Server-side resizing** is even better: ask the image CDN (or Firebase Storage resize extension,
  Cloudinary, imgix) for a 144 px avatar, instead of downloading a 4000 px photo to show it at
  144 px. It saves network data **and** decode time.
- Before Android 8, Glide's **bitmap pool** (`inBitmap`) reused bitmap memory to reduce GC.
  It's less important now, but Glide still does it.

---

## 4. Caches

**Two layers:**
- **Memory cache** (decoded bitmaps): fast, but expensive.
  - Coil's default size is a percentage of available memory: roughly **15–25% of the memory
    class**, less on low-RAM devices.
  - It's an `LruCache` by **bytes**, not by item count.
- **Disk cache** (encoded files): cheap. Coil/OkHttp keep about 2% of free disk space, with a
  maximum.

**Sizing rules:**
- Never write your own `HashMap<String, Bitmap>`. Use the loader's cache, or `LruCache` with
  `sizeOf = bitmap.allocationByteCount`.
- **One** image loader instance per app (Coil `SingletonImageLoader.Factory` / Hilt singleton).
  Several loaders mean several memory caches.
- Clear or trim the memory cache in `onTrimMemory` (file 04). Coil does this automatically.
- **Sensitive images** (lab results, IDs): disable the disk cache for them
  (`diskCachePolicy(CachePolicy.DISABLED)`), or use a separate cache directory that you delete on
  logout (Phase 17 file 08).

---

## 5. Huge images: tiling and region decoding

An X-ray photo or a scanned multi-page report can be 8000 × 6000 px (192 MB at full size). You
can't decode it in one piece, but doctors need to zoom in.

- **`BitmapRegionDecoder`** decodes only a **rectangle** of the image at a given sample size.
- **Tiling viewers** decode a low-resolution version for the whole view, then decode **tiles** at
  higher resolution only for the zoomed-in visible area.
  - Libraries: **Telephoto** (Compose, `ZoomableAsyncImage` with sub-sampling) and
    **SubsamplingScaleImageView** (Views).
- Medical imaging formats (DICOM) are usually converted to web-friendly tiles or images on the
  server. Real diagnostic viewers are specialized and often regulated.

---

## 6. Graphics memory: beyond bitmaps

`dumpsys meminfo` shows **Graphics** (and `EGL mtrack` / `GL mtrack`) rows. This memory is used by:
- **Window surfaces / buffers:** each window has 2–3 buffers (double/triple buffering) of screen
  size. A 1440 × 3120 screen at 4 B/px ≈ **18 MB per buffer**. Large screens, foldables and
  external displays cost more.
- **Textures:** uploaded bitmaps (non-hardware bitmaps are uploaded to the GPU when drawn, and the
  texture cache keeps them), glyph caches for text.
- **Offscreen layers:**
  - `Modifier.graphicsLayer { alpha = 0.5f }` with `CompositingStrategy.Offscreen`,
  - `View.setLayerType(LAYER_TYPE_HARDWARE)`,
  - blur effects, shadows on large areas.
  Each allocates a buffer the size of the layer.
- **SurfaceView / TextureView** (video, camera preview, maps): their own buffers.
- **WebView** and maps: large GPU memory plus their own processes or threads.

**Practical rules:**
- Don't put whole screens into offscreen layers permanently (animations only).
- Avoid many simultaneous video or map surfaces (a list with an autoplaying video per row).
- Animated images (GIF, animated WebP) keep several frames decoded. Limit their size and count.
- `RenderEffect` blur on large areas is GPU-heavy. Test on low-end devices.

---

## 7. Lists of images (avatars, thumbnails)

- Fixed-size items with the image size known **before** loading, so the loader decodes at the
  right size and there's no layout shift.
- Placeholders that don't allocate big bitmaps (a color or a small vector).
- **Prefetching** a few items ahead is fine. Prefetching hundreds wastes memory.
- Use `key` in `LazyColumn` items so images aren't reloaded when the list changes (Phase 3).
- Measure with **"Debug GPU overdraw"** and the profiler's memory timeline during fast scrolls.

---

## Pitfalls

- Decoding at source size (a 48 MB bitmap for a 48 dp avatar).
- Assuming the Java heap tells the whole story (pixels are native or GPU since Android 8).
- Large images in the wrong drawable density folder (16× memory).
- `painterResource` for big photos.
- Unbounded image size constraints in lazy layouts.
- Several image loader instances (several memory caches).
- Your own unbounded bitmap `HashMap`.
- Disk-caching sensitive medical images without clearing them on logout.
- Permanent offscreen layers and many simultaneous surfaces.
- Decoding huge medical images in one piece instead of tiling.

---

## Interview questions

1. How much memory does a 4000 × 3000 `ARGB_8888` bitmap use?
2. Where are bitmap pixels stored on Android 7 vs Android 8+?
3. What are hardware bitmaps? What are their limitations?
4. How does an image loader decide the decode size?
5. How do you size a bitmap memory cache?
6. How would you show an 8000 × 6000 X-ray photo with zoom on a phone?
7. What's included in the "Graphics" row of `dumpsys meminfo`?
8. Why can a `graphicsLayer` increase memory use?

---

## Exercises

1. **Image audit.** In Pro, list every image type (avatars, clinic photos, uploaded documents).
   For each one, compare the source size, the decoded size, and the displayed size. Fix the 3
   worst cases.
2. **Math check.** Load a 12 MP photo with `Size.ORIGINAL` and then with the display size. Compare
   the Native Heap and Graphics rows in `dumpsys meminfo`.
3. **Server resize.** Add width parameters to avatar URLs (CDN or a resize function), and measure
   the bytes downloaded and the decode time before and after.
4. **Tiled viewer.** Show a large X-ray sample image with Telephoto's sub-sampling viewer. Check
   that the memory stays low while zooming.
5. **Sensitive cache.** Make a separate Coil configuration for lab images with no disk cache, and
   clear its memory cache on logout. Verify with the device file explorer.

---

## Resources (with what you'll learn there)

### Official documentation
- **Handling bitmaps / Loading large bitmaps efficiently**: https://developer.android.com/topic/performance/graphics/load-bitmap
  - `inJustDecodeBounds`, `inSampleSize`, and decoding at the right size.
- **Managing bitmap memory**: https://developer.android.com/topic/performance/graphics/manage-memory
  - Where pixels live on each Android version, `inBitmap`, and recycling history.
- **ImageDecoder (API reference)**: https://developer.android.com/reference/android/graphics/ImageDecoder
  - Target sizes, allocators (hardware/software), and post-processing.
- **Hardware bitmaps (Bitmap.Config.HARDWARE)**: https://developer.android.com/reference/android/graphics/Bitmap.Config#HARDWARE
  - What they are and their restrictions.
- **BitmapRegionDecoder (API reference)**: https://developer.android.com/reference/android/graphics/BitmapRegionDecoder
  - Decoding parts of large images.
- **Coil documentation**: https://coil-kt.github.io/coil/
  - Size resolution, memory and disk caches, hardware bitmaps, and the image pipeline.
- **Glide: Caching / Resource reuse**: https://bumptech.github.io/glide/doc/caching.html
  - Memory, disk and bitmap pool caching, and how reuse works.
- **Compose: Loading images / Custom painters**: https://developer.android.com/develop/ui/compose/graphics/images/loading
  - `painterResource` vs async loading, and image best practices.
- **Graphics layer and compositing strategy (Compose)**: https://developer.android.com/develop/ui/compose/graphics/draw/modifiers#compositing-strategy
  - When layers allocate offscreen buffers.

### Articles and libraries (search by exact title)
- **Telephoto** (Saket Narayan): https://github.com/saket/telephoto
  - Zoomable images in Compose with sub-sampling for very large images.
- **"Bitmap memory management on Android 8.0"** / **"Hardware bitmaps"** (Romain Guy and Chet Haase talks, e.g. "Android Graphics" sessions at I/O, and Romain Guy's blog)
  - Why pixels moved to native memory, and the trade-offs of hardware bitmaps.
- **"Android performance patterns: Smaller pixel formats" and "Pre-scaling bitmaps"** (Android Developers YouTube)
  - Short videos on bitmap configs and scaling costs.
- **"How Coil works"** / **"Coil 3 internals"** (Colin White's posts and talks)
  - The image pipeline, size resolution and cache design from Coil's author.
- **"Drawn out: How Android renders"** (Chet Haase and Romain Guy, Google I/O 2018)
  - RenderThread, display lists, texture uploads, and where graphics memory goes.

---

## Checklist

- [ ] I can calculate bitmap memory and know where pixels live per Android version
- [ ] My images are decoded at display size, ideally resized on the server
- [ ] I use one image loader with bounded caches, trimmed in the background
- [ ] I can display huge images with tiling
- [ ] I understand graphics memory: buffers, textures, layers, surfaces

## My notes

_Write your 5-line summary here after finishing the file._
