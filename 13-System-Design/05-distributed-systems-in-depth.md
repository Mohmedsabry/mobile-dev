# Distributed Systems in Depth: Consistency, Consensus, Time and Failure

> **Status:** ✅ Written in full · **Time:** ~7 hours · **Prerequisites:** file 01 of this phase, Phase 10 files 04–06 (OS, networking, database theory), Phase 11 file 07

## Why it matters

File 01 introduced replication, sharding and consistency at interview level. This file explains the
**theory underneath**: why distributed systems behave the way they do, what guarantees databases and
brokers really give, and how things fail.

You need this to:
- choose databases and configure them correctly (what does "eventually consistent" actually mean?),
- reason about bugs that only appear under concurrency, network delays or failover,
- answer the "deep dive" part of senior system design interviews,
- understand mobile sync, which is a distributed system with very unreliable nodes (phones).

---

## 1. The eight fallacies and what can go wrong

The **fallacies of distributed computing** (Peter Deutsch and others): the network is reliable;
latency is zero; bandwidth is infinite; the network is secure; topology doesn't change; there is one
administrator; transport cost is zero; the network is homogeneous. **All are false**, and every mobile
developer has seen them fail.

**Failure types:**
- **Crash failures:** a node stops. Easiest to handle.
- **Omission:** messages lost (dropped packets, full queues).
- **Timing:** messages delayed. A slow node looks like a dead node. **You can't tell the difference
  between "slow" and "dead"** using only timeouts.
- **Network partitions:** groups of nodes can't talk to each other, but each group keeps running.
- **Byzantine:** nodes behave arbitrarily or maliciously (relevant for blockchains, rarely for normal
  backends).
- **Gray failures:** partially working (a disk that's slow, a node that answers health checks but
  fails real requests). These are common and hard to detect.

**Consequences:** a request that times out **may or may not have been executed**. That's why
idempotency keys exist (Phase 11, Phase 13 file 01).

---

## 2. Time, clocks and ordering

- **Physical clocks drift.** NTP keeps them roughly in sync (milliseconds, sometimes much worse), and
  clocks can **jump backwards**. Never use wall-clock timestamps to decide which write "came last"
  across machines without understanding the risk (last-write-wins can silently lose data).
- **Monotonic clocks** (`System.nanoTime()`, `SystemClock.elapsedRealtime()` on Android) measure
  durations on one machine and never go backwards. Use them for timeouts and measurements.
- **Logical clocks:**
  - **Lamport timestamps:** a counter incremented on every event and updated on every message
    (`max(local, received) + 1`). Gives an order consistent with causality.
  - **Vector clocks / version vectors:** one counter per node. They can detect **concurrent** updates
    (neither happened before the other), which is exactly what offline mobile sync needs to detect
    conflicts (Phase 4 file 07).
- **Hybrid logical clocks (HLC):** physical time plus a logical counter (used in CockroachDB and
  others).
- **Google Spanner's TrueTime:** uses GPS and atomic clocks to bound clock uncertainty, and waits out
  the uncertainty to get globally ordered transactions.
- **Happens-before** (Lamport): event A happened before B if A could have caused B. Everything else
  is concurrent.

---

## 3. Consistency models (strongest to weakest)

| Model | Guarantee | Example |
|---|---|---|
| **Linearizability** (strong consistency) | every operation appears to happen at one instant between its start and end; everyone sees the same order, in real time | a single-leader DB read from the leader; etcd/ZooKeeper; Spanner |
| **Sequential consistency** | everyone sees the same order, but not necessarily real-time order | — |
| **Causal consistency** | causally related operations are seen in order by everyone; concurrent ones may differ | "reply never appears before the message it replies to" |
| **Read-your-writes, monotonic reads** (session guarantees) | a user sees their own writes; never sees time go backwards | after saving a profile, the doctor sees the new phone number |
| **Eventual consistency** | if writes stop, replicas eventually agree | DNS, Cassandra with low consistency levels, async read replicas |

- **Practical example:** a doctor cancels an appointment, then the app immediately reloads from an
  **async read replica** that hasn't received the change yet. The appointment appears again. Fix:
  read-your-writes (read from the leader after a write, or use a version token).
- **Isolation levels are a different thing** (single-database transactions: read committed, snapshot,
  serializable; Phase 10 file 06). **Strict serializability** = serializable + linearizable.
- Most bugs come from **assuming** a stronger model than the system provides.

---

## 4. CAP and PACELC

- **CAP theorem:** during a network **Partition**, a system must choose between **Consistency**
  (linearizability: refuse some requests) and **Availability** (answer every request, possibly with
  stale data). Without partitions, you can have both.
- CAP is often misused. "CA systems" don't exist in a real network. Partitions happen, so the real
  choice is what to do **when** they happen.
- **PACELC** (Daniel Abadi) is more useful: if **P**artition, choose **A** or **C**; **E**lse (normal
  operation), choose **L**atency or **C**onsistency.
  - PostgreSQL with synchronous replication: PC/EC (consistency, at the cost of latency).
  - Cassandra / DynamoDB defaults: PA/EL (availability and low latency, eventual consistency), with
    tunable stronger options.
  - Spanner: PC/EC, with clever engineering to keep latency acceptable.
- **Per-feature choices:** booking a slot needs consistency (no double booking). A "doctors near you"
  list can be eventually consistent. Make this choice explicitly for each piece of data.

---

## 5. Replication in depth

| Approach | How | Trade-offs |
|---|---|---|
| **Single leader** | all writes go to the leader; followers replicate (sync or async) | simple, strong consistency on the leader; failover is the hard part; async followers lag |
| **Multi-leader** | several nodes accept writes (often one per region) | writes in every region; **write conflicts** must be resolved |
| **Leaderless** (Dynamo-style) | clients write to and read from several replicas | high availability; needs quorums and conflict handling |

### Quorums
With **N** replicas, writes go to **W** nodes and reads ask **R** nodes. If **W + R > N**, every read
overlaps with the latest write (for example N=3, W=2, R=2).
- Still not linearizable by itself in edge cases (sloppy quorums, concurrent writes, failed writes
  that partially succeeded).
- Repair mechanisms: read repair and anti-entropy (Merkle trees).

### Failover problems (single leader)
- **Split brain:** two nodes both believe they're the leader and both accept writes. Prevented with
  **fencing tokens** (an increasing number; storage rejects writes with old tokens) and consensus-based
  leader election.
- **Lost writes:** with async replication, writes acknowledged by the old leader but not yet
  replicated are lost on failover. Know your database's settings (for example PostgreSQL
  `synchronous_commit`, managed database HA modes).

### Conflict resolution (multi-leader, leaderless, and mobile offline sync)
- **Last-write-wins (LWW):** simple, but silently drops data and depends on clocks.
- **Version vectors + application merge:** detect concurrent writes and merge with domain rules (for
  example appointment status: `cancelled` beats `rescheduled`).
- **CRDTs** (Conflict-free Replicated Data Types): data structures that always merge automatically
  (counters, sets, sequences for collaborative text). Used in collaborative editors and local-first
  apps (Automerge, Yjs).
- **Avoid conflicts by design:** route all writes for one entity to one place (one leader per
  doctor's schedule), or use operations that commute.

---

## 6. Consensus

**Consensus:** getting several nodes to agree on a value (or a sequence of values) even if some fail.
It's the foundation of leader election, distributed locks, configuration stores and replicated logs.

- **FLP impossibility:** in a fully asynchronous system with even one faulty process, no deterministic
  algorithm can guarantee consensus. Real systems use **timeouts** (partial synchrony) to make progress.
- **Raft** (designed to be understandable):
  1. **Leader election:** nodes are followers; if they don't hear from a leader before a random
     timeout, they become candidates and request votes. A majority vote makes a leader for a **term**.
  2. **Log replication:** the leader appends commands to its log and replicates them. An entry is
     **committed** once a majority stores it.
  3. **Safety:** only nodes with up-to-date logs can win elections, so committed entries are never
     lost.
- **Majority quorums:** a 3-node cluster tolerates 1 failure, a 5-node cluster tolerates 2. Even
  numbers add cost without extra tolerance.
- **Paxos** (older, the theoretical foundation) and **Zab** (ZooKeeper) solve the same problem.
- **Where you meet it:** etcd (Kubernetes' brain), ZooKeeper, Consul, Kafka's KRaft mode, CockroachDB
  and other distributed SQL databases.
- **Distributed locks:** a lock from Redis or etcd can expire while the holder is paused (a GC pause,
  a network delay), so **two processes may think they hold it**. Always combine locks with **fencing
  tokens** or database constraints (Martin Kleppmann's "How to do distributed locking").
- **Practical advice:** don't implement consensus yourself. Use a database constraint or a proven
  coordination service.

---

## 7. Distributed transactions

- **Two-phase commit (2PC):** a coordinator asks all participants to prepare, then to commit. It's
  atomic, but **blocks** if the coordinator fails at the wrong moment, and it's slow. Used inside some
  databases and XA transactions, and rarely across services.
- **Sagas** (Phase 11 file 07): local transactions plus compensations, eventually consistent.
- **Outbox + idempotent consumers:** the practical way to keep a database and a message broker in
  sync.
- **Exactly-once** is really "effectively once": at-least-once delivery + idempotent processing.

---

## 8. Partitioning in depth

- **Hash partitioning** spreads load evenly but kills range queries. **Range partitioning** keeps
  ranges together but risks hot spots (for example, everything for "today").
- **Consistent hashing** (with virtual nodes): adding or removing a node moves only about 1/N of the
  keys. Used by Dynamo-style stores, caches and CDNs.
- **Hot keys:** a celebrity account, or one very large clinic. Mitigate with key splitting (add a
  suffix), caching, or dedicated partitions.
- **Secondary indexes** across partitions: local indexes (scatter-gather reads) vs global indexes
  (asynchronous updates).
- **Rebalancing** should be gradual and automatic, but supervised. Rebalancing during a traffic peak
  can cause an outage.

---

## 9. Testing and verifying distributed systems

- **Jepsen** (Kyle Kingsbury) tests real databases under partitions and clock skew, and has found
  consistency bugs in many well-known systems. Its reports are excellent learning material.
- **Deterministic simulation testing** (FoundationDB, TigerBeetle): run the whole system in a
  simulated network and clock with injected faults, reproducibly.
- **Formal methods:** **TLA+** (used at Amazon, Microsoft) to model and verify protocols before
  coding them.
- **Chaos engineering:** inject failures in staging or production (kill nodes, add latency) to verify
  resilience (Netflix's Chaos Monkey).

---

## Pitfalls

- Treating timeouts as "the operation failed" (it may have succeeded).
- Using wall-clock timestamps to order events across machines.
- Assuming read replicas are up to date right after a write.
- Last-write-wins for data that must not be lost.
- Distributed locks without fencing tokens.
- Running 2-node or 4-node consensus clusters.
- Quoting CAP as "pick two of three".
- Writing your own consensus or replication protocol.

---

## Interview questions

1. Why can't a node tell the difference between a slow peer and a dead one?
2. What's the difference between linearizability, causal consistency and eventual consistency?
3. Explain CAP and PACELC with database examples.
4. How do quorums work? Is W + R > N enough for strong consistency?
5. What is split brain, and how do fencing tokens prevent damage?
6. Explain Raft's leader election and log replication.
7. Why are distributed locks dangerous, and what do you use instead?
8. How would you detect and resolve conflicts in offline mobile sync?

---

## Exercises

1. **Read-your-writes bug.** Reproduce the "cancelled appointment reappears" bug with a PostgreSQL
   primary and an async replica (Docker), then fix it with leader reads after writes.
2. **Version vectors.** Implement version vectors for offline appointment notes in a small Kotlin
   project, detect concurrent edits from two devices, and merge them with a domain rule.
3. **Raft visualization.** Work through the Raft visualization (thesecretlivesofdata.com/raft) and
   explain to someone (or in writing) what happens when the leader crashes.
4. **Fencing tokens.** Simulate a lock holder that pauses past its lease, and show how a fencing token
   stops its stale write.
5. **Jepsen report.** Read one Jepsen analysis (for example PostgreSQL, MongoDB or Redis) and write a
   10-line summary of what went wrong and why.

---

## Resources (with what you'll learn there)

### Books
- **"Designing Data-Intensive Applications"** (Martin Kleppmann), chapters 5–9
  - Replication, partitioning, transactions, the trouble with distributed systems, and consistency and
    consensus. **The main book for this file.**
- **"Database Internals"** (Alex Petrov), part II
  - Failure detection, leader election, replication, consensus algorithms explained in depth.
- **"Understanding Distributed Systems"** (Roberto Vitillo)
  - A short, practical introduction to communication, coordination, scalability and resilience.

### Papers and courses (search by exact title)
- **"In Search of an Understandable Consensus Algorithm"** (Raft paper, Ongaro and Ousterhout) and **raft.github.io**
  - The Raft design, with visualizations and implementations.
- **"Time, Clocks, and the Ordering of Events in a Distributed System"** (Leslie Lamport, 1978)
  - Happens-before and logical clocks; one of the most cited papers in computing.
- **"Dynamo: Amazon's Highly Available Key-value Store"** (2007)
  - Consistent hashing, quorums, vector clocks and hinted handoff in a real system.
- **MIT 6.824 / 6.5840 Distributed Systems** (lectures and labs online)
  - The classic course: MapReduce, Raft (you implement it), fault-tolerant key-value stores.
- **"Consistency Models"** (jepsen.io/consistency) and **Jepsen analyses** (jepsen.io/analyses)
  - A clickable map of consistency models, and real-world bug reports from testing databases.
- **"How to do distributed locking"** (Martin Kleppmann)
  - Why lease-based locks need fencing tokens.
- **"Please stop calling databases CP or AP"** (Martin Kleppmann)
  - Why CAP labels are misleading and what to think about instead.
- **"Fallacies of Distributed Computing Explained"** (Arnon Rotem-Gal-Oz)
  - Each fallacy with real consequences.
- **"Local-first software"** (Ink & Switch)
  - CRDTs and offline-first collaboration, directly relevant to mobile sync.

---

## Checklist

- [ ] I understand distributed failure modes and why timeouts are ambiguous
- [ ] I can explain physical vs logical clocks and use version vectors for conflicts
- [ ] I know the consistency models and which one my databases provide
- [ ] I can use CAP and PACELC correctly and choose consistency per feature
- [ ] I understand replication, quorums, failover, split brain and fencing
- [ ] I can explain Raft and why distributed locks need fencing tokens

## My notes

_Write your 5-line summary here after finishing the file._
