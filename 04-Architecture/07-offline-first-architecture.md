# Offline-First Architecture

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 03–05, Phase 5 Room basics helpful

## Why it matters

Doctors work in hospital basements, clinics with bad Wi-Fi, and lifts. Patients open the app on
slow mobile data. An app that shows a spinner or "No internet" for data it already loaded
yesterday feels broken.

Offline-first means:
- **the app works with what it has**, and syncs when it can,
- instant screens (read from the DB),
- resilience to flaky networks,
- fewer server calls.

It's also one of the hardest topics in mobile (sync, conflicts), which makes it a favorite senior
interview subject.

---

## 1. The core principle: local DB as the single source of truth

```
          ┌──────────── UI observes ────────────┐
          │                                      │
   ┌──────▼──────┐   Flow   ┌────────────┐       │
   │  ViewModel  │ ◄─────── │ Repository │       │
   └─────────────┘          └─────┬──────┘       │
                                  │ reads ONLY from DB
                           ┌──────▼──────┐
                           │  Room (SSOT) │ ◄── writes ── Sync (network)
                           └─────────────┘
```

- The UI **never** reads directly from the network.
- The network's job is to **update the database**. The DB's `Flow` then pushes changes to the UI
  automatically.
- One data path for everything: first launch, refresh, push update and offline all render the
  same way.

```kotlin
class AppointmentRepository @Inject constructor(
    private val dao: AppointmentDao,
    private val api: AppointmentApi,
) {
    fun observeUpcoming(): Flow<List<Appointment>> =
        dao.observeUpcoming().map { list -> list.map(AppointmentEntity::toDomain) }

    suspend fun refresh() {
        val remote = api.upcoming()
        dao.upsertAll(remote.map(AppointmentDto::toEntity))
    }
}
```

---

## 2. Read strategies

| Strategy | Behavior | Use for |
|---|---|---|
| **Cache-only** | show local, never fetch | static reference data shipped with the app |
| **Network-only** | always fetch, no cache | payments, real-time availability at confirmation time |
| **Cache-then-network / stale-while-revalidate** | show local immediately, fetch in the background, DB update refreshes the UI | most lists: appointments, doctors, clinics |
| **Network-first, cache fallback** | try network, use cache on failure | data that must be fresh when possible (lab results summary) |
| **Time-based (TTL)** | fetch only if local data is older than N minutes | doctor directory, specialties |

```kotlin
// Stale-while-revalidate in the ViewModel
val state = repo.observeUpcoming()
    .map { list -> if (list.isEmpty()) ContentState.Empty else ContentState.Loaded(list.map(::toUi)) }
    .stateIn(viewModelScope, SharingStarted.WhileSubscribed(5_000), ContentState.Loading)

init { viewModelScope.launch { runCatching { repo.refresh() }.onFailure { showStaleBanner() } } }
```

**UI states in offline-first:** "Loading" should only appear when there's **no local data at
all**. With local data, show it, plus a subtle refreshing indicator or a "Last updated 10:42 ·
offline" banner. Keep data and sync status as separate fields in UiState.

### Freshness metadata
Store `lastSyncedAt` per collection (in DataStore or a `sync_metadata` table) to drive TTL
decisions and "last updated" labels.

---

## 3. Write strategies

### A. Online-only writes
Send to the server, then update the DB on success. It's simple, and correct for anything that must
be confirmed by the server immediately (booking a slot that others might take, payments).

### B. Optimistic updates
Update the DB immediately so the UI reacts instantly, send to the server, and **roll back** on
failure.

```kotlin
suspend fun toggleFavorite(doctorId: DoctorId) {
    val before = dao.isFavorite(doctorId)
    dao.setFavorite(doctorId, !before)                  // UI updates instantly via Flow
    try { api.setFavorite(doctorId.value, !before) }
    catch (e: IOException) { dao.setFavorite(doctorId, before); throw e }   // rollback + show error
}
```

Good for low-risk, reversible actions: favorites, read receipts, toggling settings.

### C. The outbox pattern (queued writes)

Persist the **intent to write** locally and sync it later, even after app restarts:

```kotlin
@Entity(tableName = "outbox")
data class OutboxEntry(
    @PrimaryKey val id: String = UUID.randomUUID().toString(),  // also the idempotency key
    val type: String,                // "CREATE_NOTE", "UPDATE_NOTE"
    val payload: String,             // JSON
    val createdAt: Long,
    val attempts: Int = 0,
)

suspend fun createNote(patientId: PatientId, text: String) {
    val note = NoteEntity(id = UUID.randomUUID().toString(), patientId = patientId.value, text = text,
        syncState = SyncState.PENDING)
    db.withTransaction {                                        // atomic: note + outbox entry
        noteDao.insert(note)
        outboxDao.insert(OutboxEntry(type = "CREATE_NOTE", payload = json.encodeToString(note.toDto()),
            createdAt = clock.millis()))
    }
    SyncWorker.enqueue(workManager)
}
```

```kotlin
@HiltWorker
class SyncWorker @AssistedInject constructor(
    @Assisted ctx: Context, @Assisted params: WorkerParameters,
    private val outbox: OutboxDao, private val api: NotesApi, private val noteDao: NoteDao,
) : CoroutineWorker(ctx, params) {

    override suspend fun doWork(): Result {
        for (entry in outbox.pendingOrdered()) {               // process in order
            try {
                api.send(entry.type, entry.payload, idempotencyKey = entry.id)
                outbox.delete(entry.id)
                noteDao.markSynced(entry.entityId())
            } catch (e: IOException) {
                return Result.retry()                            // exponential backoff
            } catch (e: HttpException) {
                if (e.code() in 400..499) { outbox.markFailed(entry.id); noteDao.markFailed(entry.entityId()) }
                else return Result.retry()
            }
        }
        return Result.success()
    }

    companion object {
        fun enqueue(wm: WorkManager) = wm.enqueueUniqueWork(
            "outbox-sync", ExistingWorkPolicy.APPEND_OR_REPLACE,
            OneTimeWorkRequestBuilder<SyncWorker>()
                .setConstraints(Constraints(requiredNetworkType = NetworkType.CONNECTED))
                .setBackoffCriteria(BackoffPolicy.EXPONENTIAL, 30, TimeUnit.SECONDS)
                .build())
    }
}
```

Key ideas:
- **Client-generated IDs (UUIDs)** let you create entities offline and reference them before the
  server knows them.
- **Idempotency keys** mean a retried request (the server got it, but the response was lost)
  doesn't create duplicates. The server must deduplicate by key.
- **Ordering:** process the outbox in order (create before update before delete).
- **Show sync state in the UI:** pending (clock icon), failed (retry action), synced.
- **Poison messages:** a permanently failing entry (4xx) must not block the queue forever. Mark it
  failed and surface it to the user.

---

## 4. Sync

### Pull sync: getting server changes

- **Full sync:** download everything and replace. Simple, but expensive. OK for small datasets.
- **Incremental sync (delta):** `GET /appointments/changes?since=<cursor>` returns changed and
  deleted items since a cursor or version.
  - **Tombstones:** the server must report **deletions** (`{id, deleted: true}`). Otherwise
    deleted items live forever on devices.
  - **Cursor/version:** prefer a server-generated monotonic version or change-list token over
    client timestamps (device clocks lie).
- **Now in Android's approach:** a **change list** per entity type, with versions stored locally
  (`ChangeListVersions`) and a `Synchronizer` interface that each repository implements.

### When to sync
- **On app start / screen open:** stale-while-revalidate.
- **Periodically:** `PeriodicWorkRequest` (minimum 15 minutes, battery-friendly, inexact).
- **On push:** FCM data message "appointments changed" → enqueue a sync (Phase 5, file 06).
  Better than polling.
- **On connectivity regained:** WorkManager's `NetworkType.CONNECTED` constraint handles this.
- **Pull-to-refresh:** a user-initiated, expedited sync.

### Initial sync and large data
Use paging (Phase 5) with `RemoteMediator`, which writes pages into Room. Prioritize what the user
sees first.

---

## 5. Conflict resolution

A conflict happens when the same record changes on the device (offline) and on the server (by
another device or a receptionist) before sync.

| Strategy | How | Good for | Risk |
|---|---|---|---|
| **Last-write-wins (LWW)** | the latest timestamp wins | settings, low-value data | silently loses edits. Clock skew picks the wrong winner |
| **Server wins** | the client discards its local change on conflict | authoritative server data (appointment status) | user edits lost (tell them!) |
| **Client wins** | overwrite the server | single-owner data (my private notes) | overwrites others' changes |
| **Optimistic concurrency (versioning)** | each record has a `version`. Update sends `If-Match: version`, the server rejects with **409/412** if it changed | most business data | needs a merge or user decision on conflict |
| **Field-level merge** | merge non-overlapping field changes | profile forms | complex |
| **User resolution** | show both versions and let the user choose | important documents | UX complexity |
| **CRDTs** | data structures that merge automatically without conflicts | collaborative editing, counters, sets | complex. Libraries: Automerge, Yjs |

**For medical data** (patient records, prescriptions), silent LWW is dangerous. Use
**versioning + explicit conflict handling**, keep an audit trail, and prefer server-authoritative
workflows for clinical decisions.

```kotlin
// Optimistic concurrency on update
val response = api.updateProfile(id, dto, ifMatch = local.version)
when (response.code()) {
    200 -> dao.upsert(response.body()!!.toEntity())           // new version from server
    409, 412 -> dao.markConflict(id, serverVersion = api.profile(id).toEntity())  // UI asks the user
}
```

---

## 6. What NOT to make offline

- **Payments and wallet balances:** always online, server-confirmed.
- **Slot booking confirmation:** availability changes every second. You can draft offline, but
  confirm online.
- **Medical decisions needing fresh data:** lab results, critical alerts, medication changes.
  Show cached data with a clear **"last updated" timestamp and an offline warning**.
- **Authentication and permissions changes:** a revoked doctor account must not keep working
  offline for weeks. Use token expiry and periodic validation.
- **Sensitive data at rest:** if you cache PHI (protected health information), encrypt it
  (SQLCipher, or at least full-disk encryption + no backups), clear it on logout, and minimize
  what's cached (Phase 8).

---

## 7. Testing offline behavior

- **Unit tests:** fake API that throws `IOException` and a real in-memory Room DB
  (`Room.inMemoryDatabaseBuilder`). Assert that the UI still gets cached data, and that the outbox
  gets an entry.
- **WorkManager tests:** `WorkManagerTestInitHelper` + `TestDriver.setAllConstraintsMet()` to
  simulate connectivity.
- **Manual:**
  - airplane mode,
  - the emulator's network throttling (`Extended controls → Cellular → Network type: EDGE`),
  - Charles/Proxyman to inject failures and latency,
  - kill the app mid-sync.
- **Conflict scenarios:** edit on two devices offline, then reconnect both.

---

## Pitfalls

1. The UI reading from the network directly ("offline-first" in name only).
2. Showing a full-screen spinner while cached data exists.
3. Server-generated IDs only, so you can't create entities offline.
4. Retries without idempotency keys, which creates duplicates.
5. No tombstones: deleted items never disappear.
6. Client timestamps used for sync cursors and LWW (clock skew).
7. Silent last-write-wins on medical data.
8. Unencrypted PHI cache surviving logout.
9. One poison message blocking the whole outbox.
10. Using `PeriodicWorkRequest` expecting exact timing.

---

## Interview questions

1. What does "the database is the single source of truth" mean in practice?
2. Compare read strategies: stale-while-revalidate, network-first, TTL.
3. How do optimistic updates work? When are they appropriate?
4. Design an outbox for offline writes. How do you avoid duplicates?
5. Full vs incremental sync? What are tombstones?
6. Compare conflict resolution strategies. Which would you use for patient records, and why?
7. What should never work offline in a medical app?
8. How do you test offline behavior?

---

## Exercises

1. **Appointments offline model.** Design tables, sync states, sync metadata, and conflict rules
   for appointments. Write it up as an ADR.
2. **Outbox.** Implement "create note" with an outbox + WorkManager in a scratch project. Test it
   in airplane mode, then kill the app and reconnect.
3. **Conflict ADR.** Write an ADR comparing LWW, versioning and user resolution for patient
   profile edits. Pick one and justify it.
4. **Offline UX.** Add a "Last updated · offline" banner to one list screen in the patient app,
   driven by sync metadata.
5. **Idempotency.** Implement an idempotency-key check in a tiny Ktor backend (Phase 11) and show
   that retried requests don't duplicate.

---

## Resources (with what you'll learn there)

### Official documentation
- **Build an offline-first app**: https://developer.android.com/topic/architecture/data-layer/offline-first
  - Local data source as SSOT, read strategies, write strategies (online-only, queued, lazy), sync
    (pull vs push), conflict resolution, and WorkManager.
- **Now in Android: architecture and sync**: https://github.com/android/nowinandroid/blob/main/docs/ArchitectureLearningJourney.md
  - Offline-first repositories, the change-list sync design (`Synchronizer`, versions), and how
    sync is scheduled.
- **WorkManager**: https://developer.android.com/develop/background-work/background-tasks/persistent
  - Constraints, unique work, chaining, backoff, expedited work, testing.
- **Room**: https://developer.android.com/training/data-storage/room
  - Entities, DAOs returning `Flow`, transactions, in-memory testing.
- **Paging with network + database (RemoteMediator)**: https://developer.android.com/topic/libraries/architecture/paging/v3-network-db
  - Paging data into Room as a cache for offline-friendly infinite lists.
- **Store5** (Mobile Native Foundation): https://github.com/MobileNativeFoundation/Store
  - A library implementing cache + network + SSOT patterns. Study its design even if you don't
    use it.

### Articles and talks (search by exact title)
- **"Offline-first apps with Room and WorkManager"**, *Android Developers* (Medium)
  - A practical walkthrough of SSOT repositories and sync workers.
- **"Designing robust and predictable APIs with idempotency"**, Stripe engineering blog
  (stripe.com/blog/idempotency)
  - Idempotency keys explained by the company that popularized them, with retry strategies.
- **"Local-first software: you own your data, in spite of the cloud"**, Ink & Switch (Kleppmann
  et al., 2019): https://www.inkandswitch.com/local-first/
  - The seven ideals of local-first software, and CRDTs as an approach to sync without conflicts.
- **"Transactional outbox pattern"**, microservices.io (Chris Richardson)
  - The backend version of the outbox. Same principle: atomic local write + reliable delivery.
- **Designing Data-Intensive Applications** (Martin Kleppmann), chapters 5 (replication) and 9
  (consistency)
  - Replication lag, conflict handling, last-write-wins pitfalls, and clocks. The theory behind
    mobile sync.
- **"Offline first"**, offlinefirst.org community resources
  - Patterns and UX guidance for offline-capable apps.

---

## Checklist

- [ ] I can explain SSOT and the main read and write strategies
- [ ] I implemented an outbox with idempotency and tested it offline
- [ ] I wrote a conflict-resolution ADR for patient data
- [ ] I know what must stay online in a medical app
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
