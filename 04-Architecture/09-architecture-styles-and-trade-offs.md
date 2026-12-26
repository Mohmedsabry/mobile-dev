# Architecture Styles and Trade-offs: Monolith, Modular Monolith, Microservices, Hexagonal, Serverless

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 04, 06 and 08 of this phase, Phase 11 files 01 and 07, Phase 13 file 01

## Why it matters

Files 01–08 are about structuring **code** well. This file is about structuring **systems**: how many
deployable parts, how they talk, where data lives, and why. These are the decisions that are
**expensive to change later**, and the ones senior and staff engineers are asked to make or defend.

The core lesson of software architecture: **there are no best practices, only trade-offs** in a
specific context. A great architect explains *why* a style fits *this* team, *this* product and *this*
stage, and when it should change.

---

## 1. Architecture characteristics (the "-ilities")

Before choosing a style, decide **which qualities matter most**. You can't maximize all of them.

| Characteristic | Question | MedicaLab example |
|---|---|---|
| **Availability** | how much downtime is acceptable? | booking must work during clinic hours (99.9%) |
| **Scalability / elasticity** | how does load grow? spikes? | Monday 9 a.m. booking peaks |
| **Performance** | latency targets? | slot search < 300 ms p95 |
| **Deployability** | how often and how safely do we ship? | daily backend deploys, weekly app releases |
| **Testability, maintainability** | how easy to change safely? | 3–5 engineers, high feature churn |
| **Security, privacy, compliance** | what data and which regulations? | medical data, data residency, audit logs |
| **Fault tolerance** | what happens when a part fails? | SMS provider down must not stop bookings |
| **Cost** | budget for infrastructure and operations? | small startup budget (Phase 12 file 05) |
| **Team autonomy** | how many teams must work independently? | one team today, maybe three in 2 years |

- Pick the **top 3** driving characteristics for the system (or per part of the system). Write them
  in an ADR (Phase 13 file 03).
- **Architecture quantum** (from *Fundamentals of Software Architecture*): an independently
  deployable part with its own characteristics. Different parts may need different styles (for
  example, a batch analytics job vs the booking API).

---

## 2. The main styles

### Layered monolith
One deployable app, organized in technical layers (controllers → services → repositories).
- ➕ Simple to build, test, deploy and debug. One database transaction for everything.
- ➖ Layers cut **across** features, so every feature touches every layer. Without discipline it
  becomes a "big ball of mud". It scales only as one unit.

### Modular monolith (the recommended default for most teams)
One deployable app, but organized into **modules by business capability** (bounded contexts, file 08),
each with a public API and private internals, and ideally its own database schema.

```
medicalab-backend (one deployment)
├── scheduling/   api/ (public interfaces, events)   internal/ (domain, persistence)   schema: scheduling
├── billing/      api/                                internal/                         schema: billing
├── notifications/api/                                internal/                         schema: notifications
└── identity/     api/                                internal/                         schema: identity
Rules: modules call each other only through api/ or events; no cross-schema joins.
```

- ➕ Most of the benefits of microservices (clear boundaries, team ownership, independent reasoning)
  without the distributed-systems costs. Easy refactoring across modules. Simple operations.
- ➕ A **clean path** to extract a module into a service later, if (and only if) needed.
- ➖ Shared deployment and runtime: one module's memory leak affects all. Boundaries need
  **enforcement** (file 10), or they erode.
- Tools: Gradle modules with dependency rules, Spring Modulith (Spring) or module conventions in Ktor.

### Microservices
Many small services, each owning its data, deployed independently, communicating over the network
(HTTP/gRPC, events).
- ➕ Independent deployment and scaling per service; team autonomy at scale; technology freedom;
  fault isolation (if designed well).
- ➖ **Distributed systems complexity:** network failures, eventual consistency, sagas instead of
  transactions (Phase 11 file 07), distributed tracing, contract versioning, much more infrastructure
  (Kubernetes, service discovery, observability), and higher cost.
- **Fits when:** many teams (often 5+ teams) need to ship independently, parts have very different
  scaling needs, and you have the platform/DevOps maturity.
- **Anti-pattern, the "distributed monolith":** services that must be deployed together, share a
  database, or call each other synchronously in long chains. All the costs, none of the benefits.

### Hexagonal architecture (ports and adapters)
Not a deployment style but an **internal structure**: the domain core in the middle, **ports**
(interfaces the core defines) and **adapters** (implementations: REST controllers, Postgres
repositories, Paymob clients, Kafka publishers) around it.

```
   [REST adapter] [gRPC adapter] [CLI]          ← driving (primary) adapters
            \         |        /
             ▼        ▼       ▼
          ┌──── Application + Domain ────┐
          │  ports: BookAppointment (in)  │
          │         PaymentGateway (out)  │
          │         ScheduleRepository    │
          └───────────────────────────────┘
             ▲        ▲        ▲
   [Postgres adapter] [Paymob adapter] [Kafka adapter]   ← driven (secondary) adapters
```

- Very close to Clean Architecture (file 04) and Onion Architecture. They all keep the domain free of
  frameworks and point dependencies **inward**.
- Works inside a monolith module, a microservice, or a mobile feature module.

### Event-driven architecture
Components communicate mainly through events (broker or log). Covered in depth in Phase 11 file 07.
- ➕ Loose coupling, easy to add new consumers, good for workflows and integrations.
- ➖ Harder to follow the flow, eventual consistency, schema governance.

### Serverless
Functions (AWS Lambda, Google Cloud Functions, Firebase Cloud Functions) and managed services (managed
databases, queues, auth). You don't manage servers. Containers that scale to zero (Cloud Run) are a
close cousin.
- ➕ No server operations, pay per use, automatic scaling, fast to start (Phase 16 for Firebase).
- ➖ Cold starts, execution time limits, vendor lock-in, harder local testing, cost can grow at high
  constant load, and distributed complexity for large systems.
- **Fits when:** event-triggered tasks (image resizing, webhooks, scheduled jobs), spiky or low
  traffic, small teams that want to avoid operations.

### Others to recognize
- **Microkernel / plugin:** a small core plus plugins (IDEs, Gradle, browser extensions; super apps,
  Phase 13 file 04).
- **Space-based**, **pipeline**, **service-oriented (SOA)** and **micro-frontends**: know the names
  and the main idea.

---

## 3. Comparing the styles

| | Layered monolith | Modular monolith | Microservices | Serverless |
|---|---|---|---|---|
| Simplicity | ★★★★★ | ★★★★ | ★ | ★★★ |
| Deployability (independent) | ★ | ★★ | ★★★★★ | ★★★★ |
| Scalability (per part) | ★ | ★★ | ★★★★★ | ★★★★★ |
| Team autonomy | ★ | ★★★ | ★★★★★ | ★★★ |
| Data consistency | ★★★★★ | ★★★★ | ★★ | ★★ |
| Operational cost | ★★★★★ | ★★★★★ | ★ | ★★★ (varies) |
| Testability | ★★★★ | ★★★★ | ★★ | ★★ |

(Stars are a rough guide for discussion, not a measurement.)

**Typical evolution:** a modular monolith → extract one or two services where there's a clear reason
(different scaling, a separate team, different compliance needs, like keeping medical records in a
separately secured service) → more services only when organizational scale requires it.

Famous counter-examples remind us not to follow hype: Shopify runs a very large modular monolith, and
some teams have publicly moved **back** from microservices to a monolith to cut cost and complexity
(for example, the Amazon Prime Video monitoring case study in 2023).

---

## 4. Mobile apps have architecture styles too

| Backend idea | Mobile equivalent |
|---|---|
| monolith | a single `:app` module (fine for small apps) |
| modular monolith | feature modules with `api`/`impl` split, one APK (Phase 4 file 06) |
| microservices / independent deploy | dynamic feature modules, separately released SDKs, or (rarely) separate apps |
| plugin / microkernel | super apps with mini-apps, plugin modules registered at startup (Phase 13 file 04) |
| server-driven configuration | server-driven UI, remote config, feature flags (Phase 13 file 04, Phase 9 file 03) |
| hexagonal | clean architecture: domain with ports, data/UI adapters |

The same reasoning applies: modularize by feature, enforce boundaries, and add complexity only when
the team and product need it.

---

## 5. Making and documenting architecture decisions

1. **Clarify the driving characteristics** and constraints (team size, budget, deadlines, compliance).
2. **List 2–3 realistic options**, including "keep it simple".
3. **Analyze trade-offs** against the characteristics, with rough numbers (cost, latency, effort).
4. **Prototype the riskiest part** if uncertain (a spike, Phase 15 file 05).
5. **Decide, write an ADR** (context, decision, alternatives, consequences), and share it (Phase 13
   file 03).
6. **Define fitness functions** that check the decision over time (file 10).
7. **Revisit** when the context changes (team growth, new scale, new regulation).

**The architect's role** today is less "drawing boxes alone" and more: understanding the business,
facilitating decisions with the team, communicating trade-offs to non-engineers, and staying hands-on
enough to keep decisions realistic (Phase 15 file 06).

---

## Pitfalls

- Choosing microservices because big companies use them ("résumé-driven architecture").
- A distributed monolith (shared database, synchronous call chains, coordinated deploys).
- A modular monolith without enforced boundaries (erodes into a big ball of mud).
- Ignoring operational cost and team skills in the decision.
- Optimizing for scale you don't have, while delivery speed suffers.
- Decisions with no written reasoning (nobody knows later why or when to change).
- Serverless for constant high-throughput workloads without doing the cost math.

---

## Interview questions

1. What are architecture characteristics, and how do they drive the choice of style?
2. Compare a modular monolith and microservices. When would you choose each?
3. What is a distributed monolith, and how do you avoid it?
4. Explain hexagonal architecture. How does it relate to clean architecture?
5. When is serverless a good fit, and when isn't it?
6. How would you migrate from a monolith to services, step by step? (Strangler fig.)
7. How do you document and revisit an architecture decision?

---

## Exercises

1. **Characteristics.** List MedicaLab's top 3 architecture characteristics with reasons, and write
   them as the context section of an ADR.
2. **Modular monolith.** Restructure the MedicaLab Ktor backend into `scheduling`, `billing`,
   `notifications` and `identity` modules with public APIs, separate schemas and no cross-module
   imports of internals.
3. **Hexagonal refactor.** Refactor one backend feature (booking) into ports and adapters. Swap the
   Postgres adapter for an in-memory one in tests.
4. **Trade-off analysis.** Write a 1-page comparison: "should medical records be a separate service?"
   (security, compliance, team, cost), ending with a recommendation.
5. **Serverless spike.** Move one event-triggered task (resizing uploaded profile photos, or a webhook
   receiver) to a serverless function, and compare cost and complexity.

---

## Resources (with what you'll learn there)

### Books
- **"Fundamentals of Software Architecture"** (Mark Richards and Neal Ford, O'Reilly; 2nd edition 2025)
  - Architecture characteristics, every major style with ratings, architecture quanta, and the role of
    the architect. **The main book for this file.**
- **"Software Architecture: The Hard Parts"** (Neal Ford, Mark Richards, Pramod Sadalage, Zhamak Dehghani)
  - Distributed trade-offs: splitting data, service granularity, sagas, contracts.
- **"Building Microservices"** (Sam Newman, 2nd edition) and **"Monolith to Microservices"** (Sam Newman)
  - When microservices make sense, and patterns for migrating step by step.
- **"Get Your Hands Dirty on Clean Architecture"** (Tom Hombergs)
  - A practical hexagonal architecture implementation (Java/Spring, easy to map to Kotlin).

### Articles and talks (search by exact title)
- **"MonolithFirst"** and **"Microservices"** (Martin Fowler / James Lewis)
  - The original microservices article, and why starting with a monolith is often better.
- **"Hexagonal Architecture"** (Alistair Cockburn, the original article)
  - Ports and adapters explained by its creator.
- **"Deconstructing the Monolith"** (Shopify Engineering blog)
  - How Shopify built and enforces a modular monolith at large scale.
- **"Scaling up the Prime Video audio/video monitoring service and reducing costs by 90%"** (Prime Video Tech blog, 2023)
  - A real case of moving from serverless microservices back to a monolith, and why.
- **"Modular Monoliths"** (Simon Brown, talk)
  - How to design and enforce a modular monolith.
- **Spring Modulith documentation**: https://spring.io/projects/spring-modulith
  - Tooling for module boundaries, events and documentation in modular monoliths.

---

## Checklist

- [ ] I identify driving architecture characteristics before choosing a style
- [ ] I can compare layered, modular monolith, microservices, event-driven and serverless styles
- [ ] I can explain hexagonal architecture and apply it to a feature
- [ ] I recognize and avoid the distributed monolith
- [ ] I see the same styles in mobile apps
- [ ] I document decisions in ADRs and revisit them when context changes

## My notes

_Write your 5-line summary here after finishing the file._
