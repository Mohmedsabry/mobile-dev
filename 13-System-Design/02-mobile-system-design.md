# Mobile System Design

> **Status:** ✅ Written in full · **Time:** ~8 hours · **Prerequisites:** file 01, Phases 3–5 (Compose, architecture, data)

## Why it matters

Senior mobile interviews (Google, Meta, Uber, Careem, Talabat, Swvl, Vezeeta-like health apps)
include a **mobile system design** round. Instead of designing servers, you design **the client**:
- architecture,
- data flow,
- caching and offline,
- the API contract,
- sync,
- performance budgets.

It's also exactly what you do when you lead a feature or a new app. This is the round where your
MedicaProf experience shines, if you can **structure** it.

---

## 1. The mobile interview framework (45–60 minutes)

| Step | Focus |
|---|---|
| **1. Requirements** | core user flows (3–4), **out of scope**, platforms (Android only? tablets?), offline expectations, real-time needs, scale hints (feed size, users), privacy constraints, accessibility and i18n |
| **2. High-level client architecture** | layers (UI → ViewModel → use cases → repositories → data sources), modules, DI, navigation |
| **3. API design** | endpoints or real-time channels between the client and server: pagination, payload shapes, error model, versioning, push |
| **4. Data flow and storage** | single source of truth (the DB), caching layers (memory, disk, HTTP), models (DTO → entity → domain → UI) |
| **5. Deep dives** | offline and sync, pagination, image loading, real-time updates, background work, conflict resolution, performance |
| **6. Cross-cutting** | security (tokens, storage), observability (crashes, analytics, traces), testing, release (feature flags, staged rollout), battery, data usage |
| **7. Trade-offs** | what you'd simplify for an MVP, and what you'd add at scale |

### The standard client architecture diagram

```
┌──────────────────────────── App ────────────────────────────┐
│ UI (Compose screens) ◄── UiState (StateFlow) ── ViewModels    │
│        │ events                                    │          │
│        ▼                                           ▼          │
│                 Use cases / domain (pure Kotlin)              │
│                                │                              │
│                 Repositories (single source of truth = DB)    │
│        ┌───────────────┬───────┴────────┬──────────────┐      │
│        ▼               ▼                ▼              ▼      │
│   Room (DB)     Remote (Retrofit/   Realtime (WS/   DataStore │
│                 Ktor + OkHttp cache)  FCM)          (prefs)   │
│        ▲                                                      │
│   WorkManager (sync, uploads, outbox)   Image loader (Coil)   │
│ Cross-cutting: DI (Hilt), auth interceptor/authenticator,     │
│ logging/analytics, feature flags, crash reporting             │
└──────────────────────────────────────────────────────────────┘
```

Say explicitly:
- "The UI observes the DB. Network results are written to the DB. That's what makes offline and
  consistency simple."
- "Unidirectional data flow: events up, state down."

---

## 2. Designing common features

### A) Feed (doctor list, news, social feed)
- **API:** cursor pagination (`?after=cursor&limit=20`), sending server-ranked items. Include
  `nextCursor`, and keep payloads screen-shaped but not screen-coupled.
- **Client:**
  - **Paging 3** with a `RemoteMediator`: the network writes pages to Room, and the UI pages from
    Room (offline + consistent),
  - `LazyColumn` with stable keys and `contentType`,
  - placeholders/shimmers,
  - prefetch distance.
- **Freshness:**
  - pull-to-refresh,
  - "new items" pill (instead of jumping the list),
  - stale-while-revalidate on open (show cached, refresh in the background),
  - TTL per feed.
- **Item updates** (like counts, availability): update the single row in the DB (the UI updates
  automatically). For real-time, apply small patches from WebSocket or push.
- **Performance:**
  - image sizes requested per device (`?w=360`),
  - avoid recomposition storms,
  - baseline profiles for scroll (Phase 7).

### B) Chat (patient ↔ clinic messaging)
- **Transport:**
  - **WebSocket** while in the foreground (send, receive, typing, read receipts),
  - **FCM** for background delivery (a data message → fetch the new messages, or a notification
    with minimal content),
  - **REST** for history (paginated).
- **Message lifecycle:**
  - the client creates a **client-generated ID** (UUID/ULID) → inserts locally as `PENDING` →
    shows it immediately (optimistic),
  - sends over WS (or REST fallback) with that ID as the **idempotency key**,
  - the server acks with a server ID, server timestamp and sequence number → `SENT`,
  - delivered and read receipts update the status.
- **Ordering:**
  - order by a **server sequence number per conversation** (clocks on phones lie),
  - pending messages show at the bottom until acked.
- **Gaps and sync:**
  - on reconnect, request `messages after lastSeq` per conversation,
  - detect gaps (seq jumps) and backfill.
- **Offline:**
  - outbox table + WorkManager retries for pending messages,
  - the user can compose offline.
- **Attachments:** upload first (resumable, see D) → send a message referencing the uploaded file
  ID. Thumbnails generated locally for instant display.
- **Security:**
  - TLS, token auth on the WS,
  - consider **end-to-end encryption** (the Signal protocol) for sensitive medical chats (a big
    scope increase: mention the trade-off),
  - no message content in push payloads.
- **Scale hints (server):** WebSocket gateways with connection registries, pub/sub fan-out to the
  gateway holding the recipient's connection, presence with TTLs.

### C) Image loading
- **Use a library** (Coil 3 for Compose, Glide). Explain what it does:
  - **memory cache** (an LRU of decoded bitmaps, keyed by URL + size),
  - **disk cache** (encoded bytes),
  - request deduplication,
  - lifecycle-aware cancellation,
  - **downsampling to the target size** (never decode a 4000×3000 photo for a 64 dp avatar),
  - transformations,
  - placeholders and crossfade.
- **Server/CDN side:**
  - resize and format variants (WebP/AVIF) via URL parameters or precomputed sizes,
  - long cache headers with **versioned URLs** (`/photos/d123_v3.webp`), so updates don't need
    cache invalidation.
- **Lists:** fixed-size image containers (no layout jumps), prefetching, and limited parallelism.
- **Memory:** `Bitmap` budget awareness, `onTrimMemory` (Coil handles it), and hardware bitmaps.

### D) File upload with resume (medical documents, lab results)
```
1. User picks file → copy to app storage (content URIs may expire) → insert Upload(id, state=QUEUED) in DB
2. WorkManager unique work (constraints: network; foreground service type dataSync for big files; notification with progress)
3. Create upload session: POST /uploads {fileName, size, sha256, mimeType} → {uploadId, uploadUrl, chunkSize}
     (often a pre-signed URL / GCS resumable session / tus protocol endpoint)
4. Upload chunks (e.g., 5–8 MB): PUT with Content-Range; on failure, ask the server for the committed offset and resume
5. Complete: POST /uploads/{id}/complete → server verifies checksum, virus-scans, creates Document record
6. Update DB state → UI shows "uploaded"; on permanent failure → state=FAILED with retry action
```
- **Resumability:**
  - persist the `uploadId` and offset in the DB,
  - WorkManager retries with backoff after process death or a reboot,
  - **idempotent** completion.
- **UX:**
  - progress notification,
  - cancel,
  - retry,
  - "waiting for Wi-Fi" if the user chose unmetered only,
  - compress images before upload (with a quality setting).
- **Security:**
  - pre-signed URLs with short expiry,
  - server-side validation of type and size,
  - encryption at rest,
  - access control on download (signed download URLs).

---

## 3. Sync protocols, conflict resolution, push vs pull

### Sync strategies
| Strategy | How | When |
|---|---|---|
| **Full refresh** | fetch everything and replace | small datasets (specialties list) |
| **Delta sync (since token)** | `GET /changes?since=<token>` → changed and deleted items + a new token | medium/large datasets that change incrementally (appointments, records). Requires the server to track changes and **tombstones** for deletes |
| **Event stream** | WebSocket/SSE pushing changes | real-time needs (queue position, chat) |
| **Push-to-sync** | FCM data message "something changed" → client delta-syncs | battery-friendly freshness without polling |

**Write path:**
1. Optimistic local write + **outbox**.
2. WorkManager sends with idempotency keys.
3. The server responds with the canonical version.
4. Reconcile.

(Phase 4, file 07.)

### Conflict resolution
- **Last-write-wins (LWW)** by server timestamp: simple, but it silently loses edits. OK for
  low-value fields (display preferences).
- **Optimistic concurrency with versions:** the client sends `version`. On mismatch, the server
  returns 409 with the current state, and the client merges or asks the user ("This appointment
  was changed by the clinic: review the changes").
- **Field-level merge:** merge non-overlapping field changes automatically.
- **Domain rules beat generic merges:** "a cancellation by the clinic beats a reschedule request
  by the patient". "The server decides slot availability, always."
- **CRDTs:** automatic convergent merges (counters, sets, text) for collaborative editing. Mention
  them as an option for notes, but they're overkill for bookings.

### Push vs pull
| | Pull (polling) | Push (FCM / WebSocket / SSE) |
|---|---|---|
| Freshness | interval-bound | near real-time |
| Battery/data | wasteful if frequent (radio wakeups) | efficient (FCM shares one connection for all apps) |
| Reliability | simple, predictable | FCM delivery isn't guaranteed or timely (Doze, OEM restrictions, quotas). **Always combine it with sync on app open** |
| Complexity | low | higher (connection management, backoff, token lifecycle) |

**Typical answer:**
- **WebSocket while a relevant screen is in the foreground** (live queue),
- **FCM** for background events (appointment changed),
- **delta sync on app start / resume / pull-to-refresh** as the safety net,
- **WorkManager periodic sync** (≥ 15 min, with constraints) for important data, if needed.

---

## 4. Modularization and team scaling

- **Feature modules** (`:feature:booking`, `:feature:doctors`) depend on **core modules**
  (`:core:network`, `:core:database`, `:core:designsystem`, `:core:domain`). Features never depend
  on each other directly. Navigation goes through routes or contracts (Phase 4, file 06; Phase 3,
  file 08).
- **Benefits at scale:**
  - parallel builds and build caching,
  - clear ownership (CODEOWNERS per module),
  - enforced boundaries,
  - faster tests,
  - **dynamic feature modules** (on-demand delivery) for rarely used heavy features.
- **Team topology:**
  - feature teams own vertical slices,
  - a **platform team** owns core modules, the design system (like `newdesign`!), CI, and
    performance,
  - **API contracts** shared with backend teams (OpenAPI/GraphQL schemas, codegen).
- **Scaling practices:**
  - a design system with documented components,
  - lint rules and architecture tests (Konsist),
  - feature flags for trunk-based development,
  - a release train (weekly or biweekly) with staged rollout,
  - ownership of crash and ANR budgets per team.
- **Examples:** large apps (Uber, Airbnb, Google apps) have hundreds to thousands of modules,
  custom build tooling (Bazel/Buck at the extreme), and **plugin architectures** where features
  register into host screens.

---

## 5. Performance, battery and data budgets

Set **budgets** and enforce them in CI or monitoring (Phase 7):

| Area | Budget example | How to enforce |
|---|---|---|
| Cold start | p50 < 1 s, p90 < 2 s on mid-range devices | Macrobenchmark in CI, Android vitals, baseline profiles |
| Jank | < 1% janky frames on key screens. No frozen frames | JankStats, Macrobenchmark FrameTimingMetric |
| APK/AAB size | download < 20 MB. Alert on +500 KB per PR | size diff in CI (Phase 9) |
| Memory | no leaks (LeakCanary in debug), steady memory on long sessions | LeakCanary, profiler, OOM rate |
| Network | screen-open ≤ 2 requests. Payloads < 50 KB. Images sized to the view | API review, interceptor stats, Firebase Performance |
| Battery | no wakelocks outside WorkManager, batched network, no polling < 15 min | Battery Historian, Android vitals (excessive wakeups) |
| Data usage | respect metered networks; big downloads on Wi-Fi only; compression (gzip/brotli) | constraints, Data Saver checks |
| ANR / crash | ANR rate < 0.47% and user-perceived crash rate < 1.09% (Play's bad-behavior thresholds); target much lower | Play Console vitals, Crashlytics |

**Battery talking points:**
- radio state machine (batch requests, Phase 10, file 05),
- Doze and App Standby buckets,
- WorkManager constraints,
- FCM instead of polling,
- location: balanced accuracy and geofences instead of continuous GPS,
- avoid exact alarms unless needed (a calendar reminder may legitimately need them).

---

## 6. Real-world case studies (what to learn from large apps)

- **WhatsApp:**
  - extreme efficiency (small team, huge scale),
  - an Erlang backend and a persistent connection with a custom protocol,
  - a **local-first** client (the SQLite message DB),
  - **end-to-end encryption** with the Signal protocol,
  - store-and-forward servers that delete messages after delivery,
  - multi-device architecture with per-device keys.
- **Uber:**
  - the **RIBs** architecture (Router-Interactor-Builder) for deep, business-logic-driven trees,
  - a massive modular monorepo,
  - code generation,
  - aggressive **network resilience** (QUIC adoption improved tail latency),
  - real-time location streaming,
  - the "Driver app rewrite" lessons (reliability over features).
- **Airbnb:**
  - **server-driven UI** (the Ghost Platform: the server sends screen sections and the client
    renders them with a shared component library) for fast iteration without app releases,
  - Epoxy/MvRx (Mavericks) on Android,
  - an earlier story of adopting and then dropping React Native (the 2018 blog series, an
    excellent trade-off case study).
- **Others worth reading:**
  - Slack's mobile architecture (offline caching, incremental sync),
  - Instagram (feed performance, image pipeline, prefetching),
  - Netflix (offline downloads, adaptive streaming),
  - Spotify (offline, modularization).

**Takeaway for interviews:** cite patterns, not brands. "A server-driven UI approach, like
Airbnb's, would let clinics change the home layout without releases, at the cost of client
complexity and offline challenges."

---

## Pitfalls

1. Designing the backend in a mobile round (the interviewer wants the client).
2. No single source of truth. The UI reads from network responses directly.
3. Ignoring offline, process death, and flaky networks.
4. Relying on push alone for data freshness.
5. Device clocks for ordering. LWW everywhere.
6. Huge images and payloads. Polling every few seconds.
7. No mention of security (token storage, PHI in notifications), observability, or rollout.
8. Over-modularizing an MVP.

---

## Interview questions

1. Design the client for a doctor booking app (offline schedule, booking, reminders).
2. How would you implement an infinite feed with offline support?
3. How do you guarantee message ordering and no duplicates in a chat client?
4. Design a resumable upload for large files that survives process death.
5. Delta sync: what does the server need to provide? How are deletions handled?
6. How do you resolve conflicts when the user edits offline and the server changed the data?
7. When do you use WebSockets vs FCM vs polling?
8. How do you structure modules for 50 engineers working on one app?
9. What performance budgets would you set, and how would you enforce them?

---

## Exercises

1. **Doctor booking app (60 min, timed, out loud):**
   - search and filter doctors,
   - doctor profile with availability,
   - book, cancel, reschedule,
   - my appointments (offline),
   - reminders,
   - clinic changes pushed to the patient.
   Produce: requirements, architecture diagram, API, DB schema (Room), sync and conflict rules,
   push strategy, and performance and security notes.
2. **Chat with offline support (45 min):** message lifecycle, ordering, outbox, attachments, push,
   and E2EE trade-offs.
3. **Image upload with background retry (45 min):** WorkManager design, chunking and resume,
   UI states, server API, and security.
4. **Compare with references:** after each, compare with a published mobile system design answer
   (resources below) and write three things you'd improve.

---

## Resources (with what you'll learn there)

### Books and guides
- **Mobile System Design Interview** (Manuel Vicente Vivo, 2023)
  - A framework and full worked examples: news feed, chat, stock trading, pagination, file
    download, and more, focused on Android/iOS clients. **The most targeted resource for this
    round.**
- **"Mobile System Design"** repo (Igor Wojda, Weronika Wojda): https://github.com/weeeBox/mobile-system-design
  - A free interview framework with an example ("Design Twitter feed") and many links.
- **"Android Developers: Guide to app architecture"**: https://developer.android.com/topic/architecture
  - The official reference architecture you'll describe in interviews (layers, UDF, SSOT,
    offline-first).
- **"Build an offline-first app"**: https://developer.android.com/topic/architecture/data-layer/offline-first
  - Read and write strategies, sync, and conflict resolution, from Google.
- **Now in Android** (sample app): https://github.com/android/nowinandroid
  - A real modularized, offline-first Compose app with sync via WorkManager. Study its
    architecture docs.

### Official documentation
- **Paging 3 with RemoteMediator**: https://developer.android.com/topic/libraries/architecture/paging/v3-network-db
  - Network + DB paging for feeds.
- **WorkManager: long-running workers / foreground**: https://developer.android.com/develop/background-work/background-tasks/persistent/how-to/long-running
  - Uploads with progress notifications and foreground service types.
- **Coil**: https://coil-kt.github.io/coil/
  - Image loading in Compose, caches, sizing, and the request pipeline.
- **tus resumable upload protocol**: https://tus.io/ and **GCS resumable uploads**: https://cloud.google.com/storage/docs/resumable-uploads
  - Standard protocols for chunked, resumable uploads.

### Articles and talks (search by exact title)
- **"Sunsetting React Native"** (5-part series), Gabriel Peal (Airbnb Engineering, 2018)
  - A detailed account of the trade-offs of a cross-platform bet at scale.
- **"A Deep Dive into Airbnb's Server-Driven UI System"** (Ghost Platform), Ryan Brooks (Airbnb Engineering, 2021)
  - How SDUI works, and the trade-offs.
- **"Engineering Uber's Next-Gen Payments Platform"** / **"Why We Rewrote the Uber Driver App"** / **"Introducing RIBs"**, Uber Engineering blog
  - Large-scale mobile architecture and rewrite lessons.
- **"Employing QUIC Protocol to Optimize Uber's App Performance"**, Uber Engineering (2019)
  - Network-level improvements for mobile tail latency.
- **"Messaging at scale: WhatsApp multi-device"** / **"How WhatsApp enables multi-device capability"**, Engineering at Meta blog (2021)
  - Multi-device E2EE and the sync architecture.
- **"Android at Scale"** talks (Droidcon, e.g., Square, Spotify, Airbnb modularization talks)
  - Real modularization and build-scaling stories.

---

## Checklist

- [ ] I can run the mobile design framework in 45–60 minutes
- [ ] I designed booking, chat and upload clients end to end
- [ ] I can explain sync strategies, conflict resolution and push vs pull
- [ ] I can discuss modularization and team scaling
- [ ] I can set and enforce performance budgets

## My notes

_Write your 5-line summary here after finishing the file._
