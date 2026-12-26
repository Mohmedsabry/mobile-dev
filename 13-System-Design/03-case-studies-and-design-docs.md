# Case Studies and Writing Design Docs

> **Status:** ✅ Written in full · **Time:** ~8 hours · **Prerequisites:** files 01–02

## Why it matters

At senior level and above, **your designs live in documents**, not in your head. A good design doc:
- aligns people before code is written (the cheapest time to change direction),
- records why decisions were made (for the engineer who joins in two years),
- shows your judgment to the people deciding your promotion.

Case studies train the pattern library you draw from when you write those docs and when you face
interview problems.

---

## 1. Design doc structure

```markdown
# Design: Scaling MedicaLab to 1M users
Author: <you> · Reviewers: <backend lead>, <mobile lead>, <security> · Status: Draft → In review → Approved → Implemented
Last updated: 2026-12-19

## 1. Context and problem
What exists today, what's wrong or missing, with data. ("Booking p95 is 1.8 s at peak; 0.3% of bookings
fail with 5xx; the single VM has no failover; growth forecast is 10× in 12 months.")

## 2. Goals and non-goals
Goals (measurable): "p95 booking < 500 ms at 200 req/s peak", "99.9% monthly availability", "RPO ≤ 5 min, RTO ≤ 30 min".
Non-goals (explicitly out of scope): "multi-region active-active", "replacing the Android app's architecture".

## 3. Proposal (the design)
Architecture diagram (C4 container level), main flows (sequence diagrams), data model changes,
API changes, migration plan. Enough detail that a reviewer can find problems.

## 4. Alternatives considered
Each with pros/cons and why rejected. ("Kubernetes on GKE — rejected: ops cost for a 3-person team;
revisit when > 10 services.")

## 5. Cross-cutting concerns
Security & privacy (PHI, threat model delta), reliability (failure modes), observability (SLOs, dashboards),
performance, cost estimate, accessibility/i18n (for UI), compliance.

## 6. Risks and open questions
Known unknowns, with owners and how/when they'll be resolved.

## 7. Rollout plan
Phases, feature flags, migration steps (expand/contract), canary %, success metrics, rollback plan.

## 8. Timeline / milestones (optional)
```

**Writing tips:**
- **Lead with the problem and the decision.** Busy reviewers read the first page (pyramid
  principle, Phase 15 file 03).
- **Non-goals prevent scope creep** and endless review threads.
- **Alternatives prove you thought.** A doc with no alternatives looks like a decision looking for
  justification.
- Use **numbers** (estimates, budgets, SLOs) and **diagrams** (a picture of each main flow).
- Length: 3–10 pages. Longer means split it, or there's too much detail. Link to appendices.
- **Review process:** share early drafts with one or two people, then a wider async review with
  comment threads, and a short meeting only for unresolved points. Record the decision and update
  the status.
- **Variants:**
  - **RFCs** (open proposals for broad input),
  - **one-pagers** (small decisions),
  - Amazon's **six-pager narratives**,
  - Google's design docs,
  - Uber's / Stripe's RFC processes.

---

## 2. Architecture Decision Records (ADRs)

Short, immutable records of **one** significant decision each, kept in the repo
(`docs/adr/0007-use-postgres-exclusion-constraint-for-bookings.md`).

```markdown
# ADR 0007: Prevent double booking with a PostgreSQL exclusion constraint
Date: 2026-12-19 · Status: Accepted · Deciders: <names>

## Context
Concurrent booking requests for the same doctor/time can both pass the "slot free?" check (write skew).
We observed 3 double bookings in November. Bookings must never overlap for a doctor.

## Decision
Add `EXCLUDE USING gist (doctor_id WITH =, tstzrange(starts_at, ends_at) WITH &&) WHERE (status = 'booked')`.
The API maps SQLSTATE 23P01 to 409 SLOT_UNAVAILABLE. Clients show "slot just taken" and refresh slots.

## Alternatives
- SELECT … FOR UPDATE on slot rows: works only if every code path locks; slots table must exist for all times.
- SERIALIZABLE isolation + retry: correct but adds retries to all transactions in that path; harder to reason about.
- Application-level distributed lock (Redis): extra dependency and failure modes; DB remains unprotected.

## Consequences
+ Guarantee enforced by the database regardless of code path or client retries.
+ Simple application code.
− Requires btree_gist extension; Postgres-specific.
− Changing appointment durations needs care (ranges).
```

- **Status values:** Proposed, Accepted, Deprecated, Superseded by ADR-00xx. **Never edit
  accepted ADRs.** Supersede them.
- Templates: Michael Nygard's original (Context / Decision / Status / Consequences) and **MADR**
  (Markdown ADR, with options and pros/cons).
- Tools: `adr-tools`, Log4brains, or just markdown files plus a README index.
- **What deserves an ADR:**
  - choosing a framework or library (Ktor vs Spring, Coil vs Glide),
  - architectural patterns (an offline-first outbox),
  - data storage choices,
  - API style,
  - security decisions,
  - **things people will ask "why did we do this?" about**.

---

## 3. Case studies

Each one below is a compact answer outline. Practice expanding each to 45 minutes.

### A) A ride-hailing app (Uber/Careem-like)
- **Requirements:**
  - riders request rides, see nearby drivers, track the driver live, pay,
  - drivers go online, receive offers, navigate,
  - scale: millions of riders, hundreds of thousands of drivers, **location updates every 4 s**.
- **Estimates:** 300k online drivers / 4 s = **75k location writes/s**. That's the hot path.
- **Key components:**
  - **Location ingestion:** drivers send updates (over a persistent connection or batched HTTP) to
    a location service. Keep the **latest location in memory/Redis** (GEO commands, or a
    geospatial index by **geohash / H3 / S2 cells**). Persist the history asynchronously (a
    stream into cold storage) for trips and analytics.
  - **Matching (dispatch):** find candidate drivers in nearby cells (ETA-based, not just
    distance), offer to one or several, handle acceptance timeouts. Make it **consistent**: a
    driver gets only one active offer, so use an atomic state transition (Redis/DB with versioning).
  - **Trip service:** a state machine (requested → accepted → arrived → in progress → completed →
    paid) in a relational DB (strong consistency, auditability).
  - **Real-time updates to the rider:** WebSocket/SSE (or MQTT) pushing driver location (throttled
    to ~1–2 s), with push notifications for state changes.
  - **Pricing:** surge from supply/demand per cell (stream processing). **Payments:** a separate
    service with idempotency and an external PSP.
- **Mobile considerations:**
  - **battery** (location accuracy modes, foreground service for drivers),
  - connectivity loss (buffer location updates, reconcile the trip state on reconnect),
  - map rendering performance.
- **Trade-offs:**
  - geospatial index choice,
  - push frequency vs battery and cost,
  - regional sharding (a city is a natural partition),
  - eventual consistency for the location display vs strong consistency for the trip state.

### B) A video call system (doctor ↔ patient teleconsultation)
- **Requirements:** 1:1 calls (maybe small groups), a waiting room, recording optional (consent!),
  works on poor networks, E2E security expectations.
- **Architecture:**
  - **Signaling server** (WebSocket): exchanges SDP offers and answers and ICE candidates, and
    manages rooms and the waiting room.
  - **WebRTC media:**
    - peer-to-peer when possible,
    - NAT traversal via **STUN** (discover the public address),
    - fallback via **TURN** relays (about 10–20% of calls need TURN; it's expensive bandwidth),
    - see Phase 5, file 06.
  - **Group calls:** an **SFU** (Selective Forwarding Unit: each participant uploads once, and the
    SFU forwards streams. Mediasoup, Janus, LiveKit, Jitsi) instead of mesh (which doesn't scale
    past 3–4) or an MCU (mixing: CPU-heavy).
  - **Adaptive quality:** simulcast/SVC layers, bandwidth estimation, Opus audio with FEC, and
    **prioritizing audio over video** on bad networks.
  - **Recording:** server-side via the SFU, encrypted storage, explicit consent, and retention
    policies (medical-legal).
- **Mobile:**
  - CallStyle notifications / ConnectionService for incoming calls,
  - foreground service types (camera, microphone),
  - audio routing (Bluetooth, speaker),
  - picture-in-picture,
  - handling network switches (ICE restarts).
- **Build vs buy:** managed platforms (Twilio Video's retirement was announced and later reversed,
  so check current status; also Agora, Daily, LiveKit Cloud, Vonage) vs self-hosting an SFU + TURN
  (coturn). For a small team, **buy**, and make sure it's compliant.

### C) A notification system (multi-channel, at scale)
- **Requirements:**
  - send push, SMS, email and in-app notifications triggered by events (appointment booked,
    reminder, result available) or campaigns,
  - user preferences, quiet hours, localization,
  - rate limits,
  - no duplicates,
  - delivery tracking.
- **Architecture:**
  ```
  Producers (services, outbox events, scheduler) → Notification API/queue
    → Notification service: validate, dedupe (idempotency key per event+user+channel),
      load preferences & templates (localized ar/en/fr), apply quiet hours/rate limits/priority
    → Per-channel queues (push, sms, email) → channel workers → providers (FCM/APNs, SMS gateway, SES/SendGrid)
    → Delivery status callbacks/webhooks → status store → analytics; failures → retries → DLQ
  In-app inbox: notifications table per user + unread counts; synced to the app
  ```
- **Key points:**
  - **priorities** (transactional before marketing; separate queues so campaigns don't delay
    reminders),
  - **idempotency** (at-least-once queues),
  - **provider failover** (two SMS providers with a circuit breaker),
  - **token hygiene** (Phase 11, file 06),
  - **privacy** (no PHI in push or SMS bodies),
  - observability (sent, delivered, opened, failed per channel),
  - **scheduling** (reminders computed in the clinic's time zone),
  - cost control (SMS is expensive: prefer push, and use SMS as a fallback for critical messages).

### D) A booking system with double-booking prevention (MedicaLab's core)
- **Requirements:**
  - patients view doctors' availability and book, cancel, or reschedule,
  - clinics manage schedules and exceptions (holidays),
  - **no double booking**,
  - holds during checkout (optional payment),
  - reminders,
  - clinic time zones.
- **Data model:**
  - doctors, clinics, schedules (recurring local times + zone), schedule exceptions,
  - appointments (`starts_at`/`ends_at` as `timestamptz`, status, version),
  - optionally **materialized slots** (precomputed rows per slot) vs **computed availability**
    (schedule minus appointments, computed on read and cached).
- **Concurrency options:**
  1. **DB constraint** (an exclusion constraint on time ranges, or a unique `(doctor_id,
     slot_start)` with materialized slots). The DB guarantees correctness. **Recommended.**
  2. **Pessimistic lock** (`SELECT … FOR UPDATE` on the slot row). Correct if every path locks.
     Contention is limited to one slot.
  3. **Optimistic** (a version on the slot row; `UPDATE … WHERE version = ?`). Good with low
     contention.
  4. **Serializable isolation + retries.**
  5. **Distributed lock (Redis)**: avoid as the only protection (lock expiry and GC pauses can
     break it; see Kleppmann's "How to do distributed locking").
- **Holds:** a "reserve for 5 minutes during payment" `hold` row with `expires_at`, included in the
  constraint (status `held`). A job releases expired holds. Payment success converts the hold into
  a booking (idempotently).
- **Idempotency** for client retries (an `Idempotency-Key` header). The mobile client:
  - disables the button,
  - shows progress,
  - on 409, refreshes availability with a clear message,
  - stores the booking locally after success.
- **Read path scale:** availability is read-heavy. Cache computed availability per doctor/day with
  short TTLs and invalidate on booking/cancel. A slightly stale display is OK **because the write
  path is protected**.
- **Edge cases:**
  - DST days,
  - doctor schedule changes affecting existing bookings (notify patients, don't silently cancel),
  - clinic-initiated cancellations,
  - no-shows,
  - overbooking policies (some clinics *want* double booking for walk-in buffers: make it a
    configurable capacity per slot).

---

## 4. Diagrams: the C4 model and sequence diagrams

### C4 model (Simon Brown): zoom levels
1. **System context:** your system as one box, plus the users and external systems (patients,
   doctors, FCM, SMS provider, payment provider).
2. **Containers:** deployable or runnable units (Android app, iOS app, API service, worker,
   PostgreSQL, Redis, object storage).
3. **Components:** the major parts inside one container (booking module, auth module,
   repositories).
4. **Code:** class diagrams (rarely worth drawing by hand).

```mermaid
C4Container
title MedicaLab — Container diagram
Person(patient, "Patient", "Books appointments")
Person(doctor, "Doctor", "Manages schedule")
System_Boundary(ml, "MedicaLab") {
  Container(android, "Android app", "Kotlin, Compose", "Offline-first client")
  Container(api, "API", "Ktor on Cloud Run", "REST/JSON")
  Container(worker, "Worker", "Ktor job runner", "Reminders, outbox relay")
  ContainerDb(db, "PostgreSQL", "Cloud SQL", "Appointments, users, audit")
  ContainerDb(cache, "Redis", "Memorystore", "Availability cache, rate limits")
}
System_Ext(fcm, "Firebase Cloud Messaging")
Rel(patient, android, "Uses")
Rel(doctor, android, "Uses (Pro app)")
Rel(android, api, "HTTPS/JSON")
Rel(api, db, "SQL")
Rel(api, cache, "RESP")
Rel(worker, db, "SQL (jobs, outbox)")
Rel(worker, fcm, "HTTP v1")
```

### Sequence diagram (booking flow)

```mermaid
sequenceDiagram
  participant App as Android app
  participant API
  participant DB as PostgreSQL
  participant W as Worker
  participant FCM
  App->>API: POST /v1/appointments (Idempotency-Key, slotId)
  API->>DB: BEGIN; INSERT appointment; INSERT outbox; COMMIT
  alt overlap (23P01)
    DB-->>API: exclusion violation
    API-->>App: 409 SLOT_UNAVAILABLE
    App->>API: GET /v1/doctors/{id}/slots (refresh)
  else success
    API-->>App: 201 Created (appointment)
    W->>DB: claim outbox rows (SKIP LOCKED)
    W->>FCM: notify doctor
  end
```

- **Mermaid** renders in GitHub, GitLab and many markdown tools (and is diff-able in PRs).
  Alternatives: PlantUML, Structurizr (C4 as code), Excalidraw (hand-drawn style for interviews
  and whiteboards), draw.io / diagrams.net.
- **Diagram hygiene:**
  - a title and legend,
  - consistent shapes,
  - **label every arrow** (protocol + purpose),
  - one level of abstraction per diagram,
  - show the direction of dependencies or data flow.

---

## 5. Reviewing others' designs constructively

**What to look for (in order):**
1. **Problem and goals:** is the problem real and measured? Are the goals measurable? Do the
   non-goals make sense?
2. **Correctness:** does the design meet the requirements? Edge cases (time zones, retries,
   concurrency, partial failures)?
3. **Simplicity:** is there a simpler design that meets the goals? (The most valuable feedback.)
4. **Failure modes:** what happens when each dependency is slow or down? Data loss risks?
5. **Operability:** monitoring, alerting, migrations, rollback, on-call burden.
6. **Security and privacy:** threat model, PHI handling, authorization, audit.
7. **Cost and scale:** do the estimates hold? What breaks at 10×?
8. **Alternatives:** were the obvious ones considered fairly?

**How to comment:**
- Ask questions before asserting: "What happens if the outbox relay is down for an hour?" beats
  "This will lose events."
- Be specific and actionable, and offer alternatives.
- Label severity: **blocking** (must resolve before approval), **important**, **nit/optional**.
- Separate **preferences** from **problems**.
- Acknowledge good decisions (it reinforces them).
- Resolve long threads in a short call, then **write the outcome back into the doc**.
- **As an author:** don't defend. Clarify. Update the doc rather than replying only in comments.

---

## Pitfalls

1. Design docs written after the code (documentation, not design).
2. No non-goals (endless scope). No alternatives (no evidence of thinking).
3. Walls of text without diagrams or numbers.
4. Diagrams with unlabeled arrows and mixed abstraction levels.
5. ADRs never written, or edited after acceptance instead of superseded.
6. Reviews that nitpick formatting while missing failure modes.
7. Case-study answers that recite technologies without trade-offs.

---

## Interview questions

1. What goes into a good design doc? Why are non-goals important?
2. What's an ADR, and what decisions deserve one?
3. Design a ride-hailing system: how do you store and query driver locations at 75k updates/s?
4. Design a video consultation feature: P2P vs SFU, STUN/TURN, poor networks.
5. Design a notification system with priorities, preferences and no duplicates.
6. How do you prevent double booking? Compare four approaches.
7. Explain the C4 model levels.
8. How do you give feedback on a design you think is overcomplicated?

---

## Exercises

1. **Full design doc:** "Scaling MedicaLab to 1M users". Use the template: context with
   (simulated) data, goals and non-goals, a C4 container diagram, booking and reminder sequence
   diagrams, alternatives (Cloud Run vs GKE vs VM; read replicas vs caching), SLOs, a cost
   estimate, risks, and a rollout plan. Get one person to review it.
2. **Three ADRs** for decisions you already made in your real apps:
   - "Ship `newdesign` as a separate AAR via mavenLocal" (and the composite-build alternative),
   - "Use `ScaledDensity` to cap font scaling at 2.0",
   - "Offline-first outbox for appointment actions" (or another real decision).
   Write the honest consequences, including the binary-compatibility lesson.
3. **Double-booking design:** write a 2-page mini design doc comparing locking vs constraints vs
   serializable for slots, including holds during payment, and prove it with the concurrent test
   from Phase 11.
4. **Case-study practice:** do the ride-hailing and notification-system cases in 45 minutes each,
   drawing in Excalidraw, then compare with reference solutions.

---

## Resources (with what you'll learn there)

### Design docs and ADRs
- **"Design Docs at Google"**, Malte Ubl (industrialempathy.com, 2020)
  - What Google design docs contain, the review process, and when **not** to write one.
- **"Documenting Architecture Decisions"**, Michael Nygard (Cognitect blog, 2011)
  - The original ADR proposal and template.
- **ADR GitHub organization**: https://adr.github.io/ and **MADR**: https://adr.github.io/madr/
  - Templates, tooling, and examples.
- **"A Structured RFC Process"** / **"Scaling Engineering Teams via RFCs: Writing Things Down"**, Gergely Orosz (The Pragmatic Engineer, 2020)
  - How companies like Uber use RFCs, with templates.
- **"Writing for Engineers"**, Heinrich Hartmann, and **Google's Technical Writing courses**: https://developers.google.com/tech-writing
  - Clear technical writing fundamentals (free courses).

### Diagrams
- **The C4 model**: https://c4model.com/
  - Levels, notation, examples, and FAQs by Simon Brown.
- **Mermaid docs**: https://mermaid.js.org/
  - Flowcharts, sequence diagrams, C4 (experimental), and ER diagrams.
- **Structurizr**: https://structurizr.com/ and **Excalidraw**: https://excalidraw.com/
  - Diagrams-as-code for C4; quick hand-drawn diagrams for interviews.

### Case studies
- **System Design Interview Vol. 2** (Alex Xu, Sahn Lam): chapters on proximity service, nearby
  friends, Google Maps, payment system, and hotel reservation system (directly relevant to
  booking).
- **"How to do distributed locking"**, Martin Kleppmann (2016 blog post)
  - Why Redis-based locks (Redlock) can fail, and fencing tokens. Essential for the booking case.
- **"H3: Uber's Hexagonal Hierarchical Spatial Index"**, Uber Engineering blog (2018)
  - Geospatial indexing for ride-hailing.
- **"Real-time messaging"** (Slack Engineering) and **"Rearchitecting Uber's notification platform"** (search Uber Engineering)
  - Notification and real-time architectures in production.
- **WebRTC for the Curious** (free book): https://webrtcforthecurious.com/
  - Signaling, ICE/STUN/TURN, media, and data channels explained from first principles.
- **"Hotel reservation system design"** (ByteByteGo / System Design Interview Vol. 2)
  - Reservation concurrency, idempotency, and inventory: a close analogue of appointment booking.

### Reviewing
- **"Code Review Developer Guide"** (Google): https://google.github.io/eng-practices/review/
  - Written for code, but its principles (what to look for, how to write comments) apply to
    design reviews.
- **"How to give feedback on a design doc"** / **"Reviewing design docs"**, engineering blogs (e.g., The Pragmatic Engineer, LeadDev)
  - Practical review heuristics and etiquette.

---

## Checklist

- [ ] I wrote a full design doc and had it reviewed
- [ ] I wrote three ADRs for real decisions
- [ ] I can present four case studies with trade-offs
- [ ] I draw clear C4 and sequence diagrams (Mermaid/Excalidraw)
- [ ] I review designs with structured, constructive feedback

## My notes

_Write your 5-line summary here after finishing the file._
