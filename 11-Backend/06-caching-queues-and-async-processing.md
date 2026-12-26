# Caching, Message Queues and Async Processing

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 01–05, Phase 10 file 06

## Why it matters

A request should do the minimum work needed to answer the user. Everything else goes elsewhere:
- **Repeated work → cache it.**
- **Slow or unreliable work → do it asynchronously** (sending reminders, notifying doctors,
  generating PDFs, calling SMS providers).

These patterns make MedicaLab fast and resilient. They also introduce the classic distributed
systems problems:
- stale caches,
- duplicate messages,
- lost events.

---

## 1. Caching layers

```
App memory/disk cache (OkHttp, Room)  →  CDN edge cache  →  API gateway / reverse proxy cache
   →  application in-process cache (Caffeine)  →  distributed cache (Redis)  →  database (buffer cache)
```

| Layer | What to cache | Invalidation |
|---|---|---|
| HTTP client (app) | GET responses with `Cache-Control` / `ETag` | headers (Phase 5, file 04) |
| CDN | images, static config, public lists (specialties) | TTL, purge API, versioned URLs (`photo_v3.jpg`) |
| In-process (Caffeine) | tiny, hot, rarely changing data (feature config) | TTL, size limit. **Each instance has its own copy** (they can disagree) |
| **Redis** | shared across instances: doctor profiles, search results, sessions, rate limits | TTL + explicit delete on change |

### Cache patterns
- **Cache-aside (lazy loading)**, the most common:

```kotlin
suspend fun doctor(id: UUID): DoctorDto {
    val key = "doctor:v1:$id"                                  // version the key schema
    redis.get(key)?.let { return json.decodeFromString(it) }   // hit
    val fresh = repo.find(id)?.toDto() ?: throw NotFoundException()
    redis.setex(key, 600 + Random.nextInt(60), json.encodeToString(fresh))   // TTL + jitter (avoid synchronized expiry)
    return fresh
}

suspend fun updateDoctor(id: UUID, cmd: UpdateDoctor) {
    repo.update(id, cmd)                // 1) write DB
    redis.del("doctor:v1:$id")          // 2) DELETE cache (don't SET — avoids racing stale writes)
    redis.del(searchKeysFor(id))        //    and dependent keys (or version-bump a namespace)
}
```

- **Read-through:** the cache library loads on a miss (same idea, inside the cache).
- **Write-through:** write to the cache and DB together on every write (fresh reads, slower
  writes).
- **Write-behind (write-back):** write to the cache, then flush to the DB asynchronously. It's
  fast, but data can be lost on a crash. Rare for important data.
- **Refresh-ahead:** refresh hot keys before they expire.

### Invalidation ("one of the two hard things")
- **TTL** is the safety net. Every key expires eventually, which bounds staleness.
- **Explicit invalidation on writes:** delete affected keys. For search results with many keys,
  use **namespace versioning**: include `searchVersion` in keys (`search:v{n}:…`) and increment
  `n` on any doctor change, so old keys die by TTL.
- **Event-driven invalidation:** publish `DoctorUpdated`, and consumers delete keys (multi-service).
- **Race:** a reader misses → reads the old DB value → (a writer updates the DB + deletes the
  cache) → the reader writes the **stale** value into the cache. Mitigations:
  - short TTLs,
  - delete after commit,
  - a delayed second delete,
  - versioned values (compare-and-set).

### Failure modes
- **Cache stampede / thundering herd:** a hot key expires, and 1000 requests hit the DB at once.
  Fixes:
  - **request coalescing** (single-flight: one loader per key, others wait),
  - **probabilistic early refresh**,
  - a lock key in Redis (`SET lock NX PX`).
- **Cache penetration:** repeated requests for **non-existent** IDs bypass the cache. Cache
  negative results briefly, or use a Bloom filter.
- **Cache avalanche:** many keys expire together. Add TTL jitter.
- **Redis down:** the app should **degrade to the DB** (with timeouts and circuit breakers), not
  fail.
- **What not to cache:** per-user medical data in shared caches without strict key scoping and
  short TTLs. Authorization decisions with stale permissions.

### Redis essentials
- In-memory data structures:
  - strings,
  - hashes,
  - lists,
  - sets,
  - **sorted sets** (leaderboards, time-ordered queues),
  - streams,
  - HyperLogLog.
- Atomic commands, Lua scripts, pub/sub, TTLs, persistence (RDB/AOF), and replication or cluster
  mode.
- Kotlin clients: **Lettuce** (async/reactive, supports coroutines via `lettuce-core` +
  `kotlinx-coroutines-reactive`), Jedis, or the Spring Data Redis abstraction.
- **License note:** Redis changed its license in 2024 (and added AGPL as an option in 2025).
  **Valkey** (the Linux Foundation fork) is a drop-in alternative used by many clouds.

---

## 2. Message queues and streams

### Why queues?
- **Decouple** the request from slow work (a booking returns in 50 ms, and the reminder email is
  sent later).
- **Absorb spikes** (a buffer) and **retry** failures (an SMS provider being down shouldn't fail
  the booking).
- **Fan-out** events to many consumers (analytics, notifications, search indexing).

### Queues vs logs/streams
| | Message queue (RabbitMQ, SQS, Cloud Tasks, Pub/Sub push) | Log / stream (Kafka, Kinesis, Redis Streams, Pub/Sub, Pulsar) |
|---|---|---|
| Model | messages are **consumed and removed** (acked) | an **append-only log**. Consumers track **offsets**, and messages are retained (days or forever) |
| Consumers | competing consumers share the work | **consumer groups**. Each group reads all messages. Replay is possible |
| Ordering | per queue (best effort; SQS FIFO for strict) | **per partition** (choose the key: `appointmentId` keeps one appointment's events ordered) |
| Routing | rich (RabbitMQ exchanges: direct, topic, fanout) | topics + partitions |
| Good for | task distribution: send this email, resize this image | event streaming, event sourcing, analytics pipelines, high throughput |
| Ops | simpler | Kafka is heavyweight (managed: Confluent, MSK, Redpanda) |

**For MedicaLab at a small scale:**
- **GCP Cloud Tasks / Pub/Sub** or **AWS SQS/SNS** (managed, nothing to run),
- or a **Postgres-backed job queue** (`FOR UPDATE SKIP LOCKED`; libraries: JobRunr, db-scheduler,
  Quartz with JDBC) to avoid new infrastructure,
- Kafka only when event-streaming needs justify it.

### Delivery semantics
- **At-most-once:** fire and forget. Messages may be lost.
- **At-least-once:** retried until acked. **Duplicates are possible.** This is the practical
  default.
- **Exactly-once:** impossible end to end in general. Approximate it with **at-least-once +
  idempotent consumers** (Kafka's transactions give exactly-once **within Kafka**).

### Idempotent consumers

```kotlin
suspend fun handle(msg: ReminderDue) {
    // processed_messages(message_id PRIMARY KEY, processed_at)
    db.tx {
        val firstTime = processedMessages.insertIfAbsent(msg.messageId)      // INSERT … ON CONFLICT DO NOTHING → rows affected
        if (!firstTime) return@tx                                            // duplicate → skip
        reminders.markSent(msg.appointmentId, msg.kind)
    }
    // The side effect (sending SMS/push) outside the DB: make it idempotent too —
    // provider idempotency keys, or a "sent" state check before sending; accept rare duplicate for push
}
```

### Retries, backoff and dead-letter queues
- Retry with **exponential backoff + jitter**, and cap the attempts (for example 5).
- After the max attempts, move the message to a **dead-letter queue (DLQ)**. Alert on it, inspect,
  fix, and **redrive**.
- **Poison messages** (always failing because of bad data) must not block the queue. A DLQ handles
  them.
- **Visibility timeout** (SQS) / ack deadlines: if a consumer crashes mid-processing, the message
  becomes visible again (hence duplicates and idempotency).

---

## 3. Background jobs and schedulers

| Need | Approach |
|---|---|
| "Send a reminder 24 h and 2 h before each appointment" | **delayed jobs** created at booking (Cloud Tasks with a schedule time, a DB jobs table with `run_at`, SQS delay up to 15 min + a scheduler), cancelled or rescheduled on changes |
| "Every night at 02:00 Cairo time, mark no-shows" | **cron** (Cloud Scheduler → HTTP endpoint, a Kubernetes CronJob, db-scheduler recurring tasks). **Single execution** across instances: use a distributed lock or the platform scheduler |
| "Generate a monthly PDF report on request" | enqueue a job → return `202 Accepted` + a job ID → the client polls `GET /jobs/{id}` or receives a push when done |
| "Reindex search when a doctor changes" | event-driven consumer |

```sql
-- Minimal Postgres job queue
CREATE TABLE jobs (
  id         BIGSERIAL PRIMARY KEY,
  kind       TEXT NOT NULL,
  payload    JSONB NOT NULL,
  run_at     TIMESTAMPTZ NOT NULL DEFAULT now(),
  attempts   INT NOT NULL DEFAULT 0,
  locked_at  TIMESTAMPTZ,
  last_error TEXT
);
CREATE INDEX ON jobs (run_at) WHERE locked_at IS NULL;

-- Worker: claim a batch without blocking other workers
UPDATE jobs SET locked_at = now(), attempts = attempts + 1
WHERE id IN (SELECT id FROM jobs WHERE locked_at IS NULL AND run_at <= now()
             ORDER BY run_at LIMIT 10 FOR UPDATE SKIP LOCKED)
RETURNING *;
-- On success: DELETE; on failure: SET locked_at = NULL, run_at = now() + backoff(attempts), last_error = …
-- Reaper: unlock jobs locked > 10 min ago (crashed worker)
```

**Reminder correctness:**
- Store reminder times as instants computed in the **clinic's zone** (file 04).
- On reschedule, **cancel the old jobs** (or check the appointment state when the job runs:
  "is this appointment still booked at this time?"). Checking at execution time is simpler and
  more robust.

---

## 4. The transactional outbox pattern

**Problem (the dual write):** booking must (1) insert the appointment into the DB **and** (2)
publish `AppointmentBooked` to the queue.
- Publish first, then the DB fails → a phantom event.
- DB first, then the publish fails → the event is lost (the doctor is never notified).
- **There's no distributed transaction between Postgres and the queue.**

**Solution:** write the event to an **outbox table in the same DB transaction**, and have a relay
publish it.

```sql
CREATE TABLE outbox (
  id           UUID PRIMARY KEY,
  aggregate    TEXT NOT NULL,            -- 'appointment'
  aggregate_id UUID NOT NULL,
  type         TEXT NOT NULL,            -- 'AppointmentBooked'
  payload      JSONB NOT NULL,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  published_at TIMESTAMPTZ
);
CREATE INDEX ON outbox (created_at) WHERE published_at IS NULL;
```

```kotlin
suspend fun book(cmd: BookCommand): Appointment = db.tx {
    val appt = appointments.insert(cmd)                                   // fails on overlap → 409
    outbox.insert(OutboxEvent(
        id = UUID.randomUUID(), aggregate = "appointment", aggregateId = appt.id,
        type = "AppointmentBooked", payload = json.encodeToJsonElement(AppointmentBooked(appt.id, appt.doctorId, appt.patientId, appt.startsAt)),
    ))
    appt                                                                  // both committed atomically, or neither
}

// Relay (a background coroutine / separate worker)
suspend fun relayLoop() = while (currentCoroutineContext().isActive) {
    val batch = db.tx { outbox.claimUnpublished(limit = 100) }            // FOR UPDATE SKIP LOCKED
    for (e in batch) {
        publisher.publish(topic = e.type, key = e.aggregateId.toString(), messageId = e.id.toString(), body = e.payload)
        db.tx { outbox.markPublished(e.id) }                              // crash between publish and mark → re-publish → duplicate
    }                                                                     // → consumers MUST be idempotent (dedupe by messageId)
    if (batch.isEmpty()) delay(500)
}
```

- **Polling publisher** (above) is simple and fine for moderate volume.
- **Change Data Capture (CDC)** reads the Postgres WAL with **Debezium** and streams outbox rows to
  Kafka with low latency and no polling.
- It mirrors your **mobile offline outbox** (Phase 4, file 07): the same idea on both ends.
- **Inbox pattern** on the consumer side: store processed message IDs (the idempotent consumer
  above).

---

## 5. Sending push notifications at scale (FCM/APNs)

### Architecture

```
Booking service ─(outbox)→ "AppointmentBooked" ─► Notification service (consumer)
   ├─ looks up recipient's devices: device_tokens(user_id, token, platform, app_version, locale, updated_at)
   ├─ checks preferences/quiet hours, localizes title/body (ar/en/fr) — or sends a data message for app-side localization
   ├─ sends via FCM HTTP v1 API (Android + iOS via APNs bridge), with concurrency limits
   └─ handles responses: UNREGISTERED/INVALID_ARGUMENT → delete token; 429/5xx → retry with backoff
```

### FCM HTTP v1 essentials
- Authenticate with a **service account** → OAuth2 access token (the Firebase Admin SDK handles
  it). The legacy server-key API was **shut down in 2024**.
- Targeting:
  - **one token per request** (no multicast in v1: send concurrently; the Admin SDK `sendEach`
    helps),
  - **topics** (`/topics/clinic_123_announcements`),
  - conditions.
- **Notification vs data messages:**
  - notification messages are shown by the system when the app is in the background,
  - data messages are always delivered to `onMessageReceived` (subject to background limits).
  - **Don't put medical details in pushes** (lock-screen privacy): "You have an appointment
    update" + an ID, and the app fetches the details after authentication (Phase 8, file 04).
- **Priority:** `high` only for user-visible, time-sensitive messages (Android may deprioritize
  apps that abuse high priority without showing notifications).
- **TTL / collapse keys:** a reminder that's useless after the appointment gets
  `ttl = until start`. Collapse "queue position" updates so only the latest one shows.
- **Token lifecycle:**
  - tokens change (reinstall, restore, `onNewToken`),
  - the app uploads its token on change and periodically (monthly),
  - the server deletes tokens on `UNREGISTERED` errors and prunes stale ones (no update in
    ~2 months: Firebase's recommendation).
- **Scale:**
  - batch and parallelize with rate limits,
  - use queues per priority,
  - make it idempotent per (event, device) to avoid double notifications on retries,
  - measure delivery (FCM delivery data in the console, BigQuery export) and open rates.
- **APNs directly** (if not using FCM for iOS): token-based auth (a .p8 key, JWT), HTTP/2, the
  `apns-push-type` and `apns-priority` headers, and sandbox vs production endpoints.

---

## Pitfalls

1. Caching without TTLs. SET-ing caches on update (racy) instead of deleting.
2. No stampede protection on hot keys. No negative caching for missing IDs.
3. Shared caches holding per-user medical data without strict scoping.
4. Publishing events outside the DB transaction (dual writes).
5. Non-idempotent consumers under at-least-once delivery.
6. No DLQ or alerting. Poison messages blocking the queue.
7. Cron jobs running on every instance at once.
8. Network calls inside DB transactions.
9. Medical details in push payloads. Never pruning invalid tokens.

---

## Interview questions

1. Explain cache-aside. Why delete instead of update the cache on writes?
2. What's a cache stampede and how do you prevent it?
3. Queue vs log (RabbitMQ/SQS vs Kafka): when do you use each?
4. At-least-once vs exactly-once: how do you build reliable processing?
5. What's the dual-write problem, and how does the outbox pattern solve it?
6. How do you schedule appointment reminders that survive reschedules and restarts?
7. How would you send 1 million push notifications reliably?
8. Why must the notification payload avoid medical details?

---

## Exercises

1. **Redis caching.** Add cache-aside for `GET /v1/doctors/{id}` and doctor search (namespace
   versioning), with invalidation on doctor updates, TTL jitter, and single-flight loading.
   Load-test (k6) the hit ratio and latency with and without the cache.
2. **Reminder queue.** On booking, enqueue reminders at T-24h and T-2h (a Postgres job queue or
   Cloud Tasks). The worker checks the appointment state at run time, sends a push via FCM (or a
   fake), and is idempotent. Test reschedule, cancel, worker crash, and duplicate delivery.
3. **Outbox.** Implement the outbox for `AppointmentBooked` with a polling relay. Kill the relay
   between publish and mark, then show the consumer deduplicates.
4. **Token hygiene.** Implement device token registration, `onNewToken` upload in the app,
   deletion on `UNREGISTERED`, and a monthly stale-token prune job.

---

## Resources (with what you'll learn there)

### Official documentation
- **Redis docs**: https://redis.io/docs/latest/ and **Valkey**: https://valkey.io/
  - Data types, expiration, transactions and Lua, persistence, and client-side caching; the
    open-source fork.
- **Lettuce reference**: https://redis.github.io/lettuce/
  - Async/reactive Redis client for the JVM, including Kotlin coroutines support.
- **AWS: Caching best practices**: https://aws.amazon.com/caching/best-practices/
  - Lazy loading vs write-through, TTLs, and the thundering herd.
- **RabbitMQ tutorials**: https://www.rabbitmq.com/tutorials and **Apache Kafka docs**: https://kafka.apache.org/documentation/
  - Exchanges, queues, acks, and DLX; topics, partitions, consumer groups, delivery semantics.
- **Google Cloud Tasks**: https://cloud.google.com/tasks/docs and **Pub/Sub**: https://cloud.google.com/pubsub/docs
  - Scheduled HTTP tasks with retries; push/pull topics, ordering keys, and dead-lettering.
- **FCM: Send messages (HTTP v1)**: https://firebase.google.com/docs/cloud-messaging/send-message and **Best practices for FCM registration token management**: https://firebase.google.com/docs/cloud-messaging/manage-tokens
  - v1 API, the Admin SDK, priorities, TTL and collapse keys; token freshness and pruning.
- **Debezium outbox event router**: https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html
  - CDC-based outbox publishing from Postgres to Kafka.

### Books
- **Designing Data-Intensive Applications, 2nd ed.** (Kleppmann, Riccomini)
  - Chapters on stream processing, logs vs queues, exactly-once, and derived data (caches and
    indexes as derived views).
- **Enterprise Integration Patterns** (Gregor Hohpe, Bobby Woolf) / https://www.enterpriseintegrationpatterns.com/
  - The vocabulary of messaging: channels, routers, dead letter channels, idempotent receivers,
    and the competing consumers pattern.
- **Microservices Patterns, 2nd ed.** (Chris Richardson) / https://microservices.io/patterns/
  - The transactional outbox, sagas, idempotent consumers, and CQRS, with clear diagrams.

### Articles (search by exact title)
- **"Scaling Memcache at Facebook"** (NSDI 2013 paper)
  - Leases to prevent stale sets and thundering herds, and invalidation at massive scale.
- **"Optimal Probabilistic Cache Stampede Prevention"**, Vattani, Chierichetti, Lowenstein (VLDB 2015)
  - The "XFetch" early-recompute algorithm in a few lines.
- **"Pattern: Transactional outbox"**, Chris Richardson (microservices.io)
  - The canonical description, with polling-publisher and log-tailing variants.
- **"You Cannot Have Exactly-Once Delivery"**, Tyler Treat (Brave New Geek blog)
  - Why exactly-once delivery is impossible, and what systems really provide.
- **"The Log: What every software engineer should know about real-time data's unifying abstraction"**, Jay Kreps (LinkedIn Engineering, 2013)
  - Why logs are the backbone of data systems. Kafka's design rationale.
- **"How we built a highly reliable notification system"** (search engineering blogs: Slack,
  Uber, Airbnb notification platforms)
  - Real notification architectures: preferences, fan-out, rate limits, and deduplication.

---

## Checklist

- [ ] I implemented cache-aside with invalidation and stampede protection
- [ ] I can compare queues and logs and choose for a use case
- [ ] My consumers are idempotent and failures go to a DLQ
- [ ] I implemented the outbox pattern
- [ ] I can design reliable push notification delivery

## My notes

_Write your 5-line summary here after finishing the file._
