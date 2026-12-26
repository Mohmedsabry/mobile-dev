# Backend Fundamentals and API Design

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 5 file 01 (HTTP/REST from the client), Phase 10 files 05–06

## Why it matters

As a mobile developer you **consume** APIs every day. Many app problems are really API design
problems:
- screens that need five calls,
- inconsistent errors,
- pagination that skips items,
- no idempotency, so double bookings happen on retry.

Understanding the backend side makes you:
- a better API **consumer** (you know what to ask for),
- a credible voice in API reviews,
- able to build MedicaLab's backend yourself (Phases 11–13).

---

## 1. How a backend request is handled

```
Phone ──HTTPS──► DNS ─► CDN / WAF ─► Load balancer (TLS termination, health checks)
                                          │
                     ┌────────────────────┼────────────────────┐
                     ▼                    ▼                    ▼
               API instance 1       API instance 2       API instance 3      (stateless, horizontally scaled)
                     │  framework pipeline:
                     │  routing → auth middleware → validation → handler (controller)
                     │  → service (business rules) → repository → DB / cache / queue
                     ▼
            ┌────────────────┬──────────────┬─────────────────┐
            ▼                ▼              ▼                 ▼
       PostgreSQL        Redis cache     Message queue     External APIs (payments, SMS, FCM)
       (primary + replica)                (async jobs)
```

**Key ideas:**
- **Stateless services:** no user session in server memory. Any instance can serve any request,
  so you can scale by adding instances. State lives in the DB, cache, or the token itself.
- **Layers mirror your app** (Phase 4): handlers ≈ UI layer, services ≈ domain, repositories ≈
  data.
- **Middleware / plugins** handle cross-cutting concerns:
  - authentication,
  - request IDs,
  - logging,
  - CORS,
  - compression,
  - rate limiting,
  - error mapping.
- **Threading models:**
  - thread-per-request (classic Spring MVC/Tomcat),
  - event loop + coroutines (Ktor, Netty, WebFlux),
  - virtual threads (Java 21+: cheap threads making blocking code scale).

---

## 2. REST resource design

### Resources and URLs
```
GET    /v1/clinics                          list (filter, sort, paginate)
POST   /v1/clinics                          create → 201 + Location: /v1/clinics/{id}
GET    /v1/clinics/{clinicId}               read
PATCH  /v1/clinics/{clinicId}               partial update
PUT    /v1/clinics/{clinicId}               full replace (rare in practice)
DELETE /v1/clinics/{clinicId}               delete → 204

GET    /v1/doctors/{doctorId}/slots?date=2026-12-20        sub-resource
POST   /v1/appointments                                    book
POST   /v1/appointments/{id}/cancel                        action that doesn't fit CRUD (state transition)
GET    /v1/me/appointments?status=upcoming                 the current user's data
```

**Rules:**
- **Nouns, plural, lowercase, kebab-case** (`/medical-records`).
- **Hierarchy only for true ownership.** Avoid deep nesting beyond two levels.
- **Actions as sub-resources** (`/cancel`, `/reschedule`) when a state transition has its own rules.
  That's more honest than a `PATCH status=cancelled`, which hides business logic.
- **IDs:** opaque strings (UUID/ULID). Don't expose auto-increment IDs (they leak counts and
  enable enumeration attacks).

### Status codes that matter
| Code | When |
|---|---|
| 200 OK | success with a body |
| 201 Created | resource created (+ `Location`) |
| 202 Accepted | async processing started (report generation) |
| 204 No Content | success without a body (DELETE) |
| 400 Bad Request | malformed JSON or invalid parameters |
| 401 Unauthorized | **not authenticated** (missing or expired token) → the app refreshes the token |
| 403 Forbidden | authenticated but **not allowed** (a patient reading another's record) |
| 404 Not Found | doesn't exist (or hidden for security) |
| 409 Conflict | state conflict: **slot already booked**, version mismatch |
| 412 Precondition Failed | `If-Match` ETag mismatch (optimistic concurrency) |
| 422 Unprocessable Content | valid JSON but fails business validation |
| 429 Too Many Requests | rate limited (+ `Retry-After`) |
| 500 / 502 / 503 / 504 | server error / bad gateway / unavailable (+ `Retry-After`) / gateway timeout |

### Error format: RFC 9457 Problem Details

```json
HTTP/1.1 409 Conflict
Content-Type: application/problem+json

{
  "type": "https://api.medicalab.dev/problems/slot-unavailable",
  "title": "Slot is no longer available",
  "status": 409,
  "detail": "Dr. Omar's 10:00 slot on 2026-12-20 was booked by someone else.",
  "instance": "/v1/appointments",
  "code": "SLOT_UNAVAILABLE",
  "requestId": "req_01JF3K…",
  "errors": [ { "field": "slotId", "message": "already booked" } ]
}
```

**One consistent shape for all errors** lets the app map them in one place (Phase 5, file 02):
- a **machine-readable `code`** (the app switches on it: never parse the message),
- **localized messages are the client's job** (or the server localizes with `Accept-Language`),
- a `requestId` for support tickets,
- field errors for forms.

### Pagination
| Style | Request | Pros | Cons |
|---|---|---|---|
| Offset | `?page=3&size=20` or `?offset=40&limit=20` | simple, jump to page N | **skips or duplicates items when data changes**, slow at large offsets (`OFFSET 100000`) |
| **Cursor (keyset)** | `?limit=20&after=eyJzdGFydHNBdCI6…` | stable under inserts, fast (uses an index: `WHERE (starts_at, id) > (:a, :b)`) | no random page jumps |

```json
{ "items": [ … ], "nextCursor": "eyJzIjoiMjAyNi0xMi0yMFQxMDowMFoiLCJpIjoiYTEyMyJ9", "hasMore": true }
```

**Use cursors for mobile infinite lists** (Paging 3, Phase 5 file 05). The cursor is opaque
(base64 of the last sort key + ID), so the server can change its format.

### Filtering, sorting, sparse fields
- `GET /v1/doctors?specialty=cardiology&city=cairo&minRating=4&sort=-rating,name&fields=id,name,photoUrl`
- **Whitelist** sortable and filterable fields (never pass raw input into SQL).
- For complex search, use `POST /v1/doctors/search` with a JSON body.

### Versioning
- **URL versioning** (`/v1/`) is the simplest and most visible. It's common for public and mobile
  APIs.
- Header versioning (`Accept: application/vnd.medicalab.v2+json`) or date-based (Stripe:
  `Stripe-Version: 2024-06-20`).
- **Mobile reality: old app versions live for years.** Rules:
  - **additive changes only** within a version (new optional fields; clients ignore unknown
    fields: `ignoreUnknownKeys = true`),
  - never rename or remove fields, and never change types or meanings,
  - keep old versions until usage is negligible (track the `X-App-Version` header),
  - support a **forced-update** mechanism (Phase 9, file 03).

### Caching headers (the server side of Phase 5, file 04)
- `ETag` + `If-None-Match` → `304 Not Modified` (saves bandwidth).
- `Cache-Control: private, max-age=60` for user data. `public, max-age=86400` for specialties
  lists.
- `Vary: Accept-Language, Authorization` when responses depend on them.

---

## 3. Idempotency and rate limiting

### Idempotency
- **Safe methods** (GET, HEAD) change nothing. **Idempotent methods** (PUT, DELETE) give the same
  result if repeated.
- **POST is not idempotent.** If the network drops after the server booked the slot, the app's
  retry **books twice**.
- **Solution: idempotency keys** (as at Stripe):

```
POST /v1/appointments
Idempotency-Key: 6f1c2a9e-…            ← generated by the app once per user action, reused on retries
```

Server algorithm:
1. Look up the key (scoped per user) in an `idempotency_keys` table or Redis.
2. If found and completed → **return the stored response** (same status + body).
3. If found and in progress → `409` (concurrent duplicate).
4. If not found → insert the key as "in progress" (a unique constraint prevents races), process,
   store the response, mark it completed.
5. Expire keys after ~24 h.

The app's offline outbox (Phase 4, file 07) sends the same key on every retry. **This plus a DB
constraint gives you exactly-once booking semantics.**

### Rate limiting
Algorithms:
- **Fixed window** (100 requests per minute, counted per minute bucket): simple, but bursty at
  window edges.
- **Sliding window log/counter:** smoother.
- **Token bucket:** tokens refill at a rate R up to capacity B. Each request takes one token. It
  allows bursts up to B. **The most common.**
- **Leaky bucket:** processes at a constant rate (smooths traffic).

Implementation:
- per user / API key / IP, stored in **Redis** (atomic `INCR` + `EXPIRE`, or a Lua script for a
  token bucket), so all instances share the limits,
- respond `429` with `Retry-After`, plus `RateLimit-Limit` / `RateLimit-Remaining` /
  `RateLimit-Reset` headers (IETF draft),
- the app honors `Retry-After` with backoff (Phase 5, file 02),
- **stricter limits on sensitive endpoints:** login (credential stuffing), OTP sending (SMS cost
  attacks!), password reset.

---

## 4. GraphQL

```graphql
type Doctor { id: ID!  name: String!  specialty: Specialty!  rating: Float  clinics: [Clinic!]!  nextSlots(limit: Int = 3): [Slot!]! }
type Query  { doctor(id: ID!): Doctor   doctors(filter: DoctorFilter, first: Int, after: String): DoctorConnection! }
type Mutation { bookAppointment(input: BookInput!): BookPayload! }
type Subscription { slotUpdates(doctorId: ID!): Slot! }
```

```graphql
# The client asks for exactly what the screen needs — one round trip
query DoctorCard($id: ID!) {
  doctor(id: $id) { name specialty { name } rating clinics { name address } nextSlots(limit: 3) { startsAt } }
}
```

- **Schema** (typed contract) + **resolvers** (a function per field that fetches data).
- **Benefits:**
  - no over-fetching or under-fetching,
  - one request per screen (great on high-latency mobile networks),
  - strong typing with codegen (**Apollo Kotlin** generates Kotlin models from queries),
  - schema evolution with `@deprecated` instead of versions.
- **The N+1 problem:** fetching 20 doctors then resolving `clinics` per doctor = 1 + 20 queries.
  The fix is the **DataLoader** pattern: batch all `clinics` lookups in one tick into
  `WHERE doctor_id IN (…)` and cache per request.
- **Costs:**
  - HTTP caching is harder (everything is `POST /graphql`; use persisted queries + GET),
  - query complexity attacks (limit depth and cost),
  - errors come back as 200 with an `errors` array,
  - more server complexity.
- **When it beats REST:**
  - many clients with different data needs (mobile + web + partners),
  - deeply related data,
  - rapid UI iteration.
- **When REST is better:** simple CRUD, heavy caching needs, file uploads, a small team.
- **BFF (Backend for Frontend):** a thin server per client type that aggregates microservices
  into screen-shaped responses. It's an alternative to GraphQL for "one call per screen".

---

## 5. gRPC and Protocol Buffers

```protobuf
syntax = "proto3";
package medicalab.v1;

service AppointmentService {
  rpc GetSlots(GetSlotsRequest) returns (GetSlotsResponse);
  rpc Book(BookRequest) returns (Appointment);
  rpc WatchQueue(WatchQueueRequest) returns (stream QueueUpdate);   // server streaming
}

message BookRequest {
  string slot_id = 1;
  string patient_id = 2;
  string idempotency_key = 3;
  // field numbers are the wire contract — never reuse or change them; add new fields with new numbers
}
```

- **Protobuf:**
  - a binary, compact, fast-to-parse serialization (3–10× smaller than JSON),
  - schemas with **field numbers** that enable backward and forward compatibility,
  - code generation for Kotlin and Swift (**Wire** by Square is popular on Android).
- **gRPC:**
  - RPC over **HTTP/2**: unary, server streaming, client streaming, bidirectional streaming,
  - deadlines and cancellation built in,
  - excellent for **service-to-service** communication.
- **On mobile:**
  - works with grpc-kotlin / grpc-okhttp or Wire,
  - less debuggable (binary) than JSON,
  - browsers need gRPC-Web or **Connect** (by Buf), which also works nicely over plain HTTP.
- Use it when you need high-volume data, streaming, or tight contracts shared across many
  services. JSON REST stays the default for most mobile APIs.

---

## 6. API contracts with OpenAPI

```yaml
openapi: 3.1.0
info: { title: MedicaLab API, version: 1.0.0 }
servers: [ { url: https://api.medicalab.dev/v1 } ]
security: [ { bearerAuth: [] } ]
paths:
  /appointments:
    post:
      operationId: bookAppointment
      parameters:
        - { name: Idempotency-Key, in: header, required: true, schema: { type: string, format: uuid } }
      requestBody:
        required: true
        content: { application/json: { schema: { $ref: '#/components/schemas/BookRequest' } } }
      responses:
        '201': { description: Booked, content: { application/json: { schema: { $ref: '#/components/schemas/Appointment' } } } }
        '409': { $ref: '#/components/responses/Problem' }
        '422': { $ref: '#/components/responses/Problem' }
components:
  securitySchemes: { bearerAuth: { type: http, scheme: bearer, bearerFormat: JWT } }
  schemas:
    BookRequest:
      type: object
      required: [slotId]
      properties: { slotId: { type: string }, notes: { type: string, maxLength: 500 } }
    Appointment:
      type: object
      required: [id, doctorId, startsAt, status]
      properties:
        id: { type: string }
        doctorId: { type: string }
        startsAt: { type: string, format: date-time }
        status: { type: string, enum: [booked, cancelled, completed, no_show] }
  responses:
    Problem: { description: Error, content: { application/problem+json: { schema: { $ref: '#/components/schemas/Problem' } } } }
```

- **Design-first:** write the spec, review it with the mobile and web teams, then implement.
  **Code-first:** generate the spec from server annotations (Ktor OpenAPI plugins, springdoc).
- **Generate clients:** `openapi-generator` (Kotlin + Retrofit/Ktor + kotlinx.serialization) or
  **Fabrikt** / Kotlin-specific generators. Generated clients prevent drift, though many teams
  generate only models and hand-write the repository layer.
- **Tooling:**
  - Swagger UI / Redoc docs,
  - **Spectral** linting (naming rules),
  - **Prism** mock servers (mobile can start before the backend is ready),
  - **oasdiff** to detect breaking changes in CI,
  - contract tests.
- Enum caution: adding an enum value is a **breaking change for old clients** that do exhaustive
  `when`. Have the app map unknown values to `Unknown`.

---

## Pitfalls

1. Verbs in URLs (`/getDoctors`), inconsistent naming and casing.
2. 200 with `{"success": false}` for errors. Different error shapes per endpoint.
3. Offset pagination for feeds that change.
4. Non-idempotent POSTs with client retries (double bookings, double charges).
5. Breaking changes without versioning, while old apps live on.
6. Leaking internals: stack traces, SQL errors, sequential IDs.
7. No rate limits on OTP and login endpoints.
8. GraphQL without DataLoader or query cost limits.

---

## Interview questions

1. Walk through what happens on the server for `POST /v1/appointments`.
2. 401 vs 403? 400 vs 422? When do you use 409?
3. Offset vs cursor pagination: trade-offs, and how cursors are implemented.
4. How do you make a booking endpoint safe to retry?
5. How do you version an API used by mobile apps that can't be force-updated immediately?
6. Explain the token bucket algorithm. Where do you store counters in a multi-instance deployment?
7. REST vs GraphQL vs gRPC: when do you choose each for a mobile app?
8. What is the N+1 problem in GraphQL, and how does DataLoader fix it?
9. Why design-first OpenAPI? What can you generate from it?
10. What makes a good error response?

---

## Exercises

1. **MedicaLab OpenAPI spec.** Design auth (login, refresh, logout), clinics, doctors (search with
   cursor pagination), slots, and appointments (book with an idempotency key, cancel,
   reschedule). Lint it with Spectral.
2. **API review.** Take one real API that MedicaProf or Pro uses and write 5 concrete improvement
   proposals (error format, pagination, idempotency, field naming, versioning), each with a
   before/after and its impact on the app.
3. **Client generation.** Generate a Kotlin client (models + Retrofit or Ktor) from your spec with
   `openapi-generator`. Compare it with your hand-written DTOs.
4. **Mock server.** Run Prism against your spec and point a debug build of a tiny app at it.

---

## Resources (with what you'll learn there)

### Books
- **API Design Patterns** (JJ Geewax, Manning)
  - Resource-oriented design, naming, pagination, filtering, long-running operations,
    versioning, soft deletes, and batch operations. Based on Google's AIPs. **The best API design
    book.**
- **The Design of Web APIs, 2nd ed.** (Arnaud Lauret, Manning)
  - Designing user-friendly APIs from consumer goals, with OpenAPI throughout.
- **Production-Ready GraphQL** (Marc-André Giroux)
  - Schema design, N+1 and DataLoader, security, performance, and versioning in real GraphQL
    APIs.

### Official documentation and standards
- **Google API Improvement Proposals (AIPs)**: https://google.aip.dev/
  - Rules for resource names, standard methods, pagination (AIP-158), filtering (AIP-160), errors
    (AIP-193), and long-running operations. A complete style guide.
- **Microsoft REST API Guidelines**: https://github.com/microsoft/api-guidelines
  - Another detailed corporate style guide covering errors, pagination and versioning.
- **RFC 9457 Problem Details for HTTP APIs**: https://www.rfc-editor.org/rfc/rfc9457
  - The standard error format (obsoletes RFC 7807).
- **RFC 9110 HTTP Semantics**: https://www.rfc-editor.org/rfc/rfc9110
  - The definitive meanings of methods, status codes, and conditional requests.
- **OpenAPI Specification 3.1**: https://spec.openapis.org/oas/v3.1.0 and **OpenAPI Generator**: https://openapi-generator.tech/
  - The spec format, and the generators for Kotlin clients and servers.
- **GraphQL Learn**: https://graphql.org/learn/ and **Apollo Kotlin**: https://www.apollographql.com/docs/kotlin/
  - Schemas, queries, mutations, subscriptions, best practices (pagination, nullability), and the
    Kotlin client with codegen and a normalized cache.
- **gRPC docs**: https://grpc.io/docs/ and **Wire**: https://square.github.io/wire/
  - Service definitions, streaming, deadlines, and Square's protobuf library for Kotlin and
    Android.

### Articles (search by exact title)
- **"Designing robust and predictable APIs with idempotency"**, Brandur Leach (Stripe blog, 2017)
  - Why idempotency keys exist, and how Stripe implements them with retries and exponential
    backoff.
- **"Implementing Stripe-like Idempotency Keys in Postgres"**, Brandur Leach (brandur.org)
  - A complete, transaction-safe implementation with atomic phases and recovery points.
- **"APIs as infrastructure: future-proofing Stripe with versioning"**, Brandur Leach (Stripe blog)
  - Date-based versioning with compatibility layers, keeping old clients working forever.
- **"Scaling your API with rate limiters"**, Paul Tarjan (Stripe blog)
  - Four types of limiters (request rate, concurrency, fleet load shedding, worker utilization)
    and token buckets in Redis.
- **"Why we chose GraphQL"** / **"GraphQL at Airbnb"**, engineering blogs
  - Real trade-offs from teams that adopted GraphQL for mobile.
- **"Evolving API Pagination at Slack"**, Slack Engineering blog
  - Moving from offset to cursor pagination, and why.

---

## Checklist

- [ ] I can design REST resources, status codes and error formats confidently
- [ ] I wrote an OpenAPI spec for MedicaLab and generated a client
- [ ] I can implement idempotency keys and rate limiting
- [ ] I can compare REST, GraphQL and gRPC with trade-offs
- [ ] I reviewed a real API and proposed improvements

## My notes

_Write your 5-line summary here after finishing the file._
