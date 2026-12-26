# Reliability Engineering: Load Testing, Chaos Testing and Capacity Planning

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 02–05 of this phase, Phase 13 files 01 and 05, Phase 8 file 09 (incident response)

## Why it matters

"It works on my machine" becomes "it works with 10 users". Then Monday 9 a.m. arrives, 5,000 patients
try to book at the same time, the database connection pool runs out, and the whole system stops.

**Reliability engineering** finds these limits **before users do**:
- **Load testing** tells you how much traffic the system handles and where it breaks.
- **Chaos testing** checks that the system survives failures you designed for.
- **Capacity planning** makes sure you have enough resources for future growth, without wasting money.

Together with observability and SLOs (file 04) and incident response (Phase 8 file 09), this is the
core of Site Reliability Engineering (SRE).

---

## 1. SLOs first: what "reliable enough" means

- **SLI** (indicator): a measurement, for example "the share of booking requests that succeed in under
  500 ms".
- **SLO** (objective): a target, for example "99.5% over 28 days".
- **Error budget:** 100% − SLO = the allowed unreliability (0.5% ≈ 3.4 hours of bad minutes per 4
  weeks). If the budget is spent, slow down risky releases and invest in reliability; if there's plenty
  left, ship faster.
- Load and chaos tests are designed **against SLOs**: "under 2× peak load, does booking still meet its
  latency SLO?"

---

## 2. Load testing

### Types of tests

| Test | Question | Shape |
|---|---|---|
| **Smoke** | does the script and system work at all? | a few users, 1 minute |
| **Load** | do we meet SLOs at expected peak? | ramp to expected peak, hold 15–30 min |
| **Stress** | where and how does it break? | keep increasing until failure |
| **Spike** | what happens with a sudden burst (push campaign, Ramadan schedule release)? | jump from low to very high instantly |
| **Soak / endurance** | do leaks or slow degradation appear over hours? | normal load for 4–12 hours |
| **Breakpoint** | what's the maximum throughput? | slow ramp until SLOs fail |

### Tools
- **k6** (Grafana): tests written in JavaScript, great CLI and CI integration, thresholds as pass/fail.
- **Gatling** (Scala/Java/**Kotlin** DSL), **JMeter** (older, GUI-based), **Locust** (Python),
  **Artillery**, **wrk/vegeta/hey** for quick HTTP benchmarks.

```javascript
// k6: booking flow load test with SLO-based thresholds
import http from 'k6/http';
import { check, sleep } from 'k6';

export const options = {
  scenarios: {
    monday_peak: {
      executor: 'ramping-arrival-rate',          // open model: requests arrive regardless of response time
      startRate: 10, timeUnit: '1s', preAllocatedVUs: 200, maxVUs: 2000,
      stages: [ { target: 200, duration: '5m' }, { target: 200, duration: '20m' }, { target: 0, duration: '2m' } ],
    },
  },
  thresholds: {
    'http_req_duration{name:book}': ['p(95)<500'],   // the SLO
    'http_req_failed': ['rate<0.005'],
  },
};

export default function () {
  const token = login();                            // use test accounts, never real patients
  const slots = http.get(`${__ENV.BASE}/v1/clinics/c1/slots?date=tomorrow`, { headers: auth(token), tags: { name: 'slots' } });
  check(slots, { 'slots 200': (r) => r.status === 200 });
  const res = http.post(`${__ENV.BASE}/v1/appointments`, JSON.stringify(pickSlot(slots)), {
    headers: { ...auth(token), 'Idempotency-Key': crypto.randomUUID(), 'Content-Type': 'application/json' },
    tags: { name: 'book' },
  });
  check(res, { 'booked or slot taken': (r) => r.status === 201 || r.status === 409 });
  sleep(Math.random() * 3);                         // think time
}
```

### Doing it right
- **Realistic traffic mix:** derive from production logs (80% browsing, 15% slot search, 5% booking),
  realistic data volumes (a database with a year of appointments, not an empty one), and realistic
  "think time".
- **Open vs closed models:** closed models (fixed virtual users) slow down when the system slows
  down, hiding problems. **Arrival-rate (open) models** keep sending requests like real users do.
- **Environment:** a production-like staging environment (same instance sizes, same configuration), or
  carefully planned tests in production with test accounts and limits.
- **Watch the system, not just the tool:** CPU, memory, GC pauses, database connections and slow
  queries, queue lag, cache hit rate, error logs (file 04). The bottleneck is usually **the database
  or a connection pool**, not CPU.
- **Coordinated omission:** some tools under-report latency when the system stalls. Use tools and
  models that measure from the intended send time (k6 arrival-rate executors, HdrHistogram-based
  tools).
- **Mobile backend specifics:** test the app's real request patterns (startup fan-out, sync bursts
  when many phones come online after an outage, push-triggered spikes when a notification goes to
  everyone at once). Stagger push campaigns and add jitter to client sync (Phase 13 file 07).
- **Run in CI:** a small load test on every release candidate with thresholds; bigger tests before big
  launches.

### Common findings and fixes
| Finding | Typical fix |
|---|---|
| DB connection pool exhausted | right-size the pool (HikariCP), PgBouncer, fewer queries per request |
| slow queries under load | indexes, avoid N+1, pagination (Phase 11 file 04) |
| p99 latency spikes | GC tuning, timeouts, removing synchronous calls to slow services |
| one hot row/lock (everyone books the same popular doctor) | optimistic locking, queueing per resource, short transactions |
| autoscaling too slow for spikes | pre-scaling before known peaks, min instances, faster startup |
| memory growth in soak tests | leak fixes, bounded caches (Phase 18 file 10) |

---

## 3. Chaos engineering

**Chaos engineering** is running **controlled experiments** that inject failures to build confidence
that the system handles them.

### The method (Principles of Chaos Engineering)
1. Define the **steady state** with metrics (booking success rate, p95 latency).
2. **Hypothesis:** "if the SMS provider is down, bookings still succeed, and SMS are retried later."
3. **Inject** a realistic failure (provider timeouts, killed instances, added latency, a full disk).
4. **Compare** with the steady state. Learn, fix, repeat.
5. **Limit the blast radius:** start in staging, then a small share of production traffic, with a big
   red stop button.

### Experiments worth running (MedicaLab)
- Kill one backend instance during load → do requests fail over without errors?
- Add 2 s latency to the payment provider → do timeouts, circuit breakers and the UI behave (Phase 13
  file 01)?
- Make Redis unavailable → does the app degrade (slower but working) instead of failing?
- Fail over the database → how long are writes unavailable, and do clients retry correctly?
- Block the SMS/push provider → do messages queue and send later?
- Expire TLS certificates or secrets in staging → are alerts raised early?

### Tools
- **Kubernetes:** Chaos Mesh, LitmusChaos.
- **Cloud:** AWS Fault Injection Service, Azure Chaos Studio.
- **Network-level:** Toxiproxy (inject latency/failures between services, great in integration tests),
  `tc netem`.
- **Game days:** a scheduled team exercise where you inject a failure and practice detection, response
  and communication using the runbooks (Phase 8 file 09).

---

## 4. Capacity planning

1. **Measure current usage** at peak: requests/s, CPU, memory, DB connections, storage growth per
   month.
2. **Know your limits** from load tests: "one API instance handles 300 req/s at p95 < 500 ms; the
   database handles 2,000 queries/s before latency rises".
3. **Forecast demand:** user growth plans, seasonality (Ramadan schedules, start of the month, flu
   season), marketing campaigns, new markets (for example a France launch).
4. **Add headroom** (often 30–50% over forecast peak) for spikes and failures (N+1 redundancy: survive
   losing one instance or zone at peak).
5. **Find the next bottleneck** before it hits: usually the database (vertical limits, read replicas,
   partitioning, file 05 of Phase 13).
6. **Balance with cost** (file 05): autoscaling for variable load, reservations for the steady base.
7. **Review quarterly**, and before every major launch.

Simple formula for a quick estimate: **instances needed = peak RPS ÷ RPS per instance (from load tests)
× (1 + headroom)**, rounded up, plus one for redundancy.

---

## 5. Reliability practices around releases

- **Progressive delivery:** canary releases (1% → 10% → 100%) with automatic rollback on SLO
  violations; feature flags and kill switches (Phase 9 file 03).
- **Graceful shutdown:** finish in-flight requests, stop taking new ones (readiness probes, Phase 12
  file 03).
- **Timeouts everywhere**, retries with backoff and jitter, circuit breakers, bulkheads, load shedding
  (Phase 13 file 01).
- **Postmortems** after incidents, blameless, with action items tracked to completion (Phase 8 file 09).
- **Toil reduction:** automate repetitive manual operations work (Google SRE book's definition of toil).

---

## Pitfalls

- Load testing an empty staging database.
- Closed-model tests that hide slowdowns; ignoring coordinated omission.
- Watching only the load tool's numbers, not the system's metrics.
- Testing with real patient accounts or data.
- Chaos experiments in production without a hypothesis, blast-radius limit or stop button.
- Planning capacity on average load instead of peak, or without failure headroom.
- No load test before big launches or push campaigns.

---

## Interview questions

1. What's the difference between load, stress, spike and soak tests?
2. How do SLOs and error budgets guide reliability work?
3. What is coordinated omission, and why do open-model load tests matter?
4. What are the usual bottlenecks you find in load tests, and how do you fix them?
5. What is chaos engineering? Describe a good first experiment.
6. How would you plan capacity for a 3× traffic increase in 6 months?
7. How do mobile clients create unusual load patterns, and how do you protect the backend?

---

## Exercises

1. **k6 load test.** Write the booking flow test above for MedicaLab with realistic data (seed a year of
   appointments). Find the max throughput and the first bottleneck. Fix it and re-run.
2. **Soak test.** Run normal load for 4 hours, and watch memory, connections and latency over time.
3. **Toxiproxy.** Put Toxiproxy between the backend and the payment provider stub; add latency and
   failures in an integration test, and verify timeouts and circuit breaker behavior.
4. **Game day.** Run a solo game day: kill the database container during load, follow your runbook, and
   write a short postmortem.
5. **Capacity plan.** Write a one-page capacity plan for MedicaLab at 10× current users, with the
   estimate formula, the expected bottleneck and the cost (file 05).

---

## Resources (with what you'll learn there)

### Books
- **"Site Reliability Engineering"** and **"The Site Reliability Workbook"** (Google, free at sre.google/books)
  - SLOs, error budgets, toil, load balancing, handling overload, capacity planning and postmortems.
- **"Chaos Engineering: System Resiliency in Practice"** (Casey Rosenthal and Nora Jones)
  - How Netflix and others built chaos engineering practices.
- **"Release It!"** (Michael Nygard, 2nd edition)
  - Stability patterns and antipatterns from real production failures.

### Documentation and tools
- **k6 documentation**: https://grafana.com/docs/k6/latest/
  - Scenarios, executors (open vs closed models), thresholds, and CI integration.
- **Gatling documentation**: https://docs.gatling.io/
  - Load tests with a Kotlin/Java DSL.
- **Principles of Chaos Engineering**: https://principlesofchaos.org/
  - The definition and core principles.
- **Toxiproxy** (github.com/Shopify/toxiproxy) and **Chaos Mesh** (chaos-mesh.org)
  - Network fault injection for tests, and chaos experiments on Kubernetes.
- **AWS Fault Injection Service** / **Azure Chaos Studio** documentation
  - Managed chaos experiments in the cloud.

### Articles and talks (search by exact title)
- **"How NOT to Measure Latency"** (Gil Tene, talk)
  - Coordinated omission, percentiles and why most latency measurements lie.
- **"Netflix Chaos Monkey"** / **"Chaos Engineering"** (Netflix Tech Blog)
  - The origin of chaos engineering and how it evolved.
- **"Implementing Service Level Objectives"** (Alex Hidalgo, book)
  - Designing good SLIs and SLOs in practice.
- **"Load testing at Shopify / Black Friday preparation"** (Shopify Engineering blog)
  - How a large company prepares for its biggest traffic peak.

---

## Checklist

- [ ] I design reliability work around SLIs, SLOs and error budgets
- [ ] I can write realistic load, stress, spike and soak tests with k6 or Gatling
- [ ] I find and fix the usual bottlenecks (DB, pools, locks, GC) using system metrics
- [ ] I can run safe chaos experiments and game days with clear hypotheses
- [ ] I can write a capacity plan with headroom, redundancy and cost
- [ ] I protect the backend from mobile traffic patterns (jitter, staggered pushes)

## My notes

_Write your 5-line summary here after finishing the file._
