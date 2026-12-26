# DataStore, Files and Caching

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** file 03, Phase 1 Flow

## Why it matters

Not everything belongs in Room:
- settings (your accessibility preferences),
- tokens,
- onboarding flags,
- downloaded PDFs and images,
- in-memory caches.

Each needs the right storage. Wrong choices cause:
- **ANRs** (SharedPreferences `commit()` on the main thread),
- **lost data** (cache dir cleared by the OS),
- **security issues** (tokens in plain prefs),
- **memory pressure** (unbounded caches).

---

## 1. SharedPreferences problems

SharedPreferences was the default for a decade, but:
- **Synchronous API on the main thread:** the first `getX()` blocks while the whole XML file
  loads. `commit()` blocks on disk I/O.
- **`apply()` isn't really async-safe:** pending writes are flushed in `Activity.onStop` /
  `Service` lifecycle via `QueuedWork`. That's a well-known **ANR source** in Play Console.
- **No error signaling:** I/O errors are silently ignored.
- **No transactional updates across keys**, and **not safe across processes**.
- **No type safety:** `getString("key", …)` typos and type mismatches crash at runtime.
- **Change listeners** are weakly referenced and easy to lose.

---

## 2. Jetpack DataStore

DataStore is the replacement: **asynchronous (coroutines + Flow), transactional, and it reports
errors**.

### Preferences DataStore (key-value, no schema)

```kotlin
private val Context.settingsStore by preferencesDataStore(name = "settings")   // ONE instance per file per process

object Keys {
    val TextScale = floatPreferencesKey("text_scale")
    val HighContrast = booleanPreferencesKey("high_contrast")
    val ReduceMotion = booleanPreferencesKey("reduce_motion")
}

class AccessibilitySettingsRepository @Inject constructor(@ApplicationContext private val context: Context) {
    val settings: Flow<AccessibilitySettings> = context.settingsStore.data
        .catch { e -> if (e is IOException) emit(emptyPreferences()) else throw e }   // corrupted/IO → defaults
        .map { p -> AccessibilitySettings(
            textScale = p[Keys.TextScale] ?: 1f,
            highContrast = p[Keys.HighContrast] ?: false,
            reduceMotion = p[Keys.ReduceMotion] ?: false,
        ) }
        .distinctUntilChanged()

    suspend fun setHighContrast(enabled: Boolean) {
        context.settingsStore.edit { it[Keys.HighContrast] = enabled }     // atomic read-modify-write
    }
}
```

### Proto DataStore (typed schema)

```protobuf
// src/main/proto/accessibility_settings.proto
syntax = "proto3";
option java_package = "com.medicaprof.pro.data";
option java_multiple_files = true;

message AccessibilitySettingsProto {
  enum TextSize { TEXT_SIZE_DEFAULT = 0; SMALL = 1; LARGE = 2; EXTRA_LARGE = 3; }
  TextSize text_size = 1;
  bool high_contrast = 2;
  bool reduce_motion = 3;
}
```

```kotlin
object AccessibilitySerializer : Serializer<AccessibilitySettingsProto> {
    override val defaultValue: AccessibilitySettingsProto = AccessibilitySettingsProto.getDefaultInstance()
    override suspend fun readFrom(input: InputStream) = try { AccessibilitySettingsProto.parseFrom(input) }
        catch (e: InvalidProtocolBufferException) { throw CorruptionException("Cannot read proto", e) }
    override suspend fun writeTo(t: AccessibilitySettingsProto, output: OutputStream) = t.writeTo(output)
}

val Context.accessibilityStore by dataStore("accessibility.pb", AccessibilitySerializer,
    corruptionHandler = ReplaceFileCorruptionHandler { AccessibilitySerializer.defaultValue })

suspend fun setTextSize(size: TextSize) = context.accessibilityStore.updateData { it.toBuilder().setTextSize(size).build() }
```

- **Typed** and schema-evolvable: add fields with new numbers and old data still reads (proto3
  defaults).
- An alternative to protobuf: a **kotlinx.serialization JSON serializer** for a `@Serializable`
  data class. Same typed DataStore, no protobuf toolchain.

| | Preferences DataStore | Proto / typed DataStore |
|---|---|---|
| Schema | none (keys) | defined (proto/data class) |
| Type safety | per key | whole object |
| Setup | trivial | protobuf plugin or serializer |
| Best for | a handful of flags | structured settings, related fields updated together |

### Rules
- **One DataStore instance per file** (use the property delegate at top level or a DI singleton).
  Two instances on the same file throw `IllegalStateException`.
- **Don't** store large or relational data (no queries, and the whole file is rewritten on each
  update). Use Room for that.
- **Multi-process:** use `MultiProcessDataStoreFactory`.
- **Reading synchronously at startup** (for example the theme before the first frame): avoid
  `runBlocking` on main where you can. Use the splash screen (`setKeepOnScreenCondition`) while
  the first value loads, or accept a tiny `runBlocking { data.first() }` cost knowingly.

### Migrating from SharedPreferences

```kotlin
preferencesDataStore(name = "settings", produceMigrations = { ctx ->
    listOf(SharedPreferencesMigration(ctx, "old_prefs_name"))     // copies keys, then deletes the old prefs
})
```

For Proto, `SharedPreferencesMigration(ctx, "old") { prefs: SharedPreferencesView, current -> mapped }`.

---

## 3. Files and storage locations

| Location | API | Visible to | Cleared on uninstall | Cleared by OS when low on space | Backed up | Use |
|---|---|---|---|---|---|---|
| Internal files | `context.filesDir` | your app only | ✅ | ❌ | ✅ (by default!) | user documents, drafts, downloaded PDFs you must keep |
| Internal cache | `context.cacheDir` | your app only | ✅ | ✅ (can be deleted anytime) | ❌ | re-downloadable data: images, HTTP cache |
| No-backup files | `context.noBackupFilesDir` | your app only | ✅ | ❌ | ❌ | tokens and device-specific IDs |
| App-specific external | `getExternalFilesDir()` | your app (others with root/USB) | ✅ | ❌ | ❌ | large media you own |
| Shared storage: media | `MediaStore` | all apps (with permission) | ❌ | ❌ | — | photos, videos the user expects in Gallery |
| Shared storage: documents | Storage Access Framework (`ACTION_CREATE_DOCUMENT`) | user-chosen | ❌ | ❌ | — | "Save prescription PDF to Downloads" |

### Scoped storage (Android 10+, enforced 11+)
- Apps can't freely read and write external storage anymore.
- Use `MediaStore` for media you create (no permission needed for your own files).
- Use the **Photo Picker** (`ActivityResultContracts.PickVisualMedia`) to let users pick images
  without storage permissions. Required for new apps instead of broad media permissions.
- Use **SAF** for documents.
- `MANAGE_EXTERNAL_STORAGE` is for file managers only. Play rejects other uses.

### Sharing files with other apps
Use **`FileProvider`** to share a `content://` URI with temporary permission
(`FLAG_GRANT_READ_URI_PERMISSION`). Never share `file://` paths (that crashes on Android 7+ with
`FileUriExposedException`).

### Backups and medical data
Auto Backup uploads `filesDir`, databases and shared prefs to the user's Google Drive by default.
For PHI, **exclude** sensitive data with `android:dataExtractionRules` (Android 12+) or
`fullBackupContent`, or set `android:allowBackup="false"`. Tokens must never be restored onto
another device (Phase 8).

### File I/O hygiene
- Do all I/O on `Dispatchers.IO`.
- Write atomically: write to `file.tmp`, then rename (or use `AtomicFile`), so a crash mid-write
  doesn't corrupt the file.
- Stream large files (`use { input.copyTo(output) }`). Don't read them fully into memory.
- Check `StorageManager.getAllocatableBytes()` before big downloads.

---

## 4. Image caching with Coil

Coil (Coroutine Image Loader) is the Kotlin-first image library and works well with Compose.

```kotlin
// Application-level singleton ImageLoader (Coil 3)
class App : Application(), SingletonImageLoader.Factory {
    override fun newImageLoader(context: PlatformContext) = ImageLoader.Builder(context)
        .memoryCache { MemoryCache.Builder().maxSizePercent(context, 0.20).build() }       // 20% of app memory
        .diskCache { DiskCache.Builder().directory(context.cacheDir.resolve("image_cache")).maxSizeBytes(100L * 1024 * 1024).build() }
        .crossfade(true)
        .build()
}

AsyncImage(
    model = ImageRequest.Builder(LocalPlatformContext.current)
        .data(doctor.photoUrl)
        .size(Size(96.dp.px, 96.dp.px))             // decode at display size, not full 4000px
        .memoryCacheKey("doctor-${doctor.id}")
        .build(),
    contentDescription = null,
    placeholder = painterResource(R.drawable.avatar_placeholder),
    error = painterResource(R.drawable.avatar_placeholder),
)
```

How Coil caches:
1. **Memory cache:** decoded bitmaps keyed by URL + size + transformations. It's instant, and
   survives configuration changes.
2. **Disk cache:** the encoded original bytes (respects HTTP cache headers unless configured
   otherwise).
3. **Network.**

Key ideas:
- **Downsampling:** Coil decodes at the target size automatically in Compose (it measures the
  composable). A 4000×3000 photo decoded fully takes **48 MB** (4 bytes per pixel), while at
  96×96 dp it's tiny.
- **Bitmap pooling** and **hardware bitmaps** (stored in GPU memory) reduce heap usage.
- Coil 3 is multiplatform. Glide is the long-standing alternative (Java, View-centric).
- **Private medical images** (lab scans, prescriptions) shouldn't be in a shared disk cache in
  plain form. Consider no disk caching for them (`diskCachePolicy(CachePolicy.DISABLED)`) or
  encrypted storage, and clear caches on logout.

Measure the cache hit rate with an `EventListener` (Coil has one, like OkHttp) that logs
`onSuccess` with `result.dataSource` (`MEMORY_CACHE`, `DISK`, `NETWORK`).

---

## 5. In-memory caches

### LruCache

```kotlin
val cache = object : LruCache<String, Doctor>(200) {}       // max 200 entries; evicts least recently used
// For bitmaps, override sizeOf() to count bytes instead of entries.
```

### A TTL cache with coroutines-safe access

```kotlin
class TtlCache<K : Any, V : Any>(
    private val ttl: Duration,
    private val maxSize: Int = 100,
    private val clock: () -> Long = System::currentTimeMillis,
) {
    private data class Entry<V>(val value: V, val storedAt: Long)
    private val mutex = Mutex()
    private val map = object : LinkedHashMap<K, Entry<V>>(16, 0.75f, true) {          // access order = LRU
        override fun removeEldestEntry(eldest: MutableMap.MutableEntry<K, Entry<V>>) = size > maxSize
    }

    suspend fun get(key: K): V? = mutex.withLock {
        val e = map[key] ?: return null
        if (clock() - e.storedAt > ttl.inWholeMilliseconds) { map.remove(key); null } else e.value
    }

    suspend fun put(key: K, value: V) = mutex.withLock { map[key] = Entry(value, clock()) }

    suspend fun getOrFetch(key: K, fetch: suspend () -> V): V =
        get(key) ?: fetch().also { put(key, it) }        // note: concurrent misses may fetch twice (see below)

    suspend fun invalidate(key: K) = mutex.withLock { map.remove(key) }
    suspend fun clear() = mutex.withLock { map.clear() }
}
```

**Request coalescing (avoiding the "cache stampede"):** if 10 callers miss at once, you want one
fetch. Store an in-flight `Deferred<V>` per key and let other callers `await()` it.

### Cache invalidation strategies
"There are only two hard things in computer science: cache invalidation and naming things"
(Phil Karlton).
- **TTL:** expire after time. Simple, but may serve stale data.
- **Explicit invalidation:** clear on write (after updating a doctor, invalidate `doctor-<id>`).
- **Event-driven:** push notifications or WebSocket events invalidate keys.
- **Versioned keys:** the key includes a version (`doctor-42-v7`). A new version means a natural
  miss.
- **Clear everything on logout:** essential for multi-user privacy.
- **Respond to memory pressure:** `ComponentCallbacks2.onTrimMemory()` lets you trim caches when
  the system is low on memory.

**Where should caching live?** Usually behind the repository. Callers don't know whether data came
from memory, disk or network. For offline-first data, Room *is* the cache, so don't add memory
caches without a measured reason.

---

## Pitfalls

1. SharedPreferences `commit()`/`apply()` ANRs.
2. Multiple DataStore instances for the same file.
3. Big or relational data in DataStore.
4. Important files in `cacheDir` (the OS deletes them).
5. Sharing `file://` URIs instead of FileProvider.
6. Auto Backup uploading PHI and tokens.
7. Decoding full-size images into small views.
8. Unbounded in-memory maps used as caches (memory leaks).
9. Not clearing caches on logout.
10. Non-atomic file writes corrupted by crashes.

---

## Interview questions

1. Why was SharedPreferences replaced? What are its ANR risks?
2. Preferences DataStore vs Proto DataStore?
3. How do you migrate from SharedPreferences to DataStore?
4. Where would you store: a token, a downloaded prescription PDF, doctor photos, a draft note?
5. What is scoped storage? How do you let users pick a photo without permissions?
6. How does Coil cache images? Why does downsampling matter?
7. How would you implement a TTL cache safely with coroutines? What's a cache stampede?
8. What cache invalidation strategies do you know?
9. How do you keep medical data out of backups?

---

## Exercises

1. **Proto DataStore.** Convert the Pro accessibility settings to typed DataStore (proto or
   kotlinx JSON serializer) with a migration from the current storage. Compare code and type
   safety.
2. **Coil hit rate.** Add a debug `EventListener` that counts memory/disk/network loads on the
   doctors list. Scroll back and forth and report the hit rate. Tune the cache size.
3. **TTL cache.** Implement `TtlCache` with request coalescing and unit-test expiry with a fake
   clock, LRU eviction, and coalescing (10 concurrent callers → one fetch).
4. **Backup rules.** Audit `dataExtractionRules` in both apps. Make sure tokens and PHI are excluded,
   and test with `adb shell bmgr backupnow`.
5. **Logout audit.** Make sure logout clears DataStore user data, image caches, in-memory caches,
   Room user tables and files.

---

## Resources (with what you'll learn there)

### Official documentation
- **DataStore**: https://developer.android.com/topic/libraries/architecture/datastore
  - Preferences vs Proto, setup, reading and writing, error handling, multi-process, and
    migration from SharedPreferences.
- **App data and files overview**: https://developer.android.com/training/data-storage
  - Every storage option compared in one table (app-specific, shared, preferences, databases).
- **Access app-specific files**: https://developer.android.com/training/data-storage/app-specific
  - filesDir vs cacheDir vs external app-specific, querying free space.
- **Scoped storage / shared storage overview**: https://developer.android.com/training/data-storage/shared
  - MediaStore, documents (SAF), and the permission changes per Android version.
- **Photo picker**: https://developer.android.com/training/data-storage/shared/photopicker
  - Picking images and videos without permissions, with backports to older versions.
- **FileProvider / sharing files**: https://developer.android.com/training/secure-file-sharing
  - Setting up FileProvider and granting temporary URI permissions.
- **Back up user data with Auto Backup**: https://developer.android.com/identity/data/autobackup
  - What gets backed up, include/exclude rules, `dataExtractionRules` for Android 12+.
- **Coil documentation**: https://coil-kt.github.io/coil/
  - ImageLoader configuration, caching, Compose integration, transformations, and event listeners.
- **Manage memory / onTrimMemory**: https://developer.android.com/topic/performance/memory
  - Responding to memory pressure and trimming caches.
- **LruCache**: https://developer.android.com/reference/android/util/LruCache
  - API reference with the bitmap `sizeOf` example.

### Articles and talks (search by exact title)
- **"Prefer Storing Data with Jetpack DataStore"**, *Android Developers Blog* (2020)
  - Why DataStore was created, and SharedPreferences' specific problems (ANRs via `QueuedWork`).
- **"All about Preferences DataStore"** and **"All about Proto DataStore"**, Simona Stojanovic,
  *Android Developers* (Medium)
  - Step-by-step guides with error handling, migrations and testing.
- **"Coil 3.0: Multiplatform"**, Colin White (colinwhite.me / Coil release notes)
  - What changed in Coil 3: KMP support, new package names, and network module changes.
- **"Handling Bitmaps / Loading large bitmaps efficiently"**, Android developer docs (legacy but
  conceptually important)
  - Why decoding at full size wastes memory, and inSampleSize. The concept behind Coil's
    downsampling.
- **"Caching: Two Hard Things"**, Martin Fowler (martinfowler.com/bliki/TwoHardThings.html)
  - The famous quote, with context and variants.

---

## Checklist

- [ ] I migrated settings to typed DataStore
- [ ] I know the right storage location for each kind of data
- [ ] I measured and tuned Coil's cache
- [ ] I built a tested TTL cache with coalescing
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
