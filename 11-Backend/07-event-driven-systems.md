# Event-Driven Systems: Kafka, Event Sourcing, CQRS and Sagas

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 01, 04 and 06 of this phase, Phase 13 file 01 (system design fundamentals)

## Why it matters

File 06 introduced queues for background jobs. As a system grows (more services, more teams, more
data), **events** become the main way parts of the system talk to each other:
- "AppointmentBooked" triggers a confirmation SMS, updates the doctor's calendar, updates analytics,
  and schedules a reminder, **without** the booking service knowing about any of them.
- Data has to stay consistent across services without distributed transactions.

Event-driven design is a standard topic in senior backend and system design interviews. It's also
easy to over-engineer, so this file covers **when not to use it** as well.

---

## 1. Events, commands and messages

| | Meaning | Example | Who handles it |
|---|---|---|---|
| **Command** | "please do this" (may fail) | `CancelAppointment(id)` | exactly one handler |
| **Event** | "this happened" (a fact, past tense) | `AppointmentCancelled(id, at, by)` | zero or many subscribers |
| **Query** | "tell me" | `GetTodayAppointments(clinicId)` | one handler, no side effects |

**Event design rules:**
- Name in the past tense, using **domain language** (`AppointmentRescheduled`, not `RowUpdated`).
- Include an **event ID**, **type**, **version**, **timestamp**, and the **aggregate ID**
  (`appointmentId`).
- **Thin vs fat events:** thin events carry IDs only (consumers call back for details: more coupling
  and load). Fat events carry the needed data (more stable, but schema changes matter). Many systems
  use "fat enough" events.
- **Privacy:** events are copied everywhere and often kept for a long time. Keep sensitive medical
  data out, or encrypt it. Deleting data from an event log is hard (GDPR right to erasure, Phase 8).

---

## 2. Kafka in depth

**Apache Kafka** is a distributed, durable **log**. Producers append records to **topics**.
Consumers read them at their own pace and remember their position (the **offset**).

```
Topic "appointments" (3 partitions)
  partition 0: [e0][e3][e6]...   ← all events with key "clinic-12" go to the same partition
  partition 1: [e1][e4][e7]...
  partition 2: [e2][e5][e8]...

Consumer group "notifications": each partition is read by ONE consumer in the group → parallelism
Consumer group "analytics":     reads the same events independently, at its own offset
```

- **Partitions** give parallelism and **ordering per key**. Choose the key carefully (for example
  `appointmentId` for per-appointment ordering, `clinicId` for per-clinic ordering). There is **no
  ordering across partitions**.
- **Consumer groups** spread partitions among consumers. More consumers than partitions means some
  stay idle.
- **Retention:** records are kept for a time or size limit (days or forever), not deleted after
  reading. New consumers can replay history. **Log compaction** keeps only the latest record per key
  (good for "current state" topics).
- **Durability:** replication factor 3, `acks=all`, `min.insync.replicas=2` for important data.
- **Delivery semantics:**
  - *at-most-once:* commit the offset before processing (may lose messages),
  - *at-least-once:* process, then commit (may duplicate). **The default choice.**
  - *exactly-once:* idempotent producers + transactions, but only inside Kafka (read-process-write).
    Side effects outside Kafka (sending an SMS, calling Paymob) still need **idempotent consumers**.
- **Schema management:** Avro/Protobuf/JSON Schema with a **schema registry** and compatibility rules
  (backward/forward). Never break consumers with an incompatible change (same idea as API versioning,
  file 01).
- **Alternatives:** RabbitMQ (a classic broker with routing, file 06), cloud services (AWS SNS/SQS,
  Kinesis, Google Pub/Sub), **Redpanda** (Kafka-compatible), NATS. Kafka is powerful but operationally
  heavy. Managed Kafka (Confluent Cloud, AWS MSK) reduces the burden.

```kotlin
// Idempotent consumer (Kotlin + Kafka client, simplified)
fun handle(record: ConsumerRecord<String, AppointmentEvent>) {
    val event = record.value()
    db.transaction {
        if (processedEvents.exists(event.eventId)) return@transaction          // already handled → skip
        when (event) {
            is AppointmentEvent.Booked -> reminders.schedule(event.appointmentId, event.startsAt.minus(1.hours))
            is AppointmentEvent.Cancelled -> reminders.cancel(event.appointmentId)
        }
        processedEvents.insert(event.eventId)                                   // same transaction as the effect
    }
    // commit the offset after the transaction (at-least-once + idempotency = effectively once)
}
```

---

## 3. The transactional outbox (publishing reliably)

**The dual-write problem:** "save to the database, then publish to Kafka". If the app crashes between
the two steps, the database and the events disagree.

```
BEGIN;
  UPDATE appointments SET status = 'cancelled' WHERE id = :id;
  INSERT INTO outbox (id, type, payload, created_at) VALUES (:eventId, 'AppointmentCancelled', :json, now());
COMMIT;
-- a relay publishes outbox rows to Kafka and marks them sent (polling, or CDC with Debezium reading the WAL)
```

- The state change and the event are written **in one database transaction**.
- The relay may publish twice (crash after publishing, before marking), so consumers must be
  **idempotent**.
- **Change Data Capture (CDC)** with **Debezium** reads PostgreSQL's write-ahead log and streams changes
  to Kafka without polling (file 04).
- It's the same idea as the mobile outbox in Phase 14 file 05 and Phase 4 file 07.

---

## 4. Event sourcing

Instead of storing the **current state**, store **every event**, and compute the state by replaying
them.

```
appointment a1:  Booked(09:00) → Rescheduled(10:00) → CheckedIn → Completed
current state = fold(events) → status=Completed, time=10:00
```

**Benefits:** a full audit log (valuable in healthcare: who changed what, when), time travel
("what did the schedule look like yesterday?"), and new read models built by replaying.

**Costs:**
- **Complexity:** event versioning and upcasting old events, snapshots for long streams,
  eventual consistency of read models.
- **Hard to change the past:** fixing bad events, deleting personal data (crypto-shredding: encrypt
  per user and delete the key).
- **Querying** needs projections (read models). You can't just `SELECT` the current state.

**Use it when** the history itself is a business requirement (ledgers, audit-heavy medical records,
complex workflows). **Don't use it** as the default storage for a CRUD app. An append-only **audit
log table** next to normal tables often gives 80% of the benefit.

---

## 5. CQRS (Command Query Responsibility Segregation)

- **Separate the write model** (commands, validation, invariants) **from the read models**
  (denormalized views optimized for queries).
- Read models are updated from events, so they're **eventually consistent**.
- **Example:** writes go to normalized PostgreSQL tables. Events update a "doctor dashboard" table
  (today's count, revenue, next patient) and a search index (Elasticsearch/OpenSearch for doctor
  search).
- CQRS **doesn't require** event sourcing, and a simple version (a read replica or a materialized
  view) is often enough.
- **UX impact:** after a write, the read model may lag. Handle it in the UI: optimistic updates,
  "read your own writes" by reading from the write model right after a change, or returning the new
  state from the command.

---

## 6. Sagas: business transactions across services

With one database, you use a transaction. Across services, you can't (two-phase commit doesn't scale
and isn't supported by most brokers). A **saga** is a sequence of local transactions with
**compensating actions** when a step fails.

```
Booking saga (paid consultation):
  1. Reserve slot           → compensate: release slot
  2. Charge payment (Paymob) → compensate: refund
  3. Confirm booking         → (no compensation; final step)
  4. Send confirmation SMS   → (retry until it works; not compensated)
If step 2 fails → release the slot. If step 3 fails → refund + release.
```

| Style | How | Trade-offs |
|---|---|---|
| **Choreography** | each service reacts to events and emits new ones | no central brain, loose coupling; but the flow is hard to see and debug |
| **Orchestration** | an orchestrator tells each service what to do and tracks state | the flow is explicit and testable; the orchestrator is extra infrastructure |

- **Workflow engines** (Temporal, Camunda, AWS Step Functions) make orchestrated sagas durable:
  retries, timers ("cancel if unpaid after 15 minutes"), and state survive crashes.
- Compensations must be **idempotent**, and some actions can't be undone (an SMS was sent). Design
  for **semantic** compensation ("send a cancellation SMS").

---

## 7. Operating event-driven systems

- **Dead letter queues (DLQ):** messages that keep failing go to a DLQ with the error, so they don't
  block the partition. Monitor the DLQ and have a replay tool.
- **Poison messages and retries:** retry with backoff, then DLQ. Don't retry forever in the main
  topic (it blocks ordering for that partition).
- **Consumer lag** (how far behind consumers are) is the key metric. Alert on it (Phase 12 file 04).
- **Tracing:** propagate trace context (W3C `traceparent`) in message headers so one request can be
  followed across services (OpenTelemetry).
- **Testing:** contract tests for event schemas, Testcontainers with real Kafka for integration
  tests, and replay tests for projections.
- **Event storming** (a workshop technique) helps teams discover domain events and boundaries before
  writing code.

---

## 8. When NOT to go event-driven

- A **modular monolith** with one PostgreSQL database and a simple job queue (file 06) is the right
  choice for most small teams, MedicaLab included.
- Events add eventual consistency, harder debugging, schema governance and operations work.
- **Start with:** an outbox table + a job queue inside the monolith. Introduce Kafka when you have
  several consumers, independent teams, high throughput, or a real need for replay.

---

## Pitfalls

- Dual writes without an outbox (lost or phantom events).
- Non-idempotent consumers with at-least-once delivery (double SMS, double refunds).
- A bad partition key (hot partitions, or broken ordering).
- Breaking event schema changes without a registry or versioning.
- Event sourcing a simple CRUD domain.
- Sensitive medical data in long-lived event logs.
- Ignoring consumer lag and DLQs until users notice.
- Microservices + Kafka for a 3-person team.

---

## Interview questions

1. What's the difference between commands and events?
2. How do Kafka partitions, keys and consumer groups work? How is ordering guaranteed?
3. Explain at-least-once vs exactly-once delivery. How do you get "effectively once" side effects?
4. What is the transactional outbox, and what problem does it solve?
5. When is event sourcing worth it, and what are its costs?
6. What is CQRS, and how do you handle eventual consistency in the UI?
7. Choreography vs orchestration sagas: trade-offs? Design a booking + payment saga.
8. When would you NOT use Kafka?

---

## Exercises

1. **Outbox.** Add an outbox table to the MedicaLab Ktor backend. Write `AppointmentCancelled` in the
   same transaction as the update, and a relay that publishes to a queue or Kafka (Testcontainers).
2. **Idempotent consumer.** Build a reminder consumer that handles duplicate events correctly. Prove
   it with a test that delivers the same event twice.
3. **Read model.** Build a "doctor dashboard" projection updated from events. Rebuild it from scratch
   by replaying all events.
4. **Saga.** Design (and optionally build with Temporal) the paid booking saga with compensations and
   a 15-minute payment timeout.
5. **Event storming.** Run a solo event-storming session for the MedicaProf booking domain and list
   the domain events, commands and aggregates.

---

## Resources (with what you'll learn there)

### Official documentation
- **Apache Kafka documentation (Introduction, Design, Semantics)**: https://kafka.apache.org/documentation/
  - Topics, partitions, consumer groups, replication, delivery semantics and transactions.
- **Confluent Developer courses**: https://developer.confluent.io/courses/
  - Free courses on Kafka fundamentals, event sourcing, schema registry and stream processing.
- **Debezium documentation (Outbox Event Router)**: https://debezium.io/documentation/
  - CDC from PostgreSQL to Kafka and the outbox pattern.
- **Temporal documentation**: https://docs.temporal.io/
  - Durable workflows, sagas, timers and retries.
- **microservices.io patterns** (Chris Richardson): https://microservices.io/patterns/
  - Saga, transactional outbox, CQRS, event sourcing and API composition explained with diagrams.

### Books and articles (search by exact title)
- **"Designing Data-Intensive Applications"** (Martin Kleppmann), chapters 11 (Stream Processing) and 12
  - Logs, event streams, CDC and the deep theory behind them. (2nd edition is in progress/published; either works.)
- **"Kafka: The Definitive Guide"** (O'Reilly)
  - Kafka internals, configuration and operations.
- **"What do you mean by 'Event-Driven'?"** (Martin Fowler)
  - Four different meanings: event notification, event-carried state transfer, event sourcing, CQRS.
- **"CQRS"** and **"Event Sourcing"** (Martin Fowler, bliki)
  - Short definitions with clear warnings about when not to use them.
- **"Introducing EventStorming"** (Alberto Brandolini)
  - The workshop technique for discovering domain events.
- **"Microservices Patterns"** (Chris Richardson, book)
  - Sagas, outbox and data management across services in depth.

---

## Checklist

- [ ] I can design events (naming, IDs, versions, privacy) and tell them apart from commands
- [ ] I understand Kafka partitions, keys, consumer groups, retention and delivery semantics
- [ ] I publish events reliably with an outbox and write idempotent consumers
- [ ] I know when event sourcing and CQRS are worth their cost
- [ ] I can design a saga with compensations, choosing choreography or orchestration
- [ ] I can operate event systems (DLQ, lag, tracing) and know when not to use them

## My notes

_Write your 5-line summary here after finishing the file._
