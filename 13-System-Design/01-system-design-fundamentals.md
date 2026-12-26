# System Design Fundamentals

> **Status:** ✅ Written in full · **Time:** ~8 hours · **Prerequisites:** Phases 10–12

## Why it matters

System design is how senior engineers turn vague requirements into architectures that scale,
survive failures, and fit a budget. It's also **the interview round that most decides seniority
level**. Coding rounds show you can program. Design rounds show you can **make trade-offs**. This
file gives you the framework, the numbers, and the building blocks. File 02 applies them to mobile
clients, and file 03 to full case studies.

---

## 1. The interview framework (45–60 minutes)

| Step | Time | What you do |
|---|---|---|
| **1. Requirements** | 5–8 min | **Functional** (what the system does: the 3–5 core features) and **non-functional** (scale, latency, availability, consistency, durability, security, cost). Ask questions and state assumptions. Agree on what's **out of scope** |
| **2. Estimates** | 3–5 min | users → QPS (average and peak), storage per year, bandwidth, cache size. Only to inform decisions |
| **3. API** | 5 min | the key endpoints or events (REST/gRPC/WebSocket) with request and response shapes |
| **4. Data model** | 5 min | entities, relationships, access patterns → choice of storage (SQL/NoSQL), keys, indexes |
| **5. High-level design** | 10 min | boxes and arrows: clients, LB, services, DB, cache, queue, CDN, blob storage. Walk through the main flows end to end |
| **6. Deep dives** | 10–15 min | the 2–3 hardest parts (often the interviewer picks): scaling a hot path, consistency, a specific algorithm |
| **7. Trade-offs and wrap-up** | 3–5 min | bottlenecks, failure modes, what you'd do with 10× scale, monitoring, alternatives you rejected and why |

**Behaviors that score well:**
- **Drive the conversation** (don't wait to be led), but check in ("Should I go deeper on X or
  move on?").
- **Start simple**, then evolve ("a single Postgres handles this until about N writes/s; beyond
  that, shard by…").
- **Justify every choice** with requirements and numbers. Name the trade-off you're accepting.
- Talk about **failure**: what happens when X is down?
- Avoid name-dropping technologies without reasons ("Kafka because it's popular").

---

## 2. Back-of-the-envelope estimation

### Numbers to know
| Quantity | Value |
|---|---|
| Seconds per day | **~86,400 ≈ 10⁵** (use 100k for quick math) |
| Seconds per month | ~2.6 M |
| 1 M requests/day | **≈ 12 req/s** average |
| Peak factor | 2–10× the average (appointment booking peaks in the mornings) |
| L1 cache / RAM reference | ~1 ns / ~100 ns |
| SSD random read | ~16–100 µs |
| Round trip within a datacenter | ~0.5 ms |
| Round trip within a region / across continents | ~1–5 ms / ~100–150 ms |
| Read 1 MB sequentially from RAM / SSD / network (1 Gbps) | ~5 µs / ~50 µs–1 ms / ~10 ms |
| A single Postgres on good hardware | thousands to tens of thousands of simple queries/s, ~1–5k writes/s comfortably (it depends heavily) |
| A single Redis | ~100k ops/s |
| A single stateless app instance | hundreds to thousands of req/s (it depends on work per request) |

Powers of two: 2¹⁰ ≈ 1 thousand (KB), 2²⁰ ≈ 1 million (MB), 2³⁰ ≈ 1 billion (GB), 2⁴⁰ ≈ 1
trillion (TB).

### A worked example: MedicaLab at 1M users
**Assumptions:**
- 1M registered users, **20% monthly active** → 200k MAU, about 50k DAU.
- Each DAU opens the app about 2 times per day and does about 15 API calls per session → **1.5M
  requests/day**.
- About 1 booking per user per 2 months → 1M / 60 days ≈ **17k bookings/day**.
- 3,000 doctors. Each checks their schedule about 20 times per day → 60k requests/day.

**QPS:**
- Average: 1.56M / 86,400 ≈ **18 req/s**.
- Peak (×10 in morning hours): **≈ 200 req/s**.
- Booking writes: 17k / 86,400 ≈ 0.2/s, peaking at maybe **5/s**.

→ **A single well-indexed Postgres + 2–3 app instances handle this easily.** No sharding needed.
Design for reliability, not for scale.

**Storage per year:**
- Appointments: 17k/day × 365 ≈ 6.2M rows/year × ~500 bytes (with indexes ×2) ≈ **6 GB/year**.
- Audit log: about 10 reads logged per user-day × 50k = 500k/day × 200 bytes ≈ **36 GB/year**.
  That's the bigger table: partition it by month, and archive to cold storage.
- Doctor photos: 3,000 × 3 sizes × 200 KB ≈ 2 GB (object storage + CDN).
- Medical documents uploaded by patients: 10% of DAU upload 1 file per month × 2 MB → 50k × 0.1 ×
  12 × 2 MB ≈ **120 GB/year** in object storage.

**Bandwidth:**
- 200 req/s peak × ~5 KB average JSON ≈ **1 MB/s** for the API. Images are served by the CDN.

**Conclusion to state in an interview:** "Read-heavy, modest scale. Optimize for correctness of
bookings, availability, and privacy. A single primary DB with a replica for reads and failover.
Cache doctor search. Object storage + CDN for files. Revisit sharding at about 100× this
traffic."

---

## 3. Scaling

### Vertical vs horizontal
| | Vertical (scale up) | Horizontal (scale out) |
|---|---|---|
| How | bigger machine (CPU/RAM) | more machines behind a load balancer |
| Pros | simple, no code change, strong consistency stays easy | near-unlimited, fault tolerant (no single machine) |
| Cons | hard ceiling, single point of failure, downtime to resize | needs **stateless** services, distributed data problems |
| Typical | databases first (scale up the DB as long as possible) | app servers |

### Stateless services
- No session or user state in memory. Use tokens (JWT), a shared cache (Redis), or the DB.
  Uploaded files go to **object storage** (GCS/S3), not local disk.
- Then any instance can serve any request, and autoscaling, rolling deploys, and instance failures
  are non-events.

### Load balancing
- **L4 vs L7** (Phase 10, file 05).
- **Algorithms:**
  - round robin,
  - least connections,
  - least response time,
  - **consistent hashing** (route the same key to the same server: caches, WebSocket affinity).
- **Health checks** remove bad instances.
- **Sticky sessions** are a smell for stateless APIs, though sometimes needed for WebSockets.
- **Global load balancing / GeoDNS:** route users to the nearest region.

### Content Delivery Networks
Offload static assets and cacheable API responses to the edge (Phase 10, file 05). For media-heavy
apps, the CDN serves the majority of bytes.

---

## 4. Data at scale

### Replication
- **Leader–follower (primary–replica):**
  - writes go to the leader, and reads can go to followers,
  - **async replication** means replication lag → stale reads,
  - **sync** means durability at a latency cost,
  - failover promotes a follower (beware split brain: use consensus or fencing).
- **Multi-leader:** writes in multiple regions → **conflicts** to resolve (LWW, CRDTs). Used for
  multi-region writes and offline clients (your phone is a "leader" when offline!).
- **Leaderless (Dynamo-style):** write to N replicas, succeed with W acknowledgments, read from R.
  If **R + W > N**, reads overlap the latest writes (quorums). Used by Cassandra and DynamoDB.

### Partitioning (sharding)
Split data across nodes when one node can't handle the writes or size.
- **Range partitioning** (by date, by ID range): efficient range scans, but risks **hot spots**
  (all of today's writes hit one shard).
- **Hash partitioning** (`hash(key) % N` → reshuffles everything when N changes). **Consistent
  hashing** (a ring with virtual nodes) moves only about 1/N of the keys when nodes change.
- **Choosing the shard key:**
  - it must match the access patterns (all of a doctor's appointments on one shard: key =
    `doctor_id`),
  - spread load evenly,
  - avoid cross-shard transactions for common operations.
- **Costs:**
  - cross-shard queries and joins become scatter-gather,
  - global uniqueness and transactions get harder,
  - rebalancing.
  - **Postpone sharding**: use vertical scaling, read replicas, caching, and partitioned tables
    (Postgres native partitioning for audit logs) first. Citus or managed distributed SQL
    (Spanner, CockroachDB, AlloyDB) exist when you truly need it.

### Consistency models (Phase 10, file 06)
- Strong (linearizable) vs eventual. Session guarantees (read-your-writes) matter for UX.
- CAP/PACELC: choose per feature. **Bookings need strong consistency** (no double booking).
  **Doctor ratings and search results can be eventually consistent.**

### Caching strategies (Phase 11, file 06)
Cache-aside, write-through, TTL + invalidation, CDN. Watch for stampedes. **Cache only what you
can afford to serve stale.**

### Choosing storage
| Data | Store |
|---|---|
| Core transactional data (users, appointments, payments) | relational (Postgres) |
| Files, images, documents | object storage (GCS/S3) + CDN, with metadata in the DB |
| Cache, sessions, rate limits, leaderboards | Redis/Valkey |
| Full-text and geo search | Postgres FTS/PostGIS → Elasticsearch/OpenSearch/Meilisearch at scale |
| Events, analytics | queues/streams → a data warehouse (BigQuery, Snowflake) |
| Huge write volume with simple access (chat messages at WhatsApp scale, IoT) | wide-column (Cassandra/Scylla/Bigtable) |
| Relationship-heavy queries | graph DB, or relational with recursive CTEs |

---

## 5. Reliability patterns

### Redundancy
- No single points of failure: multiple instances across **zones**, replicated databases, and
  multi-region for the highest tiers.
- **Availability math:**
  - 99.9% = 43 min of downtime per month, 99.99% = 4.3 min.
  - Serial dependencies **multiply**: three services at 99.9% each → 99.7%.
  - Parallel redundancy improves availability: 1 − (1 − 0.99)² = 99.99%.

### Timeouts, retries and backoff
- **Every network call needs a timeout** (connect + read + overall). Without one, a slow
  dependency exhausts your threads and pools, causing cascading failure.
- **Retry only idempotent operations** (or use idempotency keys), with **exponential backoff +
  jitter** and a max-attempts cap.
- **Retry budgets:** limit retries to about 10% of traffic, so retries don't amplify an outage
  (retry storms).
- **Deadline propagation:** if the client gives up after 2 s, downstream calls shouldn't keep
  working for 10 s (gRPC deadlines, passing remaining time in headers).

### Circuit breakers

```
CLOSED (normal) ──(failure rate > 50% over 20 calls)──► OPEN (fail fast, no calls for 30s)
     ▲                                                     │
     └──(trial calls succeed)── HALF-OPEN (allow a few) ◄──┘
```

When the SMS provider is down, stop calling it for a while: fail fast, fall back (queue for later,
show "we'll text you shortly"), and protect your threads. Libraries: Resilience4j (JVM), or
built-in in service meshes (Envoy/Istio).

### Bulkheads, load shedding and backpressure
- **Bulkheads:** separate thread pools or connection pools per dependency, so a slow report
  generator can't starve booking.
- **Load shedding:** when overloaded, reject low-priority work early (503 + `Retry-After`) to keep
  critical paths alive.
- **Rate limiting** per client (Phase 11, file 01).
- **Backpressure:** bounded queues and consumers that pull at their own pace (the same idea as
  Flow backpressure in Kotlin).

### Graceful degradation
If search (OpenSearch) is down, fall back to a simple DB query. If recommendations fail, hide that
section. **Core flows keep working** (booking, viewing appointments).

### Idempotency
Retries and at-least-once delivery mean duplicates. Use idempotency keys and idempotent consumers
(Phase 11, files 01 and 06).

---

## 6. Asynchronous and event-driven design

- **Queues** decouple producers from consumers, smooth spikes, and enable retries (Phase 11,
  file 06).
- **Event-driven architecture:** services publish facts (`AppointmentBooked`), and others react
  (notifications, analytics, search indexing, billing) without the booking service knowing about
  them. Loose coupling, but the flow is **harder to trace** (hence tracing and correlation IDs).
- **Choreography vs orchestration:**
  - choreography means services react to each other's events (decentralized, can become
    spaghetti),
  - orchestration means a coordinator (a workflow engine: Temporal, Cloud Workflows, AWS Step
    Functions) drives the steps explicitly.
- **Sagas** for multi-step business transactions across services without distributed
  transactions:
  - each step has a **compensating action**,
  - for example, book slot → charge payment → (payment fails) → compensate: release the slot and
    notify the user.
- **Eventual consistency in the UX:**
  - show "Booking confirmed, sending confirmation SMS…",
  - make reads tolerate lag (read-your-writes from the primary for the user's own data),
  - design idempotent, order-tolerant consumers (events can arrive out of order: use version
    numbers or timestamps).
- **CQRS:** separate write models (normalized, transactional) from read models (denormalized,
  optimized for queries, updated from events). Useful for complex read patterns (doctor search
  documents built from many tables).
- **Event sourcing:** store the sequence of events as the source of truth and derive the current
  state. It gives a perfect audit trail, but it's complex. Use it sparingly.

---

## Pitfalls (in interviews and in real life)

1. Jumping to boxes before clarifying requirements and scale.
2. Over-engineering (sharding, Kafka, microservices) for 20 req/s.
3. No numbers, or numbers that never inform a decision.
4. Ignoring failure modes, timeouts and retries.
5. Single points of failure hidden in the design (one Redis, one region, one cron host).
6. Eventual consistency where correctness requires strong consistency (bookings, payments).
7. Unbounded queues and retries that amplify outages.
8. Forgetting security, privacy, observability and cost.

---

## Interview questions

1. Walk me through how you approach a system design problem.
2. Estimate the QPS and storage for a booking app with 1M users.
3. Vertical vs horizontal scaling? Why must services be stateless to scale out?
4. Leader–follower vs leaderless replication? What's a quorum?
5. How do you choose a shard key? What's consistent hashing?
6. Explain timeouts, retries with jitter, circuit breakers and bulkheads.
7. What's a saga? Orchestration vs choreography?
8. When is eventual consistency acceptable, and when not?

---

## Exercises

1. **MedicaLab estimates.** Redo the estimation above with your own assumptions (and Egypt-specific
   usage patterns), for 1M and 10M users. Write which components change at 10M.
2. **Timed practice (45 min each, out loud, with a timer and drawing tool):**
   - **Design a URL shortener:** key generation (base62, counters vs hashes), a 100:1 read/write
     ratio, caching, redirects (301 vs 302), analytics, custom aliases, expiry.
   - **Design a rate limiter:** token bucket vs sliding window, distributed counters in Redis
     (Lua for atomicity), per user/IP/endpoint rules, headers, fail-open vs fail-closed.
   Record yourself. Afterwards, compare with a reference solution and list what you missed.
3. **Glossary.** Write 40 system design terms in your own words (each 1–2 sentences + an example
   from MedicaLab): idempotency, quorum, consistent hashing, saga, outbox, backpressure, CDN,
   replication lag, hot partition, circuit breaker, bulkhead, SLO, CQRS, and more.

---

## Resources (with what you'll learn there)

### Books
- **Designing Data-Intensive Applications, 2nd ed.** (Martin Kleppmann, Chris Riccomini)
  - The foundation: reliability, scalability, maintainability, data models, storage, replication,
    partitioning, transactions, consistency, and stream processing. **Read it cover to cover over
    this phase.**
- **System Design Interview: An Insider's Guide, Vol. 1 & 2** (Alex Xu; Vol. 2 with Sahn Lam)
  - The framework + worked problems (rate limiter, consistent hashing, key-value store, URL
    shortener, news feed, chat, notification system, proximity service, payment system).
- **Understanding Distributed Systems, 2nd ed.** (Roberto Vitillo)
  - A concise, practical tour: communication, coordination, scalability, resiliency (timeouts,
    retries, circuit breakers), and maintainability.
- **Release It!, 2nd ed.** (Michael Nygard)
  - Stability patterns and antipatterns from production failures: timeouts, circuit breakers,
    bulkheads, and steady state.

### Online resources
- **The System Design Primer** (Donne Martin): https://github.com/donnemartin/system-design-primer
  - A huge free guide: concepts, trade-offs, Anki flashcards, and solved problems.
- **ByteByteGo** (Alex Xu): https://bytebytego.com/ and its YouTube channel / newsletter
  - Visual explanations of system design concepts and real architectures.
- **"Latency Numbers Every Programmer Should Know"** (Jeff Dean, interactive version by Colin Scott): https://colin-scott.github.io/personal_website/research/interactive_latency.html
  - Updated latency numbers by year, for estimation.
- **High Scalability blog**: http://highscalability.com/
  - Many "architecture of X" case studies (older but educational).
- **Hello Interview: System Design in a Hurry**: https://www.hellointerview.com/learn/system-design/in-a-hurry/introduction
  - Modern interview framework, core concepts, and common patterns, by ex-FAANG interviewers.

### Articles and papers (search by exact title)
- **"Dynamo: Amazon's Highly Available Key-value Store"** (SOSP 2007)
  - Consistent hashing, quorums, vector clocks, hinted handoff. The basis of leaderless systems.
- **"Timeouts, retries, and backoff with jitter"**, Marc Brooker (Amazon Builders' Library): https://aws.amazon.com/builders-library/
  - Why jitter matters, and retry storms. The whole Builders' Library is excellent (also see
    "Avoiding insurmountable queue backlogs" and "Using load shedding to avoid overload").
- **"Exponential Backoff And Jitter"**, Marc Brooker (AWS Architecture Blog)
  - Simulations comparing full jitter, equal jitter, and decorrelated jitter.
- **"CircuitBreaker"**, Martin Fowler (martinfowler.com/bliki)
  - The pattern explained with states and code.
- **"Saga Pattern"** and **"Pattern: Saga"** (microservices.io), plus the original paper **"Sagas"** (Garcia-Molina & Salem, 1987)
  - Long-lived transactions with compensations.

---

## Checklist

- [ ] I can run the 7-step framework in 45 minutes out loud
- [ ] I can estimate QPS, storage and bandwidth quickly
- [ ] I can explain replication, partitioning, consistency and caching trade-offs
- [ ] I know the reliability patterns and when to apply them
- [ ] I practiced the URL shortener and rate limiter under time pressure

## My notes

_Write your 5-line summary here after finishing the file._
