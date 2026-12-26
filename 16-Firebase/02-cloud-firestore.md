# Cloud Firestore in Depth

> **Status:** ✅ Written in full · **Time:** ~7 hours · **Prerequisites:** file 01, Phase 4 file 07 (offline-first), Phase 10 file 06 (NoSQL, consistency)

## Why it matters

Firestore is the default Firebase database: a **serverless document database** with:
- real-time listeners,
- built-in offline support,
- direct, rule-protected access from mobile clients.

It can save you from writing a backend for many features (chat, notes, live status). It can also:
- produce **surprising bills** (you pay per document read),
- **block queries** you assumed were easy,
- **leak data** with weak rules.

Seniors design Firestore schemas around **queries, costs and rules**, not around tables.

---

## 1. Data model

```
clinics (collection)
└── c_12 (document)                     { name, address, timezone, ... }
    ├── doctors (subcollection)
    │   └── d_7                         { name, specialty, rating, ... }
    └── queue (subcollection)
        └── 2026-12-21                  { current: 14, waiting: 6 }

threads (collection)                    ← top-level, queried across clinics
└── t_99                                { clinicId, patientId, doctorId, lastMessage, updatedAt, participants: [uid1, uid2] }
    └── messages (subcollection)
        └── m_1                         { senderId, text, createdAt, status }
```

- **Documents** hold fields (strings, numbers, booleans, timestamps, geopoints, maps, arrays,
  references, bytes, null) and have **IDs** within a collection.
- **Collections** contain documents. **Subcollections** hang under documents (deleting a document
  **doesn't** delete its subcollections).
- **Limits** (check the current docs):
  - **1 MiB per document**,
  - field paths and index entries have limits,
  - a **sustained write rate of about 1 write per second per document** (more causes contention
    errors),
  - transactions/batches up to 500 writes.
- Two editions exist now: **Standard** (the classic Firestore), and **Enterprise** with a
  **MongoDB-compatible** API (2025). Most of this file is about the standard Firestore APIs.

### Modeling rules
1. **Model for your queries.** Firestore has no joins. Each screen should be served by one query
   (or a few document gets).
2. **Denormalize deliberately:** store `doctorName` and `doctorPhotoUrl` on the thread so the
   chat list renders without fetching each doctor. Update the copies with a Cloud Function when the
   doctor changes (file 06).
3. **Subcollections vs top-level collections:**
   - subcollections are good for strongly owned, unbounded children (messages of a thread),
   - top-level collections with a `clinicId` field are good when you query across parents (or use
     **collection group queries** on subcollections with the same name).
4. **Avoid unbounded arrays and maps in one document** (1 MiB limit, and every update rewrites
   the document): messages go in a subcollection, not a `messages` array.
5. **Hot documents** (a global counter updated by everyone) hit the write limit. Use
   **distributed counters** (N shards summed on read) or aggregate in a function.
6. **Store the fields your rules need:** for example `participants: [patientUid, doctorUid]` on a
   thread, so rules can check `request.auth.uid in resource.data.participants`.

---

## 2. Reading data

### One-time reads vs listeners

```kotlin
// One-time read (still served from cache when offline)
val doc = db.collection("clinics").document(clinicId).get().await()
val clinic = doc.toObject<ClinicDto>()

// Real-time listener as Flow (Kotlin extensions in firebase-firestore)
fun observeThreads(uid: String): Flow<List<ThreadDto>> =
    db.collection("threads")
        .whereArrayContains("participants", uid)
        .orderBy("updatedAt", Query.Direction.DESCENDING)
        .limit(30)
        .dataObjects<ThreadDto>()                   // Flow<List<ThreadDto>>; snapshots() gives raw QuerySnapshot

// Mapping class: needs a no-arg constructor (default values) for toObject/dataObjects
data class ThreadDto(
    @DocumentId val id: String = "",
    val clinicId: String = "",
    val participants: List<String> = emptyList(),
    val lastMessage: String = "",
    @ServerTimestamp val updatedAt: Timestamp? = null,
)
```

- A listener **charges reads for every document in the initial result**, then **only for changed
  documents** (and re-reads after a disconnect longer than 30 minutes).
- `snapshot.metadata.isFromCache` tells you whether the data came from the local cache. Use
  `hasPendingWrites` to show "sending…" for local writes not yet confirmed by the server.
- Collect listeners **with the lifecycle** (`collectAsStateWithLifecycle`, `stateIn` with
  `WhileSubscribed`). A forgotten listener keeps costing reads and battery.

### Queries and indexes

```kotlin
db.collection("clinics").document(cId).collection("doctors")
    .whereEqualTo("specialty", "cardiology")
    .whereGreaterThanOrEqualTo("rating", 4.0)
    .orderBy("rating", Query.Direction.DESCENDING)
    .limit(20)
```

- Single-field indexes are automatic. **Composite indexes** (equality + range/order on different
  fields) must be created. The error message contains a link that creates the index, and you
  should commit indexes to `firestore.indexes.json` and deploy them with the CLI.
- **Query capabilities:**
  - `==`, `!=`, `<`, `<=`, `>`, `>=`,
  - `in` / `not-in` / `array-contains-any` (up to 30 values),
  - `array-contains`,
  - **OR queries** (`Filter.or(...)`),
  - range/inequality filters on **multiple fields** (supported since 2024, with index and cost
    considerations).
- **Not supported:**
  - full-text search (use Algolia/Typesense/Meilisearch extensions, or vector search for semantic
    search),
  - joins,
  - "contains substring".
- **Aggregations:** `count()`, `sum()` and `average()` aggregation queries are charged at about
  1 read per 1000 index entries, which is much cheaper than reading every document.

### Pagination (cursors)

```kotlin
val first = query.limit(20).get().await()
val next = query.startAfter(first.documents.last()).limit(20).get().await()   // cursor = last document snapshot
```

Never use offsets (Firestore charges for skipped documents). Paging 3 works well with a
`PagingSource` that keeps the last `DocumentSnapshot` as the key.

---

## 3. Writing data

```kotlin
// Add with auto-ID, server timestamp, atomic increment
val ref = db.collection("threads").document(threadId).collection("messages").document()   // client-generated ID (offline-friendly, idempotent)
val batch = db.batch()
batch.set(ref, mapOf("senderId" to uid, "text" to text, "createdAt" to FieldValue.serverTimestamp()))
batch.update(db.collection("threads").document(threadId), mapOf(
    "lastMessage" to text.take(100),
    "updatedAt" to FieldValue.serverTimestamp(),
    "unread.$otherUid" to FieldValue.increment(1),
))
batch.commit()                       // don't await when offline: completes when the server acknowledges
```

- **`set` vs `update` vs `set(..., SetOptions.merge())`:** `set` replaces the document, `update`
  fails if the document doesn't exist, and merge combines fields.
- **Batched writes:** atomic, up to 500 operations, **work offline** (queued).
- **Transactions:** read-then-write with automatic retries on contention. **They fail when
  offline.** All reads must come before the writes.

```kotlin
// Book a slot safely (no double booking) — runs on the server's latest data
db.runTransaction { tx ->
    val slotRef = db.document("clinics/$cId/slots/$slotId")
    val slot = tx.get(slotRef)
    if (slot.getString("status") != "free") throw FirebaseFirestoreException("taken", FirebaseFirestoreException.Code.ABORTED)
    tx.update(slotRef, mapOf("status" to "booked", "patientId" to uid, "bookedAt" to FieldValue.serverTimestamp()))
    tx.set(db.collection("appointments").document(), mapOf("slotId" to slotId, "patientId" to uid /* … */))
}.await()
```

For bookings, a **callable Cloud Function** doing the transaction (file 06) is usually better: the
client can't bypass business rules, and you can enforce App Check and validate everything server
side.

- **Server timestamps:** while a write is pending locally, the field reads as `null` (or an
  estimate with `ServerTimestampBehavior.ESTIMATE`). Handle that in the UI.
- **Delete:** deleting a document doesn't delete its subcollections. Use a function, the CLI
  (`firebase firestore:delete --recursive`), or `recursiveDelete` in the Admin SDK.

---

## 4. Offline persistence

- On Android and iOS, **offline persistence is enabled by default**:
  - listeners receive cached data,
  - writes are queued,
  - everything syncs when the connection returns.
- Configure the cache:

```kotlin
db.firestoreSettings = firestoreSettings {
    setLocalCacheSettings(persistentCacheSettings { setSizeBytes(100L * 1024 * 1024) })   // default 100 MB; CACHE_SIZE_UNLIMITED possible
}
```

- **Offline writes are optimistic:** the UI updates instantly. If security rules reject the write
  later, the local change is **rolled back** and the task fails. Surface that to the user.
- **Conflict resolution is last-write-wins** per field/document at the server. For conflicts that
  matter, use transactions (online only), version fields checked by rules, or functions.
- **Comparison with Room + your own sync (Phase 4, file 07):**

| | Firestore offline | Room + custom sync |
|---|---|---|
| Effort | built in | you build it |
| Control | limited (cache eviction, query against cache, LWW) | full (outbox, conflict rules, schema) |
| Complex local queries | only what Firestore queries support | full SQL |
| Encryption at rest | the cache isn't encrypted by Firestore (relies on device encryption) | you can use SQLCipher |
| Cross-backend | Firebase only | any backend |

For **medical records**, consider whether the unencrypted local cache meets your requirements.
Device encryption usually covers it, but document the decision (Phase 8).

---

## 5. Security rules for Firestore

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {

    function signedIn() { return request.auth != null; }
    function isParticipant(thread) { return signedIn() && request.auth.uid in thread.participants; }
    function isDoctor() { return signedIn() && request.auth.token.role == 'doctor'; }

    match /threads/{threadId} {
      allow read: if isParticipant(resource.data);
      allow create: if signedIn()
        && request.auth.uid in request.resource.data.participants
        && request.resource.data.participants.size() == 2;
      allow update: if isParticipant(resource.data)
        && request.resource.data.diff(resource.data).affectedKeys().hasOnly(['lastMessage', 'updatedAt', 'unread']);

      match /messages/{messageId} {
        allow read: if isParticipant(get(/databases/$(database)/documents/threads/$(threadId)).data);
        allow create: if isParticipant(get(/databases/$(database)/documents/threads/$(threadId)).data)
          && request.resource.data.senderId == request.auth.uid
          && request.resource.data.text is string
          && request.resource.data.text.size() <= 2000
          && request.resource.data.createdAt == request.time;          // forces serverTimestamp
        allow update, delete: if false;                                 // messages are immutable
      }
    }

    match /clinics/{clinicId}/doctors/{doctorId} {
      allow read: if true;                                              // public directory
      allow write: if isDoctor() && request.auth.uid == doctorId;
    }
  }
}
```

**Key facts:**
- **Rules are not filters.** A query must be provably limited to allowed documents, or **the
  whole query is denied**. For example, `whereArrayContains("participants", uid)` is needed for
  the thread rule above to allow the query.
- `resource.data` is the existing document, and `request.resource.data` is the document after the
  write.
- **Validate types, sizes, allowed fields and ownership** on every write.
- `get()`/`exists()` lookups cost a read each (with limits per request).
- **Test rules** with the Emulator Suite and `@firebase/rules-unit-testing` (file 06). Never ship
  rules you haven't tested.
- **Never leave test-mode rules** (`allow read, write: if request.time < timestamp.date(...)`)
  in production.

---

## 6. Cost model and performance

- Billing (check current pricing):
  - **document reads, writes and deletes**,
  - storage,
  - network egress.
- **Common cost bugs:**
  - a listener on a large collection without `limit`,
  - listeners re-created on every recomposition or configuration change,
  - "count by reading everything" (use `count()`),
  - fan-out writes in loops,
  - Cloud Functions triggered by their own writes (infinite loops!).
- **Estimate per screen:** "The chat list = 30 reads on open + 1 per changed thread". Multiply by
  DAU × opens per day.
- **Performance:**
  - keep documents small (download only what the screen needs, or split "summary" and "detail"
    documents),
  - avoid huge `in` queries,
  - choose the database **location** near users (it's fixed after creation, and multi-region
    options cost more).
- **Monitoring:** the Firestore usage dashboard, Cloud Monitoring metrics, and **Query Explain**
  (`query.explain()`) to see index usage and read counts.

---

## Pitfalls

1. Modeling relationally and then needing joins.
2. Unbounded arrays or one huge document per user.
3. Hot documents written more than about once per second.
4. Listeners without limits, or never removed (costs, battery).
5. Transactions in offline-first flows (they fail offline).
6. Expecting rules to filter query results.
7. Trusting client data (prices, roles, timestamps) without rule validation.
8. Forgetting that subcollections survive parent deletion.
9. Choosing a far database location, which can't be changed later.

---

## Interview questions

1. How do you model chat threads and messages in Firestore? Why a subcollection?
2. What do listeners cost? How do you keep reads under control?
3. Which queries can't Firestore do, and what do you use instead?
4. Batched writes vs transactions: differences, and offline behavior?
5. How do offline writes and rule rejections interact?
6. "Rules are not filters": explain with an example.
7. How would you prevent double booking with Firestore?
8. When would you choose Room + your own backend over Firestore?

---

## Exercises

1. **Chat schema and rules.** Implement MedicaLab clinic chat (threads + messages) with
   `dataObjects()` flows, pagination, unread counters, client-generated IDs and pending-state UI.
   Write the rules above, extended, and test them in the emulator (allowed and denied cases).
2. **Booking.** Implement slot booking with a transaction, then move it to a callable function
   (file 06). Run a concurrency test with two clients booking the same slot.
3. **Cost estimate.** For 50k DAU, estimate daily reads, writes and cost for the chat feature.
   Then reduce reads by 50% (summary documents, limits, cache-first reads).
4. **Offline behavior.** Put the emulator in airplane mode, send messages, edit a thread, and
   create a write that rules will reject. Observe the queued writes, the sync, and the rollback.
   Show it correctly in the UI.

---

## Resources (with what you'll learn there)

### Official documentation
- **Cloud Firestore docs**: https://firebase.google.com/docs/firestore
  - Data model, adding/reading/querying data, listeners, offline, transactions, indexes and
    pricing.
- **Choose a data structure** and **Best practices**: https://firebase.google.com/docs/firestore/manage-data/structure-data and https://firebase.google.com/docs/firestore/best-practices
  - Subcollections vs nested data vs root collections, hot spots, document size, and ID design.
- **Query limitations / OR queries / multiple range filters**: https://firebase.google.com/docs/firestore/query-data/queries
  - Exactly what's supported, plus the index requirements.
- **Aggregation queries**: https://firebase.google.com/docs/firestore/query-data/aggregation-queries
  - count/sum/average and their pricing.
- **Transactions and batched writes**: https://firebase.google.com/docs/firestore/manage-data/transactions
  - Retry behavior, offline failures, and limits.
- **Access data offline**: https://firebase.google.com/docs/firestore/manage-data/enable-offline
  - Cache settings, listening to offline data, and metadata changes.
- **Security rules for Firestore**: https://firebase.google.com/docs/firestore/security/get-started (especially "Writing conditions" and "Rules are not filters")
  - Rule syntax, functions, data validation, and securely querying data.
- **Understand Cloud Firestore billing**: https://firebase.google.com/docs/firestore/pricing
  - What counts as a read (listeners, queries, rules `get()`), and egress.
- **Distributed counters**: https://firebase.google.com/docs/firestore/solutions/counters
  - Sharded counters for high write rates.

### Videos and articles (search by exact title)
- **"Get to know Cloud Firestore"** (YouTube series, Todd Kerpelman, Firebase channel)
  - Data modeling ("What is a NoSQL database?", "How do queries work?", "Pricing", "Security
    rules"). **The best introduction. Watch all episodes.**
- **"Firestore data modeling"** / **"Firestore pricing gotchas"**, Fireship videos and blog posts
  - Practical patterns (denormalization, aggregation, role-based access) and cost traps.
- **"The Firebase Database For SQL Developers"** (Firebase YouTube series)
  - Translating SQL thinking into NoSQL patterns (the concepts apply to Firestore too).
- **Doug Stevenson's "Firestore" articles** (Medium)
  - Deep dives on listeners and costs, rules, and offline behavior.

---

## Checklist

- [ ] I can model data around queries, rules and costs
- [ ] I use dataObjects()/snapshots() flows with lifecycle-aware collection and pagination
- [ ] I understand batched writes, transactions and offline behavior
- [ ] My rules are tested in the emulator
- [ ] I can estimate and reduce Firestore costs

## My notes

_Write your 5-line summary here after finishing the file._
