# Realtime Database and Presence

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01–02

## Why it matters

The **Firebase Realtime Database (RTDB)** is Firebase's original database: one big **JSON tree**
synced in real time over a persistent connection, with very low latency. Firestore is the general
default now, but RTDB is still the **better tool** for some features:
- **presence** ("Dr. Omar is online"), using `onDisconnect`,
- **live, frequently changing state** (the clinic queue number, typing indicators, live location),
- **many tiny writes**, where Firestore's per-operation pricing and per-document write limits
  would hurt.

Many production apps use **both**: Firestore for documents, RTDB for live ephemeral state.

---

## 1. Firestore vs Realtime Database

| | Realtime Database | Cloud Firestore |
|---|---|---|
| Data model | one JSON tree | collections of documents |
| Queries | **simple**: sort/filter on **one** child key per query | compound queries, indexes, OR, aggregations |
| Latency | very low (persistent WebSocket) | low |
| Pricing | **bandwidth + storage** (not per operation) | **per read/write/delete** + storage + egress |
| Writes | high rates are OK. Many tiny updates are cheap | ~1 write/s per document sustained |
| Offline | Android/iOS: **off by default** (`setPersistenceEnabled(true)`) | on by default |
| Presence | built in (`onDisconnect`, `.info/connected`) | needs RTDB or functions |
| Scaling | up to ~200k simultaneous connections per database instance. **Shard** across multiple instances beyond that | automatic |
| Security rules | JSON-based, cascading | rules language with functions |
| Transactions | per-node compare-and-set transactions | multi-document transactions |

**Rule:** use Firestore for **structured, queryable data**, and RTDB for **ephemeral,
high-frequency, presence-like state**.

---

## 2. Data structure: design a flat tree

```json
{
  "queues": {
    "c_12": {
      "2026-12-21": { "current": 14, "lastCalledAt": 1797840000000, "doctorStatus": "in_session" }
    }
  },
  "queueTickets": {
    "c_12_2026-12-21": {
      "u_9": { "number": 20, "createdAt": 1797836400000 }
    }
  },
  "presence": {
    "d_7": { "state": "online", "lastChanged": 1797840000000 }
  },
  "typing": {
    "t_99": { "u_9": true }
  }
}
```

- **Keep it flat.** Reading a node downloads **everything below it**. Never nest big data under a
  node you listen to (`/clinics/c_12` containing all tickets means listening to the clinic
  downloads every ticket).
- **Denormalize and fan out:** write the same value to several paths in one **multi-path update**
  (atomic).
- **Keys:** push IDs (`push()`) are chronologically sortable and collision-free. Use them for
  lists. Use UIDs as keys for per-user data (cheap existence checks and rules).
- **Avoid arrays** (RTDB stores them as objects with numeric keys, and concurrent edits are
  messy). Use maps keyed by ID.

---

## 3. Reading and writing in Kotlin

```kotlin
val db = Firebase.database("https://medicalab-prod-default-rtdb.europe-west1.firebasedatabase.app")   // regional URL
// db.setPersistenceEnabled(true)   ← call once, before any other usage, if you want disk persistence

// Observe a node as Flow
fun observeQueue(clinicId: String, day: String): Flow<QueueState?> = callbackFlow {
    val ref = db.getReference("queues/$clinicId/$day")
    val listener = object : ValueEventListener {
        override fun onDataChange(snapshot: DataSnapshot) { trySend(snapshot.getValue<QueueState>()) }
        override fun onCancelled(error: DatabaseError) { close(error.toException()) }   // e.g., permission denied
    }
    ref.addValueEventListener(listener)
    awaitClose { ref.removeEventListener(listener) }
}
// (The SDK also provides Kotlin Flow extensions: ref.snapshots / ref.childEvents)

data class QueueState(val current: Int = 0, val lastCalledAt: Long = 0, val doctorStatus: String = "")   // default values for getValue

// Child events for lists (added/changed/removed/moved) — efficient for long lists
ref.orderByChild("createdAt").limitToLast(50).addChildEventListener(/* … */)

// Writes
db.getReference("queues/$cId/$day/doctorStatus").setValue("break")
db.reference.updateChildren(mapOf(                       // multi-path update: atomic across paths
    "queues/$cId/$day/current" to 15,
    "queues/$cId/$day/lastCalledAt" to ServerValue.TIMESTAMP,
    "queueTickets/${cId}_$day/u_9/calledAt" to ServerValue.TIMESTAMP,
))

// Transaction: safely take the next ticket number
db.getReference("queues/$cId/$day/lastTicket").runTransaction(object : Transaction.Handler {
    override fun doTransaction(current: MutableData): Transaction.Result {
        val next = (current.getValue<Int>() ?: 0) + 1
        current.value = next
        return Transaction.success(current)
    }
    override fun onComplete(error: DatabaseError?, committed: Boolean, snapshot: DataSnapshot?) { /* use snapshot value */ }
})
```

- **Queries:** one `orderByChild/orderByKey/orderByValue` per query, plus
  `startAt/endAt/equalTo/limitToFirst/limitToLast`. Add **`.indexOn`** in the rules for ordered
  children, or every query downloads and sorts on the client (with a warning in Logcat).
- `ServerValue.TIMESTAMP` and `ServerValue.increment(n)` are server-side values (atomic increments
  without a transaction).
- `keepSynced(true)` keeps a path fresh in the local cache even without active listeners. Use it
  for small, important nodes.
- Transactions run **optimistically on the client** and may be called several times. Keep them
  pure and fast. Offline, they wait for the connection.

---

## 4. Presence: the killer feature

The goal is to show a doctor as **online/offline** reliably, even when the app crashes or the
network drops.

```kotlin
fun startPresence(uid: String) {
    val status = db.getReference("presence/$uid")
    val connected = db.getReference(".info/connected")          // special local node: true when connected to RTDB

    connected.addValueEventListener(object : ValueEventListener {
        override fun onDataChange(s: DataSnapshot) {
            if (s.getValue<Boolean>() != true) return
            // 1) Register what the SERVER should write if this client disconnects (crash, network loss, app killed)
            status.onDisconnect()
                .setValue(mapOf("state" to "offline", "lastChanged" to ServerValue.TIMESTAMP))
                .addOnSuccessListener {
                    // 2) Only after the server accepted the onDisconnect, mark online
                    status.setValue(mapOf("state" to "online", "lastChanged" to ServerValue.TIMESTAMP))
                }
        }
        override fun onCancelled(e: DatabaseError) {}
    })
}
```

**How it works:**
- `.info/connected` reflects the client's connection to the RTDB servers.
- `onDisconnect()` operations are **stored on the server** and run when the server detects the
  client is gone (a socket close, or a timeout of about a minute for silent drops).
- Re-register `onDisconnect` **on every reconnect** (hence the listener above).

**Multi-device:** if a doctor uses a phone and a tablet, one device going offline shouldn't mark
them offline. Store one connection per device under `presence/$uid/connections/{pushId}` with
`onDisconnect().removeValue()`. The user is online if `connections` has any children.

**Presence in Firestore:** Firestore has no `onDisconnect`. The documented pattern **mirrors RTDB
presence into Firestore** with a Cloud Function triggered on RTDB `presence/{uid}` writes.

**Privacy:** presence reveals behavior. For doctors, show it only to patients with active threads,
or only as "available today", and make it opt-in.

---

## 5. Security rules for RTDB

```json
{
  "rules": {
    "queues": {
      "$clinicId": {
        "$day": {
          ".read": "auth != null",
          ".write": "auth != null && auth.token.role == 'doctor' && auth.token.clinicIds.contains($clinicId)",
          "current": { ".validate": "newData.isNumber() && newData.val() >= 0" },
          "doctorStatus": { ".validate": "newData.isString() && newData.val().matches(/^(in_session|break|closed)$/)" },
          "$other": { ".validate": "$other == 'lastCalledAt' || $other == 'lastTicket'" }
        }
      }
    },
    "queueTickets": {
      "$queueId": {
        ".indexOn": ["number"],
        "$uid": {
          ".read": "auth != null && auth.uid == $uid",
          ".write": "auth != null && auth.uid == $uid && !data.exists()"
        }
      }
    },
    "presence": {
      "$uid": {
        ".read": "auth != null",
        ".write": "auth != null && auth.uid == $uid"
      }
    }
  }
}
```

**Key facts (different from Firestore!):**
- **Rules cascade:** a `.read`/`.write` granted at a parent **can't be revoked** by a child rule.
  Grant access as deep as possible.
- `.validate` rules don't cascade and only run for non-null new data (deletes skip `.validate`).
- `data` is the existing value, `newData` is the value after the write, `root` is the database
  root, and `$variables` capture path segments.
- **Shallow reads:** you can't read a parent if only its children are readable, so design paths
  for your access patterns.
- Test with the emulator and rules unit tests (file 06).

---

## 6. Scaling and costs

- **Bandwidth** is the main cost driver:
  - listening high in the tree,
  - downloading big nodes repeatedly,
  - very chatty updates (live location every second for 10k users).
  - Throttle updates, and listen to small nodes.
- **Simultaneous connections:** about 200k per instance (check the current limits). Large apps
  **shard** across multiple database instances (for example one per region, or by clinic hash).
- **Profile** with `firebase database:profile` (it shows the most-read and most-written paths and
  the bandwidth).
- Choose the **region** when creating the instance (us-central1, europe-west1, asia-southeast1).

---

## Pitfalls

1. Deeply nested trees, so listeners download huge subtrees.
2. Missing `.indexOn` (client-side sorting of whole lists).
3. Granting `.read`/`.write` at a parent and expecting children to restrict it (cascading).
4. Forgetting to re-register `onDisconnect` after reconnecting.
5. Marking "online" before the `onDisconnect` was accepted (stuck "online" after crashes).
6. Assuming offline persistence is on by default (it's off for RTDB).
7. Using RTDB for complex queryable data that belongs in Firestore or SQL.
8. Exposing presence without privacy thought.

---

## Interview questions

1. When would you choose Realtime Database over Firestore? Give two examples.
2. How does `onDisconnect` work? Design reliable multi-device presence.
3. Why must the RTDB tree be flat?
4. How do rules cascade in RTDB, and why is that dangerous?
5. How is RTDB priced, and what makes it expensive?
6. How would you build a live clinic queue ("your turn in 3 patients")?

---

## Exercises

1. **Live clinic queue.** The doctor's app calls the next number (a multi-path update + a
   transaction for the ticket counter). The patient's app shows "current 14 · your number 20 ·
   about 6 ahead" with a Flow, and a Live Update/notification when they're two away.
2. **Presence.** Implement multi-device presence for doctors, then kill the app, toggle airplane
   mode and close it from recents. Observe and time the offline transitions. Mirror presence into
   Firestore with a Cloud Function.
3. **Rules.** Write and emulator-test the rules above: a patient can't change the queue, a doctor
   can only change their clinics' queues, and tickets can't be overwritten.
4. **Typing indicator.** Implement "typing…" in the chat using RTDB (`typing/{threadId}/{uid}` with
   `onDisconnect().removeValue()` and a debounce), while the messages stay in Firestore.

---

## Resources (with what you'll learn there)

### Official documentation
- **Firebase Realtime Database docs**: https://firebase.google.com/docs/database
  - Structure data, read/write, lists, offline capabilities, transactions, and sharding.
- **Choose a database: Firestore or Realtime Database**: https://firebase.google.com/docs/database/rtdb-vs-firestore
  - The official comparison (data model, offline, querying, scaling, pricing).
- **Structure your database**: https://firebase.google.com/docs/database/android/structure-data
  - Flat data, fan-out, and indexes for two-way relationships.
- **Offline capabilities (presence, `.info/connected`, `onDisconnect`, server timestamps)**: https://firebase.google.com/docs/database/android/offline-capabilities
  - The presence system step by step.
- **Build presence in Cloud Firestore**: https://firebase.google.com/docs/firestore/solutions/presence
  - Mirroring RTDB presence into Firestore with Cloud Functions.
- **Understand Realtime Database security rules**: https://firebase.google.com/docs/database/security
  - Cascading rules, `.validate`, `.indexOn`, auth variables, and the rule simulator.
- **Database limits** and **scaling with multiple databases**: https://firebase.google.com/docs/database/usage/limits and https://firebase.google.com/docs/database/usage/sharding
  - Connections, write rates, and how to shard.
- **Database profiler**: https://firebase.google.com/docs/database/usage/profile
  - Finding bandwidth-heavy paths.

### Videos and articles (search by exact title)
- **"The Firebase Database For SQL Developers"** (Firebase YouTube, David East)
  - Modeling relational data in RTDB: denormalization, fan-out, and queries.
- **"Firebase Realtime Database presence"** / **"Building presence in Firebase"** (Firebase blog)
  - The reasoning behind the `onDisconnect` ordering and multi-device patterns.
- **"Best practices: Realtime Database"** (Firebase docs + Firebase Summit talks)
  - Shallow structures, bandwidth control, and listening granularity.

---

## Checklist

- [ ] I can choose between RTDB and Firestore with reasons
- [ ] I built a live queue with transactions and multi-path updates
- [ ] Multi-device presence works across crashes and network loss
- [ ] My RTDB rules are least-privilege and tested
- [ ] I understand RTDB's bandwidth-based costs and limits

## My notes

_Write your 5-line summary here after finishing the file._
