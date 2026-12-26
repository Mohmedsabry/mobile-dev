# PostgreSQL in Production

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 10 file 06 (database theory), file 02 (Ktor + Exposed)

## Why it matters

Phase 10 covered the theory. This file covers **running PostgreSQL for real**:
- schemas that evolve safely,
- queries that stay fast at a million rows,
- transactions that don't deadlock,
- backups you can actually restore,
- **time zones handled correctly**. For an appointment app, a time-zone bug means a patient
  arrives an hour late.

---

## 1. Setup, roles and schemas

### Local setup with Docker

```bash
docker run -d --name pg -e POSTGRES_PASSWORD=dev -e POSTGRES_DB=medicalab -p 5432:5432 \
  -v pgdata:/var/lib/postgresql/data postgres:17-alpine
psql "postgresql://postgres:dev@localhost:5432/medicalab"
```

Useful `psql` commands:
- `\dt` (tables), `\d appointments` (describe),
- `\di` (indexes), `\du` (roles),
- `\x` (expanded output), `\timing`,
- `\e` (edit the query in an editor).

### Roles and least privilege

```sql
-- Owner role runs migrations; the app role can only read/write data
CREATE ROLE medicalab_owner LOGIN PASSWORD '…';
CREATE ROLE medicalab_app   LOGIN PASSWORD '…';
CREATE ROLE medicalab_readonly LOGIN PASSWORD '…';          -- analytics / support

CREATE SCHEMA app AUTHORIZATION medicalab_owner;
GRANT USAGE ON SCHEMA app TO medicalab_app, medicalab_readonly;
ALTER DEFAULT PRIVILEGES FOR ROLE medicalab_owner IN SCHEMA app
  GRANT SELECT, INSERT, UPDATE, DELETE ON TABLES TO medicalab_app;
ALTER DEFAULT PRIVILEGES FOR ROLE medicalab_owner IN SCHEMA app
  GRANT SELECT ON TABLES TO medicalab_readonly;
REVOKE CREATE ON SCHEMA public FROM PUBLIC;
```

- The app **can't drop tables** even if compromised (SQL injection blast radius).
- **Schemas** are namespaces inside a database (`app`, `audit`, `reporting`). `search_path`
  controls name resolution.
- **Row-Level Security (RLS)** can enforce "a patient sees only their rows" in the database itself
  (`CREATE POLICY … USING (patient_id = current_setting('app.user_id')::uuid)`). It's powerful
  defense in depth, used heavily by Supabase.

---

## 2. Migrations with Flyway (or Liquibase)

```
src/main/resources/db/migration/
├── V1__create_clinics_doctors.sql
├── V2__create_patients_appointments.sql
├── V3__appointments_no_overlap_constraint.sql
├── V4__add_appointment_version.sql
└── R__reporting_views.sql                 ← repeatable: re-applied when its checksum changes
```

- Flyway records applied migrations in `flyway_schema_history` (version, checksum). **Never edit
  an applied migration.** Add a new one.
- Run migrations at app startup (simple) or as a **separate CI/CD step** before deploying
  (better for multiple instances: one runner, clear failures).
- **Liquibase:** changelogs in XML/YAML/SQL, with rollback support. Flyway is simpler and
  SQL-first.

### Zero-downtime migrations (expand → migrate → contract)
During a rolling deploy, **old and new app versions run at the same time** against the same
schema. Every migration must be compatible with both.

| Change | Safe approach |
|---|---|
| Add column | add **nullable** (or with a constant default: instant in PG 11+). Backfill in batches. Add `NOT NULL` later (use `CHECK … NOT VALID` then `VALIDATE`) |
| Rename column | add the new column → write to both → backfill → read from the new one → drop the old one (several deploys) |
| Drop column | stop reading it in the code first (deploy), then drop it in a later migration |
| Add index | **`CREATE INDEX CONCURRENTLY`** (doesn't block writes; can't run inside a transaction: mark the Flyway migration non-transactional) |
| Add foreign key | `ADD CONSTRAINT … NOT VALID`, then `VALIDATE CONSTRAINT` (less locking) |
| Change type | new column + backfill + switch, as with a rename |

- **Lock awareness:** `ALTER TABLE` takes an `ACCESS EXCLUSIVE` lock. If it waits behind a long
  query, **every other query queues behind it** and the app stalls. Always set:

```sql
SET lock_timeout = '3s';         -- fail the migration fast instead of stalling production
SET statement_timeout = '15min';
```

Tools like `squawk` lint migrations for dangerous operations in CI.

---

## 3. Indexing strategy and query optimization

### A workflow
1. **Find slow queries:** enable `pg_stat_statements` (total time, calls, mean time per query
   fingerprint) and `log_min_duration_statement = 250ms`. `auto_explain` logs plans of slow
   queries.
2. **Explain:** `EXPLAIN (ANALYZE, BUFFERS) <query>` shows actual times and rows, plus buffers
   read from cache vs disk.
3. **Fix:** an index, a query rewrite, or a data model change.
4. **Verify** with the plan again and with production-like data volumes.

```sql
-- Top queries by total time
SELECT round(total_exec_time) AS total_ms, calls, round(mean_exec_time, 1) AS mean_ms, left(query, 120)
FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 15;
```

### Examples for MedicaLab

```sql
-- 1) Doctor's day view: equality first, then range
CREATE INDEX CONCURRENTLY idx_appt_doctor_starts ON appointments (doctor_id, starts_at);

-- 2) Patient's upcoming list, only active ones (partial + covering)
CREATE INDEX CONCURRENTLY idx_appt_patient_upcoming ON appointments (patient_id, starts_at)
  INCLUDE (status, doctor_id) WHERE status = 'booked';

-- 3) Doctor search by name, case/accent-insensitive "contains" → trigram index
CREATE EXTENSION IF NOT EXISTS pg_trgm;
CREATE EXTENSION IF NOT EXISTS unaccent;
CREATE INDEX CONCURRENTLY idx_doctor_name_trgm ON doctors USING gin (full_name gin_trgm_ops);
SELECT * FROM doctors WHERE full_name ILIKE '%omar%';            -- can use the trigram index

-- 4) Keyset pagination (no OFFSET)
SELECT id, starts_at FROM appointments
WHERE doctor_id = $1 AND (starts_at, id) > ($2, $3)
ORDER BY starts_at, id LIMIT 20;                                   -- index on (doctor_id, starts_at, id)
```

### Common causes of slowness
- Missing index, or the wrong column order.
- A **function on an indexed column** (`WHERE date(starts_at) = …`: use a range instead, or an
  expression index).
- Implicit type casts (comparing `uuid` to `text`).
- `OFFSET` pagination at depth.
- `SELECT *` pulling big columns (TOASTed JSON or text).
- Stale statistics (`ANALYZE`). Table bloat (VACUUM falling behind).
- **N+1 queries from the ORM** (the app makes 200 fast queries = one slow page).
- Too many indexes on write-heavy tables.

### VACUUM and autovacuum
MVCC leaves **dead tuples** after updates and deletes (Phase 10, file 06). **Autovacuum** removes
them and updates statistics.
- Monitor `pg_stat_user_tables` (`n_dead_tup`, `last_autovacuum`).
- Tune per table for hot tables.
- Long-running transactions **block cleanup** (bloat). Watch `idle in transaction` sessions.
- **Transaction ID wraparound** is a real (rare) production emergency if vacuum never runs.

---

## 4. Transactions and isolation in practice

### Keep transactions short
- No network calls (FCM, payment APIs, SMS) **inside** a DB transaction. Locks stay held and pool
  connections stay busy. Use the **outbox** pattern (file 06).
- Set `idle_in_transaction_session_timeout = '30s'` to kill forgotten transactions.

### Booking: choose a concurrency strategy

```sql
-- A) Constraint (best): exclusion constraint from Phase 10 → catch SQLSTATE 23P01 → 409

-- B) Pessimistic: lock the slot row
BEGIN;
SELECT * FROM slots WHERE id = $1 FOR UPDATE;           -- second transaction waits here
-- check slot.taken = false
UPDATE slots SET taken = true WHERE id = $1;
INSERT INTO appointments (…) VALUES (…);
COMMIT;

-- C) Queue-like "claim one free item" without contention:
SELECT id FROM slots WHERE doctor_id = $1 AND starts_at = $2 AND NOT taken
ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED;              -- great for job queues in Postgres too

-- D) Serializable + retry
BEGIN ISOLATION LEVEL SERIALIZABLE; … COMMIT;            -- retry on SQLSTATE 40001
```

### Avoiding deadlocks
- **Lock rows in a consistent order** (for example, sort IDs before `SELECT … FOR UPDATE`).
- Keep transactions short, and avoid user think-time inside transactions.
- Postgres detects deadlocks (`deadlock_timeout`, default 1 s) and aborts one transaction with
  SQLSTATE `40P01`. **Retry** with backoff.
- Inspect locks with `pg_locks` joined to `pg_stat_activity`, and log them with
  `log_lock_waits = on`.

### Retry wrapper (Kotlin)

```kotlin
suspend fun <T> retryTx(maxAttempts: Int = 3, block: suspend () -> T): T {
    repeat(maxAttempts - 1) { attempt ->
        try { return block() } catch (e: SQLException) {
            if (e.sqlState !in setOf("40001", "40P01")) throw e          // serialization failure / deadlock only
            delay((50L shl attempt) + Random.nextLong(50))               // backoff + jitter
        }
    }
    return block()
}
```

---

## 5. Connections, replicas and backups

### Connection pooling
- Each Postgres connection is a **process** (~5–10 MB RAM plus overhead). `max_connections` is
  typically 100–500. **Ten app instances × a pool of 50 = 500 connections**, which can exhaust
  the database.
- App-side pools (HikariCP) should be **small** (10–20). Add **PgBouncer** (transaction pooling
  mode) in front of Postgres when many instances or serverless functions connect. Caveat:
  transaction mode breaks session features (session-level prepared statements in older versions,
  `SET`, advisory locks held across transactions).
- Managed alternatives: Cloud SQL Auth Proxy + connection limits, RDS Proxy, Supabase's
  Supavisor.

### Read replicas
- **Streaming replication** ships the WAL to replicas, which serve read-only queries
  (analytics, search, reports).
- **Replication lag** (usually milliseconds, sometimes seconds) means stale reads. For
  **read-your-writes** after booking, read from the primary (Phase 10, file 06 session
  guarantees).
- Failover: managed services (Cloud SQL HA, RDS Multi-AZ, Patroni self-hosted) promote a standby
  automatically.

### Backups and point-in-time recovery (PITR)
- **Logical backups:** `pg_dump` / `pg_restore`. Portable and per database. Fine for small DBs and
  migrations between versions. Slow for big ones.
- **Physical backups + WAL archiving:** base backups (`pg_basebackup`, pgBackRest, WAL-G) plus
  continuous WAL archiving let you **restore to any second** (for example, just before an
  accidental `DELETE` without a `WHERE`).
- Managed services do automated backups + PITR (set the retention: 7–35 days).
- **A backup you haven't restored is not a backup.** Schedule restore drills and measure:
  - **RPO** (how much data you can lose),
  - **RTO** (how long recovery takes).
- **Medical data:** encrypt backups, control access to them, and know your retention obligations.

---

## 6. JSONB, full-text search and time zones

### JSONB
```sql
ALTER TABLE doctors ADD COLUMN profile jsonb NOT NULL DEFAULT '{}';
UPDATE doctors SET profile = '{"languages":["ar","en","fr"],"education":[{"degree":"MD","school":"Cairo University"}]}' WHERE id = $1;

SELECT full_name FROM doctors WHERE profile @> '{"languages":["fr"]}';         -- containment
CREATE INDEX idx_doctor_profile ON doctors USING gin (profile jsonb_path_ops);  -- speeds up @>
SELECT profile->>'bio', jsonb_array_length(profile->'education') FROM doctors;
```

Use JSONB for **flexible, rarely-filtered attributes**. Keep core, queried, relational data in
columns (with constraints!).

### Full-text search
```sql
ALTER TABLE doctors ADD COLUMN search tsvector GENERATED ALWAYS AS (
  setweight(to_tsvector('simple', coalesce(full_name, '')), 'A') ||
  setweight(to_tsvector('english', coalesce(specialty, '')), 'B') ||
  setweight(to_tsvector('english', coalesce(profile->>'bio', '')), 'C')
) STORED;
CREATE INDEX idx_doctor_search ON doctors USING gin (search);

SELECT full_name, ts_rank(search, q) AS rank
FROM doctors, websearch_to_tsquery('english', 'pediatric cardiology') q
WHERE search @@ q ORDER BY rank DESC LIMIT 20;
```

- Arabic needs care: Postgres has no built-in Arabic stemmer in most builds, so use the `simple`
  configuration with normalization (remove diacritics, unify alef forms) or trigram search. For
  advanced multilingual search, use a dedicated engine (Meilisearch, Typesense, OpenSearch).

### Time zones (critical for appointments!)

**Rules:**
1. **Store instants as `timestamptz`** (Postgres stores UTC internally and converts on output per
   the session `TimeZone`). Never use `timestamp` (without a zone) for real moments.
2. **Store the clinic's IANA time zone** (`Africa/Cairo`, never "+02:00", because offsets change
   with DST and politics).
3. **Recurring schedules are local wall-clock times + a zone** ("Sundays 17:00–21:00
   Africa/Cairo"). Generate concrete slots by converting local times in that zone to instants
   **for each date**, so DST transitions are handled correctly.
4. Send **ISO-8601 with an offset or Z** over the API (`2026-12-20T15:00:00Z`). The app displays
   in the **clinic's zone** for appointments (not the phone's zone, since the patient may be
   traveling), and says so explicitly when they differ.
5. **DST edge cases:**
   - **Gap:** 00:00–00:59 may not exist on the spring-forward day.
   - **Overlap:** 23:00–23:59 may occur twice on the fall-back day.
   - Decide the policy (skip non-existent slots, take the earlier occurrence) and **test it**.
   - **Egypt reinstated DST in 2023** (last Friday of April to last Thursday of October), so
     this matters for MedicaProf. Keep tzdata up to date on servers (the JDK and OS) and phones.

```sql
-- Concrete instant for "2026-12-20 17:00 at the clinic"
SELECT ('2026-12-20 17:00'::timestamp AT TIME ZONE c.timezone) AS starts_at FROM clinics c WHERE c.id = $1;
-- Display an instant in the clinic's local time
SELECT starts_at AT TIME ZONE c.timezone AS local_start FROM appointments a JOIN clinics c ON c.id = a.clinic_id;
```

```kotlin
// Kotlin (java.time): generate a slot instant, DST-safe
val zone = ZoneId.of(clinic.timezone)
val local = LocalDateTime.of(date, schedule.startTime)
val zdt = ZonedDateTime.ofLocal(local, zone, null)       // gap → shifted forward; overlap → earlier offset
val rules = zone.rules
if (rules.getValidOffsets(local).isEmpty()) { /* the local time doesn't exist (DST gap): skip slot per policy */ }
val instant: Instant = zdt.toInstant()
```

---

## Pitfalls

1. The app connecting as a superuser or the table owner.
2. Editing applied migrations. Blocking `ALTER TABLE` without `lock_timeout`.
3. `CREATE INDEX` without `CONCURRENTLY` on big, live tables.
4. Network calls inside transactions. Long `idle in transaction` sessions.
5. Too many connections (big pools × many instances) without PgBouncer.
6. Reading your own writes from a lagging replica.
7. Untested backups.
8. `timestamp` without a zone, fixed offsets instead of IANA zones, and ignoring DST gaps and
   overlaps.

---

## Interview questions

1. How do you run schema migrations with zero downtime during rolling deploys?
2. How do you find and fix a slow query in production?
3. Why can a simple `ALTER TABLE` take down an application?
4. How do you prevent and handle deadlocks?
5. Why should connection pools be small? When do you need PgBouncer?
6. What are RPO and RTO? How does PITR work?
7. When should you use JSONB vs columns?
8. How do you store and display appointment times across time zones and DST?

---

## Exercises

1. **Flyway schema.** Create MedicaLab's schema in four or more migrations (with roles, constraints,
   the exclusion constraint, and indexes). Run them from Ktor startup and from a CI step.
2. **One million appointments.** Generate data with `generate_series` (realistic distributions:
   200 doctors, 50k patients, 2 years). Find three slow queries with `pg_stat_statements`, then
   optimize them with indexes or rewrites. Record before/after plans and timings.
3. **Time zones.** Implement slot generation for schedules in `Africa/Cairo` and
   `Europe/Paris`. Write tests for the DST gap and overlap days (2026 dates) and for a patient
   viewing from another zone.
4. **Backup drill.** Script `pg_dump` + restore into a fresh container, time it, and verify row
   counts. (Phase 12, file 01 automates and rotates it.)
5. **Zero-downtime rename.** Rename `appointments.notes` to `patient_notes` with
   expand/migrate/contract across three app versions running against it.

---

## Resources (with what you'll learn there)

### Official documentation
- **PostgreSQL documentation**: https://www.postgresql.org/docs/current/
  - Read: "Server Administration" (roles, routine vacuuming, backup and restore, high
    availability), "Performance Tips", "Indexes", "Full Text Search", "JSON Types",
    "Date/Time Types".
- **Using EXPLAIN**: https://www.postgresql.org/docs/current/using-explain.html
  - How to read plans, costs vs actual times, and the BUFFERS output.
- **pg_stat_statements**: https://www.postgresql.org/docs/current/pgstatstatements.html
  - Query statistics for finding your slowest and most frequent queries.
- **Continuous archiving and PITR**: https://www.postgresql.org/docs/current/continuous-archiving.html
  - Base backups + WAL archiving, and restoring to a point in time.
- **Explicit locking (lock modes table)**: https://www.postgresql.org/docs/current/explicit-locking.html
  - Which statements take which locks, and what conflicts with what.
- **Flyway**: https://documentation.red-gate.com/flyway and **PgBouncer**: https://www.pgbouncer.org/
  - Migration conventions and configuration; pooling modes and their feature limitations.

### Books
- **The Art of PostgreSQL** (Dimitri Fontaine)
  - Writing SQL as application code: data types, window functions, indexing, and data modeling
    with real examples.
- **PostgreSQL 16 Administration Cookbook** (Riggs, Ciolli, et al.)
  - Practical recipes: backups, replication, monitoring, performance, and security.
- **SQL Performance Explained** (Markus Winand) / https://use-the-index-luke.com/
  - How indexes really work and how to design them for your queries.

### Articles and tools (search by exact title)
- **"Zero-downtime Postgres migrations — the hard parts"**, GoCardless engineering blog
  - Lock queues during `ALTER TABLE`, and why `lock_timeout` saved them.
- **"PostgreSQL at Scale: Database Schema Changes Without Downtime"**, Braintree / PayPal
  engineering (Medium)
  - A detailed playbook of safe vs unsafe operations.
- **"Postgres Weekly"** newsletter: https://postgresweekly.com/
  - A curated weekly digest of Postgres articles, releases and tools.
- **squawk** (migration linter): https://squawkhq.com/ and **pgMustard / explain.dalibo.com**
  - Catch dangerous migrations in CI, and visualize EXPLAIN plans.
- **"Falsehoods programmers believe about time"**, Noah Sussman (blog post), and **"Storing UTC is
  not a silver bullet"**, Jon Skeet (blog)
  - Why future local events need the zone ID, not only UTC. Exactly the appointment case.
- **"Crunchy Data blog"**: https://www.crunchydata.com/blog
  - High-quality posts on Postgres internals, indexing, JSONB, PostGIS, and operations.

---

## Checklist

- [ ] I created roles with least privilege and versioned migrations
- [ ] I optimized three slow queries on 1M rows with evidence
- [ ] I can perform zero-downtime schema changes
- [ ] I tested a backup restore
- [ ] Appointment times are correct across zones and DST in my tests

## My notes

_Write your 5-line summary here after finishing the file._
