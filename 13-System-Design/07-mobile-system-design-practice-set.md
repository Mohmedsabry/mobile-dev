# Mobile System Design Practice Set: 7 Problems with Worked Answers

> **Status:** ✅ Written in full · **Time:** ~8 hours (spread over several weeks) · **Prerequisites:** files 02 and 04 of this phase, Phases 2–7 (Android platform to performance)

## Why it matters

Mobile system design interviews focus on the **client**: architecture, data flow, offline behavior,
sync, caching, performance, battery and the API contract with the backend. File 02 covered the
framework and four common features (feed, chat, image loading, uploads). This file adds **7 more
problems with compact worked answers**.

**How to use it:** read the problem, set a 45-minute timer, design it out loud (draw the client
architecture diagram from file 02), then compare. Repeat after a few weeks.

**What interviewers look for in mobile:**
- clear requirements and scope (which platforms, offline needs, scale of data on the device),
- a layered client architecture (UI → presentation → domain → data: local + remote),
- a thoughtful API design (pagination, deltas, payload size),
- offline, sync and conflict handling,
- performance, battery, data usage, memory,
- security and privacy, accessibility, observability, and a rollout plan.

---

## Problem 1: Offline-first notes app (or a doctor's patient-notes feature)

**Ask:** create, edit and delete notes offline; sync across devices; handle conflicts; search notes.

- **Architecture:** Room is the **single source of truth**. The UI observes Room through Flows. Edits
  are written locally first and added to an **outbox** (Phase 4 file 07).
- **Data model:** `Note(id: UUID generated on device, title, body, updatedAt, version, deleted:
  Boolean, syncState)`. Client-generated IDs mean notes can be created offline without the server.
- **Sync protocol:**
  - **Push:** WorkManager (network constraint, exponential backoff) sends outbox operations with
    idempotency keys.
  - **Pull:** `GET /notes/changes?since=<cursor>` returns changed and deleted notes (tombstones), plus
    a new cursor. Triggered on app start, on a push "sync tickle", and periodically.
- **Conflicts:** the server keeps a `version` per note. A push with an old version gets a 409 with the
  server copy. Strategies:
  - field-level merge (title from one device, body from the other),
  - keep both versions ("conflicted copy") for the body,
  - or CRDT text for true collaborative editing (file 05).
- **Deletes:** soft delete with tombstones so other devices learn about them; purge later.
- **Search:** Room **FTS4/FTS5** table for full-text search offline (with Arabic normalization, as in
  file 06 problem 6).
- **Security:** medical notes encrypted at rest (SQLCipher or field encryption with a Keystore key,
  Phase 8 file 02), biometric lock (Phase 17 file 09), excluded from backups if required.
- **Edge cases:** a note edited on one device and deleted on another; clock skew (use server versions,
  not device timestamps); a large first sync (paged).

---

## Problem 2: Image-heavy feed (Instagram-like; or a clinic gallery/"before–after" feed)

**Ask:** an infinite feed of posts with images, smooth scrolling, offline viewing of recent posts,
likes.

- **API:** cursor-paginated `GET /feed?cursor=…&limit=20`; each item has **multiple image sizes** (or a
  CDN URL template with width) plus a **blurhash/thumbhash** placeholder and the aspect ratio.
- **Client:** Paging 3 with a **RemoteMediator** (network + Room cache, Phase 5 file 05); `LazyColumn`
  with stable keys and content types (Phase 3 file 03).
- **Images:** Coil with memory + disk caches, request the **exact size** for the view (no full-size
  bitmaps, Phase 18 file 06), placeholders from blurhash and reserved space from the aspect ratio (no
  layout jumps), prefetch the next few items' images.
- **Likes:** optimistic UI update + outbox; reconcile counts from the server.
- **Performance:** measure jank with Macrobenchmark/JankStats; Baseline Profiles for scroll (Phase 7
  file 03); avoid recomposing the whole list on a like (stable state, Phase 3 file 03).
- **Data usage:** lower-quality images on metered/slow networks (`ConnectivityManager`, a user setting
  for "data saver"); no autoplay video on cellular by default.
- **Offline:** show cached items with a banner; limit the cache size (for example the last 200 items).
- **Memory:** a bounded memory cache, `onTrimMemory` handling, and leak checks (Phase 18).

---

## Problem 3: Live location tracking (ride-hailing or "doctor on the way" home visits)

**Ask:** the driver/doctor app shares location during a trip; the patient app shows it moving on a
map in near real time; minimize battery use.

- **Sender (driver/doctor app):**
  - A **foreground service** with type `location` and a visible notification (required for
    continuous background location, Phase 2 file 03).
  - `FusedLocationProviderClient` with **adaptive intervals**: frequent updates (2–5 s) while moving
    during a trip, slow or none when stopped or idle. Use the balanced power priority when precision
    isn't critical.
  - **Batch** points when the network is poor; send the latest point immediately when online.
  - Permissions: fine location + background location only if truly needed (Play policy review, iOS
    "Always" prompt); explain why first.
- **Transport:** send updates over a WebSocket/MQTT connection or HTTP with batching. The server
  writes the latest position to Redis (geo index, TTL) and fans out to subscribers of that trip.
- **Receiver (patient app):** subscribe to the trip channel (WebSocket); **interpolate/animate** the
  marker between points so it moves smoothly; show the ETA from the server (routing service).
- **Battery and data:** fewer GPS fixes, batched sends, stop tracking automatically at trip end
  (server-side timeout too), no wakelocks beyond the foreground service.
- **Privacy:** share location only during an active trip, with clear UI; delete detailed tracks after
  the retention period; the patient sees the location only within the trip window.
- **Edge cases:** tunnels and GPS jumps (filter impossible speeds), process death (restore the active
  trip from storage), the app being killed by OEM battery savers (guide users, Phase 2 file 03).

---

## Problem 4: Checkout and payments (paid consultation booking)

**Ask:** select a slot, pay, and get a confirmed booking. Never double-charge, survive network loss and
process death, and support Play Billing where required.

- **Flow as a state machine** (Phase 14 file 10): `SelectingSlot → Reserved (hold 10 min) → Paying →
  Confirming → Confirmed / Failed`. Persist the current state (SavedStateHandle + Room) so process
  death or a crash resumes correctly.
- **Slot hold:** the server reserves the slot with an expiry; the app shows a countdown.
- **Payment:** the provider's SDK or hosted page (Paymob/Stripe) for physical services (Play Billing
  rules for digital goods, Phase 17 file 03). The client sends an **idempotency key** for "create
  payment", generated once and stored.
- **Source of truth:** the **server** confirms payment via the verified webhook (file 06 problem 5).
  After the SDK returns success, the app **polls/subscribes** for the booking status instead of
  trusting the SDK result.
- **Network loss mid-payment:** on reopen, the app asks the server for the status of the pending
  payment (by idempotency key) and resumes the right screen. Never show "pay again" while a payment is
  pending.
- **UX:** disable double taps on "Pay", clear errors with retry, the price breakdown and currency, and
  receipts by email/in-app.
- **Security:** no card data in the app (provider UI only), certificate pinning for the payment API
  (Phase 8 file 03), Play Integrity checks for fraud signals (Phase 8 file 09).
- **Observability:** funnel analytics per step, payment error codes by provider, and alerts on success
  rate drops.

---

## Problem 5: Video streaming (on-demand medical education videos)

**Ask:** browse and play videos, adaptive quality, resume where you left off, download for offline.

- **Backend basics:** videos transcoded into several bitrates and packaged as **HLS/DASH** segments,
  served from a **CDN**. Signed URLs or DRM (Widevine) for paid content.
- **Player:** **Media3 ExoPlayer** with adaptive bitrate (it switches quality based on bandwidth and
  buffer), a `MediaSessionService` for background playback and notification controls (Phase 17 file
  07).
- **Startup time:** preload the first segments of likely videos, start at a lower bitrate, and
  prewarm the player when the user opens the detail screen.
- **Resume:** save the playback position periodically (local + server for cross-device), keyed by
  video and user.
- **Downloads:** Media3's `DownloadManager` + `DownloadService` with WorkManager-like constraints
  (Wi-Fi only by default), storage checks, encrypted downloads with DRM licenses that expire.
- **Data and battery:** a data saver mode capping the bitrate on cellular; respect audio focus and
  "becoming noisy" (headphones unplugged).
- **Metrics:** startup time, rebuffering ratio, average bitrate, errors (playback QoE), reported
  with the analytics pipeline.

---

## Problem 6: An analytics SDK

**Ask:** design an analytics library used by several apps (Pro and the patient app): track events,
work offline, minimize battery/data impact, and respect privacy consent.

- **API:** `Analytics.track("appointment_booked", mapOf("clinic_id" to id))`, plus `identify`,
  `screen`, and `setConsent()`. Typed event definitions (generated from a tracking plan) to avoid
  typos.
- **Never block or crash the host app:** `track()` returns immediately and puts the event on an
  in-memory queue processed on a background dispatcher; every exception is caught inside the SDK.
- **Storage:** persist events in a small Room/SQLite (or file) queue so nothing is lost on process
  death; cap the size (drop oldest low-priority events).
- **Upload:** batch (for example 50 events or every 60 s), compress (gzip), send with WorkManager when
  online, back off on failures, and use idempotent batch IDs so the server dedupes retries.
- **Context:** add app version, OS, device model, session ID, and timestamps (device time + upload
  time so the server can correct clock skew).
- **Privacy:**
  - **consent first** (no tracking before consent where required: GDPR, Phase 17 file 04 for UMP),
  - no PII or medical data in event properties (validate with an allow-list),
  - pseudonymous IDs, a way to delete a user's data, and data residency.
- **Library engineering:** small size and few dependencies (avoid forcing versions on host apps),
  binary compatibility (Phase 9 file 05), initialization via App Startup without slowing app start
  (Phase 7 file 03), a debug mode that logs events, and a kill switch from remote config.

---

## Problem 7: A feature flag / remote config SDK

**Ask:** design a client SDK that fetches flags, evaluates them for the current user, works offline,
and updates without restarting the app.

- **Fetching:** on startup, load the **last cached config from disk instantly** (never block startup
  on the network), then fetch updates in the background (ETag/If-None-Match to avoid re-downloading),
  plus periodic refresh or a push "config changed" signal.
- **Evaluation:**
  - **Server-side evaluation** (the server returns final values for this user): simple client, rules
    stay private.
  - **Client-side evaluation** (the server sends rules: "10% of users in EG on version ≥ 5.2"): works
    offline and evaluates instantly, but exposes the rules. **Deterministic bucketing** with
    `hash(userId + flagKey) % 100` keeps a user in the same group.
- **Consistency during a session:** don't change a flag in the middle of a flow (checkout). Apply new
  values on the next app start or at safe points, except for **kill switches**, which apply
  immediately.
- **API:** `flags.isEnabled("sdui_home", default = false)` with typed accessors generated from the flag
  list; defaults compiled into the app for first launch with no network.
- **Exposure events:** log when a user actually **sees** a variant (for A/B test analysis), through the
  analytics SDK, without double counting.
- **Safety:** schema validation of the config, fallback to defaults on bad data, size limits, signed
  configs if tampering matters, and no secrets in flags.
- **Testing:** a local override screen in debug builds (QA can force flags), and unit tests with a fake
  provider.

---

## Mobile answer checklist

- [ ] Requirements: features, platforms, offline needs, scale on device, out of scope
- [ ] Client architecture diagram: UI → presentation → domain → repositories → local DB / remote API / background work
- [ ] API contract: endpoints, pagination, deltas/cursors, payload sizes, versioning, errors
- [ ] Local storage and the source of truth; caching and eviction
- [ ] Offline behavior, sync and conflict handling; idempotency
- [ ] Background work: WorkManager / foreground services, with OS limits
- [ ] Performance (startup, scrolling, memory), battery and data usage
- [ ] Security and privacy (storage, network, permissions, PII), accessibility and RTL
- [ ] Observability (crashes, metrics, funnels) and rollout (flags, staged rollout, kill switch)

---

## Exercises

1. Do each problem under a 45-minute timer, drawing the client diagram, then compare with the answer.
2. Pick 2 problems and present them to a friend as a mock interview. Ask them to interrupt with "what
   if the network drops here?" and "what if the process is killed now?".
3. **Build a slice:** implement problem 1's sync (outbox + delta pull + version conflict) or problem
   6's analytics queue (persisted, batched, WorkManager upload) in MedicaLab.
4. Write a one-page design doc (file 03 template) for problem 4 using MedicaProf's real booking flow.
5. Add 3 more mobile problems on your own (offline maps, a messaging inbox with attachments, a
   calendar sync with Google Calendar) and write compact answers.

---

## Resources (with what you'll learn there)

### Books and guides
- **"Mobile System Design Interview"** (Manuel Barbero and Tjeerd in 't Veen, ByteByteGo)
  - The mobile interview framework and complete worked examples (news feed, chat, and more).
- **"Mobile System Design"** (github.com/weeeBox/mobile-system-design)
  - A free framework and example interviews with client diagrams and API design.
- **"System Design Interview" vol. 1–2** (Alex Xu)
  - Backend context for the mobile problems (chat, notifications, payments, proximity services).

### Official documentation
- **Guide to app architecture** and **Build an offline-first app** (developer.android.com)
  - The recommended layered architecture and offline sync patterns.
- **Paging 3 with RemoteMediator** (developer.android.com/topic/libraries/architecture/paging/v3-network-db)
  - Network + database paging for feeds.
- **Foreground service types and location** (developer.android.com/develop/background-work/services/fgs)
  - Rules for continuous location tracking.
- **Media3 ExoPlayer and downloads** (developer.android.com/media/media3)
  - Adaptive streaming, background playback and offline downloads.

### Articles and talks (search by exact title)
- **"Building a better feed"** / feed architecture posts (Instagram, Twitter/X, LinkedIn engineering blogs)
  - How large apps load, cache and render image feeds.
- **"How Uber handles real-time location"** (Uber Engineering) and similar ride-hailing posts
  - Location updates, batching and dispatch at scale.
- **Segment / Amplitude / Mixpanel SDK architecture posts** and their open-source Android SDKs
  - Real analytics SDK designs: queues, batching, retries and privacy controls.
- **"Feature Toggles (aka Feature Flags)"** (Pete Hodgson) and the **OpenFeature** specification (openfeature.dev)
  - Flag evaluation, providers and a vendor-neutral SDK standard.

---

## Checklist

- [ ] I've practiced all 7 problems under time pressure, before reading the answers
- [ ] I can design offline-first sync with outbox, delta pulls, tombstones and conflict handling
- [ ] I can design image feeds, location tracking, checkout and video playback with performance and battery in mind
- [ ] I can design mobile SDKs (analytics, feature flags) that never hurt the host app
- [ ] I use the mobile answer checklist and have done at least 2 mock interviews

## My notes

_Write your 5-line summary here after finishing the file._
