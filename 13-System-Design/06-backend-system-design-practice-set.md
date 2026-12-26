# Backend System Design Practice Set: 8 Classic Problems with Worked Answers

> **Status:** ✅ Written in full · **Time:** ~10 hours (spread over several weeks) · **Prerequisites:** files 01, 03 and 05 of this phase, Phase 11

## Why it matters

System design is learned by **practice**, not by reading. Interviewers reuse a small set of classic
problems because each one tests specific ideas. This file gives 8 problems with **compact worked
answers**: the requirements, rough numbers, a design, deep dives and trade-offs.

**How to use it:**
1. Read only the problem statement. Set a 45-minute timer.
2. Design it yourself **on paper or a whiteboard tool**, out loud, using the framework in file 01.
3. Then compare with the worked answer. Write down what you missed in "My notes".
4. Repeat each problem after 2–4 weeks (spaced repetition), ideally with a friend as interviewer.

The answers are **one good solution**, not the only one. What matters is explaining trade-offs.

---

## Problem 1: URL shortener (TinyURL)

**Ask:** create short links (`med.ca/x7Kq2`) that redirect to long URLs. Custom aliases, expiry,
click counts.

- **Numbers:** 100M new links/month (~40 writes/s), reads 100× writes (~4,000 reads/s, peaks 20,000).
  5 years × 1.2B links × ~500 bytes ≈ 3 TB.
- **Key design — ID generation:**
  - Base62 of a unique 64-bit ID (7 characters give 62⁷ ≈ 3.5 trillion codes).
  - Unique IDs from a **counter service handing out ranges** (each app server takes 10,000 IDs at a
    time), or **Snowflake-style IDs** (timestamp + machine + sequence).
  - Hashing the URL (MD5 → first 7 chars) needs collision handling; random codes need an existence
    check.
- **Storage:** a key-value store or PostgreSQL table `code → long_url, owner, expires_at`. Reads are
  by primary key, so it's easy to shard by code.
- **Read path:** CDN/edge + **Redis cache** (hot links), then the database. Return **301** (cacheable,
  fewer hits, worse analytics) or **302** (every click reaches you, better analytics).
- **Click counting:** don't update a counter per click synchronously. Write click events to a queue /
  log, and aggregate asynchronously (Phase 11 file 07).
- **Deep dives:** abuse (phishing links: URL scanning, rate limits per user), expiry cleanup, custom
  alias uniqueness (a unique constraint).

---

## Problem 2: Rate limiter

**Ask:** limit API requests per user/IP/API key (for example 100 requests/minute), across many API
servers.

- **Algorithms:**
  - **Token bucket:** tokens refill at a fixed rate; each request takes one; allows short bursts.
    Most common.
  - **Leaky bucket:** smooths output at a fixed rate.
  - **Fixed window counter:** simple, but allows 2× bursts at window edges.
  - **Sliding window log** (exact, memory-heavy) and **sliding window counter** (approximate, cheap).
- **Distributed state:** a shared **Redis** with atomic operations (a Lua script or `INCR` +
  `EXPIRE`) so all API servers see the same counts.

```lua
-- Token bucket in Redis (simplified): KEYS[1]=bucket, ARGV: capacity, refill_per_sec, now_ms
local b = redis.call('HMGET', KEYS[1], 'tokens', 'ts')
local tokens = tonumber(b[1]) or tonumber(ARGV[1])
local ts = tonumber(b[2]) or tonumber(ARGV[3])
tokens = math.min(tonumber(ARGV[1]), tokens + (tonumber(ARGV[3]) - ts) / 1000 * tonumber(ARGV[2]))
local allowed = tokens >= 1
if allowed then tokens = tokens - 1 end
redis.call('HSET', KEYS[1], 'tokens', tokens, 'ts', ARGV[3])
redis.call('PEXPIRE', KEYS[1], 60000)
return allowed and 1 or 0
```

- **Where:** at the API gateway (Phase 13 file 04) and/or in services. Respond **429** with
  `Retry-After` and rate-limit headers.
- **Deep dives:** Redis failure (fail open for normal APIs, fail closed for expensive ones like SMS
  OTP), local in-memory pre-limiting to reduce Redis load, different limits per plan, per-country
  limits on SMS to stop SMS pumping fraud (Phase 8 file 09).
- **Mobile angle:** the app must respect `Retry-After` and use exponential backoff with jitter.

---

## Problem 3: News feed (Twitter/Instagram-like; or a doctors' community feed)

**Ask:** users follow others and see a feed of their posts, newest first, with likes and comments.

- **Numbers:** 50M daily users, each opens the feed 10×/day → ~6,000 feed reads/s; 5M posts/day.
- **Core decision — fan-out:**
  - **Fan-out on write (push):** when someone posts, insert the post ID into each follower's
    precomputed feed (a Redis list or a feed table). Fast reads; expensive for accounts with millions
    of followers.
  - **Fan-out on read (pull):** compute the feed at read time by merging recent posts from everyone
    the user follows. Cheap writes; slow reads.
  - **Hybrid (the standard answer):** push for normal accounts; pull for celebrity accounts, merged
    at read time.
- **Storage:** posts in a sharded store (by post ID or author ID); social graph in a database tuned
  for "who follows X" and "who does X follow"; feeds in Redis (latest ~800 IDs per user).
- **Read path:** feed IDs → batch-fetch posts (cache) → hydrate authors and like counts → rank.
- **Ranking:** chronological first, then a ranking service (engagement predictions) later.
- **Pagination:** cursor-based (`?after=postId`), never offsets (Phase 5 file 05).
- **Deep dives:** like counts at scale (sharded counters, async aggregation), media in object storage
  + CDN, deleting posts (remove from feeds lazily), privacy (blocked users).

---

## Problem 4: Chat system at scale (WhatsApp-like; patient ↔ clinic messaging)

**Ask:** 1:1 and group chat, online presence, delivery/read receipts, offline delivery, push
notifications.

- **Numbers:** 20M daily users, 40 messages/user/day → ~10,000 messages/s average, peaks ×5.
- **Connections:** clients keep a **WebSocket** to a gateway layer (Phase 5 file 06). A connection
  registry (Redis: `userId → gatewayServer`) tells the system where each user is connected.
- **Send flow:**
  1. The client sends a message with a **client-generated ID** (idempotency) over the WebSocket.
  2. The chat service assigns a **per-conversation sequence number**, stores the message, and acks
     to the sender (✓ sent).
  3. If the recipient is online, route it through their gateway; otherwise send a **push
     notification** (without message content for sensitive apps).
  4. The recipient acks → ✓✓ delivered; opening the chat → read receipt.
- **Storage:** messages partitioned by `conversationId`, ordered by sequence number (Cassandra/
  ScyllaDB-style wide rows, or PostgreSQL partitioned tables at smaller scale).
- **Ordering:** order per conversation (sequence numbers), not global ordering.
- **Offline sync:** the client stores the last sequence number per conversation and asks for
  everything after it on reconnect.
- **Groups:** fan-out to members (cap group size), or store once and let members pull.
- **Deep dives:** end-to-end encryption (Signal protocol: the server can't read messages, which
  changes search and moderation), presence at scale (heartbeats + TTL, only for contacts who are
  viewing), media upload via pre-signed URLs, multi-device sync.

---

## Problem 5: Payment system (checkout for paid consultations)

**Ask:** patients pay for consultations through a payment provider (Paymob/Stripe). Never charge
twice, never lose a payment, support refunds, and reconcile with the provider.

- **Principles:** correctness over speed; **idempotency everywhere**; a **double-entry ledger**; and
  the payment provider is an unreliable external system.
- **Flow:**
  1. The client asks the backend to create a payment for an order, with an **idempotency key**.
  2. The backend creates a `payment` row (`status = CREATED`) and calls the provider (with the same
     idempotency key) to create a payment intention. The client completes the payment in the
     provider's UI/SDK.
  3. The provider sends a **webhook**. Verify the **HMAC signature** (Phase 8 file 05), deduplicate by
     event ID, update the payment state machine (`CREATED → PENDING → SUCCEEDED / FAILED`), and write
     **ledger entries** (debit patient receivable, credit doctor payable + platform fee) in the same
     transaction.
  4. Publish `PaymentSucceeded` via the **outbox** → booking confirmation (saga, Phase 11 file 07).
- **Never trust the client** saying "payment succeeded". Only the verified webhook (or a server-side
  status query) counts.
- **Missing webhooks:** a scheduled job queries the provider for payments stuck in `PENDING`.
- **Reconciliation:** daily, compare the provider's settlement report with your ledger; flag
  mismatches for humans.
- **Money:** integer minor units + currency (never floating point); store exchange rates used.
- **Deep dives:** refunds and partial refunds as new ledger entries (never edit old ones), payouts to
  doctors, PCI scope (use the provider's hosted fields so card data never touches your servers),
  fraud checks, audit logs.

---

## Problem 6: Search autocomplete (typeahead for doctors and specialties)

**Ask:** as the user types "card…", show the top 10 suggestions (Cardiology, cardiologists' names) in
< 100 ms. Support Arabic and English.

- **Data structure:** a **trie** of prefixes with the top-K suggestions precomputed at each node, or a
  search engine with edge n-gram / completion suggesters (Elasticsearch/OpenSearch).
- **Building it:** an offline job aggregates query logs and popularity (bookings, clicks) every
  hour/day, builds the top-K per prefix, and publishes a new index version. Serving nodes load it into
  memory.
- **Serving:** a cache per prefix (CDN-cacheable for anonymous users; short prefixes are the hottest),
  and sharding by prefix if the data is large.
- **Client:** debounce input (~150–300 ms), cancel in-flight requests when the text changes (Flow
  `flatMapLatest`/`mapLatest`, Phase 1 file 09), cache recent results locally.
- **Arabic:** normalize text (remove diacritics, unify alef forms "أ إ آ ا", ta marbuta "ة/ه", ya
  "ى/ي"), and handle mixed Arabic/English and transliteration ("kalb" → "قلب").
- **Deep dives:** personalization (location, specialty history), filtering offensive or unsafe terms,
  freshness for newly joined doctors (a small real-time index merged with the batch index).

---

## Problem 7: Distributed cache (a Redis/Memcached-like service)

**Ask:** design an in-memory key-value cache cluster with get/set/delete and TTLs, serving millions of
requests per second.

- **Partitioning:** **consistent hashing** with virtual nodes (file 05) so adding a node moves only a
  fraction of keys. Clients or a proxy route keys to nodes.
- **Eviction:** LRU or LFU (approximate LRU like Redis's sampling), plus TTL expiry (lazy on access +
  periodic sampling).
- **Replication:** a replica per shard for availability; async replication means a failover can lose
  recent writes, which is acceptable for a cache.
- **Single node internals:** a hash table + an LRU linked list (the classic LeetCode LRU cache, Phase
  10 file 03); event loop networking; memory allocation to avoid fragmentation.
- **Deep dives (the interesting part):**
  - **Cache stampede / thundering herd:** a hot key expires and thousands of requests hit the
    database. Fixes: request coalescing (single flight), early probabilistic refresh, locks per key.
  - **Hot keys:** replicate hot keys to several nodes or keep a small local cache in each app server.
  - **Consistency with the database:** cache-aside with delete-on-write; the race where a stale value
    is written back after a delete (use short TTLs, versioned values, or delete twice with a delay).
  - **Cache penetration:** requests for keys that don't exist; cache negative results briefly or use
    a Bloom filter.

---

## Problem 8: File storage and sync (Dropbox/Google Drive-like; medical documents)

**Ask:** users upload files (lab results, scans) from mobile/web, sync across devices, share with
their doctor, and keep versions.

- **Separate metadata from content:** metadata (file tree, versions, permissions) in a relational
  database; content in **object storage** (S3/GCS).
- **Upload:** the client asks for **pre-signed URLs**, uploads directly to object storage (not through
  your API servers), in **chunks** (resumable uploads, Phase 13 file 02), then commits the metadata.
- **Chunking and deduplication:** split files into chunks (fixed or content-defined), hash each chunk
  (SHA-256), and upload only chunks the server doesn't have. Edits re-upload only changed chunks.
- **Sync:** each device keeps a cursor; the server keeps a change log per user (or per folder); devices
  pull changes since their cursor, and a notification (push / long-poll / WebSocket) tells them when to
  pull.
- **Conflicts:** two devices edit the same file offline → keep both ("conflicted copy") rather than
  silently overwriting.
- **Sharing:** permission records (owner, viewer, editor), time-limited share links, and **signed URLs**
  for downloads.
- **Medical-specific deep dives:** encryption at rest (and per-user keys for crypto-shredding), audit
  logs of every access, data residency (which region stores the files), virus scanning of uploads,
  retention and deletion rules (Phase 8).

---

## A reusable answer checklist

For **every** problem, make sure you covered:
- [ ] Functional and non-functional requirements, and what's out of scope
- [ ] Rough numbers (QPS, storage, bandwidth) and what they imply
- [ ] API design (endpoints or events) and the data model
- [ ] A high-level diagram and the main read/write paths
- [ ] The 2–3 hardest parts, in depth (the interviewer often chooses)
- [ ] Failure modes: what happens when X is slow or down
- [ ] Trade-offs you made, and what you'd change at 10× scale
- [ ] Security, privacy, abuse and observability

---

## Exercises

1. Do each problem under a 45-minute timer before reading the answer. Record yourself explaining one
   design and watch it back.
2. Pair with a friend: take turns as interviewer and candidate. Use the checklist to give feedback.
3. **MedicaLab twist:** redo problems 4, 5 and 8 with medical requirements (privacy, audit, data
   residency), and note what changes.
4. Implement one deep dive for real: the Redis token-bucket rate limiter, or the payment webhook
   handler with idempotency and a ledger.
5. Add 4 more problems from the resources (web crawler, notification system, ticket booking,
   leaderboard) and write your own compact answers in the same format.

---

## Resources (with what you'll learn there)

### Books
- **"System Design Interview – An Insider's Guide"**, volumes 1 and 2 (Alex Xu; vol. 2 with Sahn Lam)
  - Worked solutions for most classic problems (rate limiter, URL shortener, chat, feed, autocomplete,
    payment system, and more) with clear diagrams.
- **"Designing Data-Intensive Applications"** (Martin Kleppmann)
  - The theory behind every deep dive.
- **"Hacking the System Design Interview"** (Stanley Chiang)
  - More practice problems and interview strategy.

### Online (search by exact title)
- **"The System Design Primer"** (github.com/donnemartin/system-design-primer)
  - A free, huge collection of concepts and solved problems with diagrams.
- **ByteByteGo** (blog, newsletter and YouTube by Alex Xu)
  - Visual explanations of system design concepts and real company architectures.
- **Hello Interview** (hellointerview.com) system design guides
  - Detailed walkthroughs of common interview problems and what interviewers look for.
- **Engineering blogs:** Stripe ("Designing robust and predictable APIs with idempotency"), Discord
  ("How Discord stores trillions of messages"), Dropbox ("Streaming file synchronization"), Uber,
  Slack, WhatsApp/Meta
  - How real systems solved these exact problems.
- **"Scaling Memcache at Facebook"** (NSDI 2013 paper)
  - Real-world cache consistency, hot keys and stampede solutions at huge scale.

---

## Checklist

- [ ] I've practiced all 8 problems under time pressure, before reading the answers
- [ ] I can explain the key decision in each (ID generation, rate-limit algorithm, fan-out, connection routing, idempotent payments, top-K prefixes, consistent hashing, chunked sync)
- [ ] I use the answer checklist in every design
- [ ] I've repeated at least 3 problems after a few weeks, and done mock interviews with someone

## My notes

_Write your 5-line summary here after finishing the file._
