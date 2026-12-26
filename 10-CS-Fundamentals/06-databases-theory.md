# Database Theory

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 5 file 03 (Room and SQLite)

## Why it matters

You use databases on both sides: **SQLite/Room on the device** and **PostgreSQL (or similar) on the
backend** (Phases 11–13). Data modeling decisions last for years and are expensive to change.
Bugs like "two patients booked the same slot" or "the balance went negative" are **transaction
isolation** problems. Knowing the theory lets you:
- design schemas well,
- write efficient queries,
- talk confidently with backend engineers.

---

## 1. The relational model

- **Relation (table)** = a set of **tuples (rows)** with named, typed **attributes (columns)**.
- **Keys:**
  - **Primary key:** uniquely identifies a row (natural, like a national ID, or **surrogate**,
    like UUID/auto-increment; surrogates are usually preferred).
  - **Foreign key:** references another table's key. It enforces **referential integrity** (no
    appointment for a non-existent doctor). Actions: `ON DELETE CASCADE / SET NULL / RESTRICT`.
  - **Candidate / unique keys:** other unique columns (`UNIQUE(email)`).
- **Constraints:** `NOT NULL`, `CHECK (fee >= 0)`, `UNIQUE`, `FOREIGN KEY`, and **exclusion
  constraints** (Postgres: prevent overlapping time ranges!).
- **Relational algebra** (the theory behind SQL): selection (WHERE), projection (SELECT columns),
  join, union, difference, and aggregation.

---

## 2. Normalization

The goal is to **eliminate redundancy and update anomalies**. Each fact is stored once.

### Anomalies in an unnormalized table

| appointment_id | patient_name | patient_phone | doctor_name | doctor_specialty | clinic_address | start_at |
|---|---|---|---|---|---|---|
| a1 | Sara | 0101… | Dr. Omar | Cardiology | 12 Nile St | … |
| a2 | Sara | 0101… | Dr. Omar | Cardiology | 12 Nile St | … |

- **Update anomaly:** Dr. Omar changes specialty, so every row must be updated (miss one and the
  data is inconsistent).
- **Insertion anomaly:** you can't add a new doctor without an appointment.
- **Deletion anomaly:** deleting Sara's only appointment loses Sara's phone number.

### Normal forms
| Form | Rule | In plain words |
|---|---|---|
| **1NF** | atomic values, no repeating groups | no `"cardio,derma"` lists in a column, no `phone1, phone2, phone3` columns |
| **2NF** | 1NF + no **partial dependency** on part of a composite key | in `(doctor_id, clinic_id) → clinic_address`, the address depends only on `clinic_id`, so move it to `clinics` |
| **3NF** | 2NF + no **transitive dependency** (non-key → non-key) | `appointment → doctor_id → doctor_specialty`: specialty belongs in `doctors` |
| **BCNF** | every determinant is a candidate key | a stricter 3NF. Matters with overlapping candidate keys |
| 4NF / 5NF | multi-valued and join dependencies | rarely needed in app work |

"Every non-key attribute depends on **the key, the whole key, and nothing but the key** (so help me
Codd)."

### A normalized booking schema

```sql
CREATE TABLE clinics (
  id          UUID PRIMARY KEY,
  name        TEXT NOT NULL,
  address     TEXT NOT NULL,
  timezone    TEXT NOT NULL                      -- e.g., 'Africa/Cairo'
);

CREATE TABLE doctors (
  id          UUID PRIMARY KEY,
  full_name   TEXT NOT NULL,
  specialty   TEXT NOT NULL
);

CREATE TABLE doctor_clinics (                     -- many-to-many
  doctor_id   UUID REFERENCES doctors(id) ON DELETE CASCADE,
  clinic_id   UUID REFERENCES clinics(id) ON DELETE CASCADE,
  fee_cents   INTEGER NOT NULL CHECK (fee_cents >= 0),
  PRIMARY KEY (doctor_id, clinic_id)
);

CREATE TABLE schedules (                          -- weekly working hours
  id          UUID PRIMARY KEY,
  doctor_id   UUID NOT NULL,
  clinic_id   UUID NOT NULL,
  weekday     SMALLINT NOT NULL CHECK (weekday BETWEEN 1 AND 7),
  start_time  TIME NOT NULL,
  end_time    TIME NOT NULL CHECK (end_time > start_time),
  FOREIGN KEY (doctor_id, clinic_id) REFERENCES doctor_clinics(doctor_id, clinic_id)
);

CREATE TABLE patients (
  id          UUID PRIMARY KEY,
  full_name   TEXT NOT NULL,
  phone       TEXT NOT NULL UNIQUE,
  birth_date  DATE
);

CREATE TABLE appointments (
  id          UUID PRIMARY KEY,
  doctor_id   UUID NOT NULL REFERENCES doctors(id),
  clinic_id   UUID NOT NULL REFERENCES clinics(id),
  patient_id  UUID NOT NULL REFERENCES patients(id),
  starts_at   TIMESTAMPTZ NOT NULL,               -- an instant (UTC internally)
  ends_at     TIMESTAMPTZ NOT NULL CHECK (ends_at > starts_at),
  status      TEXT NOT NULL CHECK (status IN ('booked','cancelled','completed','no_show')),
  version     INTEGER NOT NULL DEFAULT 0,         -- optimistic concurrency
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
CREATE INDEX idx_appt_doctor_start ON appointments (doctor_id, starts_at);
CREATE INDEX idx_appt_patient_start ON appointments (patient_id, starts_at DESC);

-- PostgreSQL: make double-booking impossible at the database level
CREATE EXTENSION IF NOT EXISTS btree_gist;
ALTER TABLE appointments ADD CONSTRAINT no_overlap
  EXCLUDE USING gist (doctor_id WITH =, tstzrange(starts_at, ends_at) WITH &&)
  WHERE (status = 'booked');
```

### When to denormalize
Normalization optimizes **writes and consistency**. Reads may need many joins. Denormalize
deliberately when:
- **read performance** dominates and joins are measured to be slow (precomputed
  `doctor.rating_avg`, `review_count`),
- **historical snapshots** must not change (store `fee_cents` **on the appointment** at booking
  time, because the doctor's fee may change later, but the invoice must not),
- **mobile local caches** (Room): flattening for fast list rendering is fine, since the server
  remains the source of truth,
- **analytics / data warehouses** (star schemas).

Keep denormalized data in sync with triggers, application logic, or materialized views, and
document why.

---

## 3. SQL deep dive

### Joins

```sql
-- INNER: only matching rows
SELECT a.id, d.full_name, a.starts_at
FROM appointments a JOIN doctors d ON d.id = a.doctor_id;

-- LEFT: all doctors, even with no appointments (NULLs on the right)
SELECT d.full_name, COUNT(a.id) AS upcoming
FROM doctors d LEFT JOIN appointments a ON a.doctor_id = d.id AND a.starts_at > now()
GROUP BY d.id, d.full_name;           -- note: condition in ON (not WHERE) keeps doctors with zero
```

There's also `RIGHT`, `FULL OUTER` (rare), `CROSS` (Cartesian product), and **self-join** (rows
related to rows in the same table). A **semi-join** is `WHERE EXISTS (…)`, and an **anti-join** is
`WHERE NOT EXISTS (…)` ("patients with no appointment in the last year").

### Aggregates

```sql
SELECT d.specialty, COUNT(*) AS appts, AVG(dc.fee_cents) / 100.0 AS avg_fee
FROM appointments a
JOIN doctors d ON d.id = a.doctor_id
JOIN doctor_clinics dc ON dc.doctor_id = a.doctor_id AND dc.clinic_id = a.clinic_id
WHERE a.status = 'completed' AND a.starts_at >= date_trunc('month', now())
GROUP BY d.specialty
HAVING COUNT(*) >= 10                  -- filter groups (WHERE filters rows before grouping)
ORDER BY appts DESC;
```

**Logical order of evaluation:** `FROM/JOIN → WHERE → GROUP BY → HAVING → SELECT → DISTINCT →
ORDER BY → LIMIT`. That's why you can't use a SELECT alias in WHERE.

### Subqueries and CTEs

```sql
WITH monthly AS (                                       -- CTE: readable named subquery
  SELECT doctor_id, date_trunc('month', starts_at) AS month, COUNT(*) AS n
  FROM appointments WHERE status = 'completed'
  GROUP BY 1, 2
)
SELECT * FROM monthly WHERE n > (SELECT AVG(n) FROM monthly);   -- scalar subquery
```

**Recursive CTEs** traverse hierarchies (referral chains, category trees, org charts):

```sql
WITH RECURSIVE chain AS (
  SELECT id, referred_by, 1 AS depth FROM patients WHERE id = :patient
  UNION ALL
  SELECT p.id, p.referred_by, c.depth + 1 FROM patients p JOIN chain c ON p.id = c.referred_by
)
SELECT * FROM chain;
```

### Window functions (aggregates without collapsing rows)

```sql
-- Each patient's appointments numbered, plus gap since their previous visit
SELECT patient_id, starts_at,
       ROW_NUMBER() OVER (PARTITION BY patient_id ORDER BY starts_at)              AS visit_no,
       starts_at - LAG(starts_at) OVER (PARTITION BY patient_id ORDER BY starts_at) AS gap_since_last
FROM appointments WHERE status = 'completed';

-- Top 3 doctors by bookings in each specialty
SELECT * FROM (
  SELECT d.specialty, d.full_name, COUNT(*) AS n,
         RANK() OVER (PARTITION BY d.specialty ORDER BY COUNT(*) DESC) AS rnk
  FROM appointments a JOIN doctors d ON d.id = a.doctor_id
  GROUP BY d.specialty, d.id, d.full_name
) t WHERE rnk <= 3;

-- Running total of revenue per day
SELECT day, revenue, SUM(revenue) OVER (ORDER BY day) AS cumulative FROM daily_revenue;
```

Window functions:
- `ROW_NUMBER`, `RANK`, `DENSE_RANK`, `NTILE`,
- `LAG`/`LEAD`, `FIRST_VALUE`/`LAST_VALUE`,
- `SUM`/`AVG`/`COUNT` `OVER (…)`, with frames
  (`ROWS BETWEEN 6 PRECEDING AND CURRENT ROW` gives 7-day moving averages).

SQLite supports window functions (3.25+), so you can use them in Room `@Query`s.

### NULL semantics (a common bug source)
- `NULL = NULL` is **unknown** (not true). Use `IS NULL` / `IS DISTINCT FROM`.
- `COUNT(*)` counts rows, while `COUNT(col)` skips NULLs.
- `NOT IN (subquery containing NULL)` returns no rows. Prefer `NOT EXISTS`.

---

## 4. Indexes

### B-tree indexes (the default)
- A balanced tree with **high fan-out** (hundreds of keys per node), so millions of rows need only
  3–4 levels, meaning 3–4 page reads. **B+trees** keep all values in linked leaves, so range scans
  are efficient.
- They support `=`, `<`, `>`, `BETWEEN`, `ORDER BY`, and prefix `LIKE 'abc%'`.
- **Composite index `(a, b, c)`** works for `WHERE a`, `WHERE a AND b`, `WHERE a AND b AND c`, and
  `WHERE a ORDER BY b`, but **not** `WHERE b` alone (the leftmost-prefix rule). Put equality
  columns first, then range or sort columns.
- **Covering index:** contains all the columns a query needs, so there's no table lookup
  ("index-only scan"). Postgres: `CREATE INDEX … INCLUDE (status)`.
- **Partial index:** indexes only some rows: `CREATE INDEX … WHERE status = 'booked'`
  (smaller and faster).
- **Expression index:** `CREATE INDEX ON patients (lower(email))`.

### Other index types
- **Hash** (equality only),
- **GIN** (arrays, JSONB, full-text search),
- **GiST** (ranges, geometry: PostGIS for "clinics near me"),
- **BRIN** (huge append-only tables ordered by time).

### Costs
Every index slows down writes (it must be maintained) and uses disk and memory. **Index for your
actual query patterns.** Find them with `EXPLAIN ANALYZE` and slow query logs
(`pg_stat_statements`).

### Query plans

```sql
EXPLAIN ANALYZE
SELECT * FROM appointments WHERE doctor_id = '…' AND starts_at BETWEEN '2026-12-20' AND '2026-12-21';
-- Index Scan using idx_appt_doctor_start on appointments (cost=0.43..8.45 rows=3) (actual time=0.02..0.03 rows=3)
-- vs Seq Scan on appointments … (actual time=0.01..120.5 rows=3)  ← missing index
```

Read the plan for:
- scan types (Seq Scan, Index Scan, Index Only Scan, Bitmap Heap Scan),
- join strategies (Nested Loop, Hash Join, Merge Join),
- **estimated vs actual rows** (a big mismatch means stale statistics → run `ANALYZE`),
- the slowest nodes.

---

## 5. Transactions

### ACID
- **Atomicity:** all or nothing. A failure mid-transaction rolls back everything (book the slot
  **and** charge the fee, or neither).
- **Consistency:** a transaction moves the DB from one valid state to another (constraints hold).
- **Isolation:** concurrent transactions don't see each other's intermediate states. **How much**
  they're isolated depends on the isolation level.
- **Durability:** committed data survives crashes (the write-ahead log, fsync).

### Concurrency anomalies

| Anomaly | What happens | Example |
|---|---|---|
| **Dirty read** | reading uncommitted data from another transaction | showing a booking that's later rolled back |
| **Non-repeatable read** | reading the same row twice gives different values | the fee changes between two reads in one report |
| **Phantom read** | re-running a range query returns new rows | "count bookings for 10:00" changes mid-transaction |
| **Lost update** | two read-modify-write cycles overwrite each other | two receptionists edit the same appointment notes, and one edit is lost |
| **Write skew** | two transactions read overlapping data, then write different rows, violating an invariant | two patients each check "slot free?" (yes), and both insert a booking → **double booking** |

### Isolation levels (SQL standard)

| Level | Dirty read | Non-repeatable read | Phantom | Notes |
|---|---|---|---|---|
| Read uncommitted | possible | possible | possible | Postgres treats it as Read Committed |
| **Read committed** | ✗ | possible | possible | **Postgres default**. Each statement sees committed data |
| Repeatable read | ✗ | ✗ | possible (standard) / ✗ in Postgres (snapshot) | Postgres: snapshot isolation. Still allows **write skew** |
| **Serializable** | ✗ | ✗ | ✗ | as if transactions ran one at a time. Postgres uses SSI (aborts conflicting transactions, so **you must retry**) |

**SQLite** is effectively serializable for writes (one writer at a time). With WAL, readers see a
consistent snapshot.

### Preventing double booking (write skew), several ways
1. **A database constraint** (best when possible): the Postgres exclusion constraint above, or a
   `UNIQUE(doctor_id, slot_start)` for fixed slots. The DB rejects the second insert, period.
2. **Pessimistic locking:** `SELECT … FROM slots WHERE id = :slot FOR UPDATE` locks the slot row.
   The second transaction waits, then sees it taken.
3. **Serializable isolation + retry on serialization failure** (SQLSTATE 40001).
4. **Optimistic concurrency** (a version column) for updates:

```sql
UPDATE appointments SET notes = :notes, version = version + 1
WHERE id = :id AND version = :expected_version;
-- 0 rows updated → someone else changed it → reload and merge / return 409 Conflict (Phase 4 file 07)
```

### Locking vs MVCC
- **Lock-based concurrency:** readers and writers block each other with shared and exclusive locks.
- **MVCC (Multi-Version Concurrency Control):** writers create **new row versions**, and readers
  see a **snapshot** without blocking writers. Postgres, Oracle and MySQL InnoDB all use MVCC.
  Postgres needs **VACUUM** to clean up old versions (bloat if neglected).
- **Deadlocks** happen in databases too. The DB detects them and aborts one transaction, so retry.
  Access rows in a consistent order.

---

## 6. NoSQL families

| Family | Model | Examples | Good for | Weak at |
|---|---|---|---|---|
| **Key-value** | key → opaque value | Redis, DynamoDB (also document-ish), Memcached | caching, sessions, rate limiting, counters, queues | queries by value, relations |
| **Document** | JSON-like documents, nested | MongoDB, Firestore, Couchbase | flexible schemas, aggregates read together (a chat thread with messages) | multi-document transactions (improving), joins |
| **Wide-column** | rows with dynamic columns, partitioned | Cassandra, ScyllaDB, Bigtable, HBase | huge write volumes, time series, known query patterns | ad-hoc queries, strong consistency (tunable) |
| **Graph** | nodes + edges + properties | Neo4j, Neptune | relationships (referrals, recommendations, fraud rings) | bulk analytics, simple CRUD |
| **Time-series** | timestamped measurements | TimescaleDB, InfluxDB | metrics, vitals from wearables | general queries |
| **Search** | inverted indexes | Elasticsearch/OpenSearch, Meilisearch | full-text and fuzzy search ("doctors near me who speak French") | source of truth |

**Firestore** (common in mobile apps) is a document DB with **offline sync** built into the SDKs,
security rules, and realtime listeners. It's great for chat-like features, but query limitations
and cost per read/write need careful design.

**Default choice for most backends: PostgreSQL** (relational + JSONB + full-text + PostGIS +
extensions). Add Redis for caching and queues and a search engine when needed. Choose NoSQL for
specific scale or shape reasons, not fashion.

---

## 7. CAP theorem and consistency models

### CAP
In a distributed system, when a **network partition (P)** happens, you must choose between:
- **Consistency (C):** every read sees the latest write (or an error),
- **Availability (A):** every request gets a (non-error) response, possibly stale.

**Partitions are inevitable**, so the real choice is **CP vs AP** during partitions.
- CP: Spanner, etcd/ZooKeeper, HBase, MongoDB with majority writes. They refuse requests rather
  than serve stale data.
- AP: Cassandra and DynamoDB (default settings), DNS. They serve possibly stale data and reconcile
  later.

**PACELC** extends it: **if Partition, choose A or C; Else (normal operation), choose Latency or
Consistency.** Even without partitions, stronger consistency costs latency (coordination).

### Consistency models (strongest → weakest)
- **Linearizability (strong):** operations appear instant, in real-time order. Like a single copy.
- **Sequential consistency:** a single global order consistent with each client's order (not real
  time).
- **Causal consistency:** causally related operations are seen in order (a reply after its
  message), while concurrent ones can differ.
- **Read-your-writes, monotonic reads** (session guarantees): **very relevant to mobile**. After
  a user books, their next read must show the booking, even if served by a replica.
- **Eventual consistency:** replicas converge if writes stop. There's no guarantee of when.

### Mobile connection
**Your offline-first app is a distributed system.** The phone is a replica that can be partitioned
(offline) for hours. You chose **availability** (work offline), so you need **conflict resolution**
(LWW, versioning, CRDTs: Phase 4, file 07). CAP explains why there's no free lunch.

---

## Pitfalls

1. Unnormalized schemas with duplicated facts that drift apart.
2. Storing local times without zones, or using `TIMESTAMP` instead of `TIMESTAMPTZ` for instants.
3. Money as floating point (use integer cents or `NUMERIC`).
4. Missing foreign keys and constraints ("the app validates it").
5. Check-then-insert booking logic without constraints or locks (double booking).
6. Indexes on everything (slow writes) or nothing (slow reads).
7. `NOT IN` with NULLs, conditions in WHERE turning LEFT JOINs into INNER JOINs.
8. Not retrying on serialization failures or deadlocks.
9. Choosing NoSQL "for scale" without known access patterns.

---

## Interview questions

1. What problems does normalization solve? Explain 1NF, 2NF and 3NF with examples.
2. When would you denormalize? Give a booking-domain example.
3. INNER vs LEFT JOIN? Why does a WHERE condition on the right table change a LEFT JOIN?
4. What are window functions? Write "top 3 doctors per specialty".
5. How does a B-tree index work? What's a composite index, and the leftmost-prefix rule?
6. Explain ACID and the isolation levels with anomalies.
7. How would you prevent double booking? Compare three approaches.
8. Optimistic vs pessimistic locking?
9. What is MVCC?
10. Explain CAP and PACELC. How does CAP relate to offline-first mobile apps?

---

## Exercises

1. **Schema design.** Design a normalized schema for clinics, doctors, schedules, patients and
   appointments (start from the one above). Justify each constraint and one denormalization.
2. **15 SQL queries** (PostgreSQL locally via Docker, or SQLite) of increasing difficulty:
   1. today's appointments for a doctor,
   2. count per status,
   3. doctors with no appointments this week (anti-join),
   4. revenue per clinic per month,
   5. patients with more than 3 no-shows,
   6. average lead time between booking and appointment,
   7. top 3 doctors per specialty (window),
   8. gap since previous visit (LAG),
   9. 7-day moving average of bookings,
   10. busiest hour of the week,
   11. first visit per patient (ROW_NUMBER),
   12. retention: patients returning within 30 days,
   13. free slots per doctor (generate_series + anti-join),
   14. a recursive referral chain,
   15. find overlapping appointments (a self-join on range overlap).
3. **Lost update and write skew.** In two `psql` sessions, demonstrate a lost update at READ
   COMMITTED and a double booking under REPEATABLE READ. Fix them with a version column, `FOR
   UPDATE`, and an exclusion constraint.
4. **EXPLAIN ANALYZE.** Load 1M fake appointments (`generate_series`), run the doctor-day query
   without and with the composite index, and compare plans and timings.

---

## Resources (with what you'll learn there)

### Books
- **Designing Data-Intensive Applications, 2nd ed.** (Martin Kleppmann, Chris Riccomini)
  - Storage engines (B-trees vs LSM-trees), replication, partitioning, **transactions and isolation
    anomalies (chapter 7, essential)**, consistency and consensus, batch and stream processing.
    **The most important book for backend and system design.**
- **Database System Concepts, 7th ed.** (Silberschatz, Korth, Sudarshan)
  - The classic textbook: relational model, normalization theory, indexing, query processing,
    transactions and recovery.
- **SQL Performance Explained** (Markus Winand) / **https://use-the-index-luke.com/**
  - Indexing explained for developers: B-trees, composite indexes, sorting, partial results. Free
    online.
- **Learning SQL, 3rd ed.** (Alan Beaulieu)
  - A clear introduction to SQL including window functions and analytic queries.

### Official documentation
- **PostgreSQL documentation**: https://www.postgresql.org/docs/current/
  - Read: "Tutorial", "Queries" (joins, CTEs), "Window Functions", "Indexes" (types, multicolumn,
    partial, covering), "Concurrency Control" (MVCC, isolation levels, explicit locking),
    "Performance Tips" (EXPLAIN).
- **PostgreSQL: Transaction Isolation**: https://www.postgresql.org/docs/current/transaction-iso.html
  - Exactly which anomalies each level prevents in Postgres, and serialization failures.
- **PostgreSQL: Exclusion constraints / range types**: https://www.postgresql.org/docs/current/rangetypes.html
  - Preventing overlapping bookings with `EXCLUDE USING gist`.
- **SQLite: Window functions**: https://www.sqlite.org/windowfunctions.html and **Query planner**: https://www.sqlite.org/queryplanner.html
  - Window functions in SQLite (usable in Room) and how SQLite chooses indexes.

### Articles and interactive (search by exact title)
- **"A Critique of ANSI SQL Isolation Levels"**, Berenson et al. (1995 paper)
  - Why the standard's definitions are ambiguous. Introduces snapshot isolation and write skew.
- **"Jepsen analyses"**: https://jepsen.io/analyses
  - Real distributed databases tested for consistency claims. Eye-opening about guarantees vs
    reality.
- **"Consistency models"**, Jepsen: https://jepsen.io/consistency
  - A clickable map of consistency models with clear definitions.
- **"PACELC theorem"**, Daniel Abadi ("Consistency Tradeoffs in Modern Distributed Database System
  Design", 2012)
  - The extension of CAP that explains latency/consistency trade-offs in normal operation.
- **"SQLBolt"**: https://sqlbolt.com/ and **"Select Star SQL"**: https://selectstarsql.com/
  - Interactive SQL practice from basics to complex queries.
- **"Postgres EXPLAIN visualizer"** (explain.dalibo.com) / **"pgMustard"**
  - Tools to read query plans visually.

---

## Checklist

- [ ] I designed and justified a normalized booking schema
- [ ] I wrote 15 SQL queries including window functions and recursive CTEs
- [ ] I demonstrated and fixed lost updates and write skew
- [ ] I can read EXPLAIN ANALYZE output
- [ ] I can explain ACID, isolation levels, MVCC, CAP and PACELC

## My notes

_Write your 5-line summary here after finishing the file._
