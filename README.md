# DevMastery — From Mid-Level Android Developer to Senior Software Engineer

A self-study curriculum: mobile first, then the full software engineering stack (backend, cloud,
system design). It is built for **8–12 hours per week** and takes about **17 months**.

You already ship production Android apps (Kotlin, Jetpack Compose, Hilt, DataStore, multi-app
design system). So this plan skips "what is a variable" and goes deep: *why* things work, how they
fail, and how seniors decide.

---

## How to use this folder

> **Start here:** [SCHEDULE-month-1.md](SCHEDULE-month-1.md) (day-by-day plan from 27 Dec 2026) · [flashcards/](flashcards/) (1,201 Anki cards from every interview question) · [BOOKS.md](BOOKS.md) (recommended books by phase, with official and free links)

1. Work through the **phases in order** (see the roadmap below). Inside a phase, go through files in
   their numbered order.
2. Each topic file has the same structure:
   - **Why it matters**: what changes in your work once you know this.
   - **Core concepts**: the deep explanation, with code.
   - **Pitfalls**: mistakes that even experienced developers make.
   - **Interview questions**: answer them *out loud* or in writing before you look anything up.
   - **Exercises**: most are tied to your real apps (MedicaProf / MedicaProf Pro).
   - **Resources**: official docs, books and talks for going deeper.
   - **Checklist**: tick these off in [PROGRESS.md](PROGRESS.md).
3. **Study loop for every file** (about 3–6 hours per file):
   1. Read it once quickly (20 min).
   2. Read it again slowly and type every code sample into a scratch project. Don't copy-paste.
   3. Do the exercises.
   4. Answer the interview questions without notes.
   5. Write a 5-line summary in your own words at the bottom of the file, under `## My notes`.
4. **Every 4 weeks**, do the phase's *capstone* (described in each phase's `00-overview.md`).
5. **Spaced repetition:** on Sundays, re-answer the interview questions from 2 and 6 weeks ago.

> Rule: for every hour of reading, spend at least one hour writing code. Knowledge you never
> typed is knowledge you don't have.

---

## Roadmap (8–12 h/week ≈ 73 weeks)

| Phase | Folder | Weeks | Goal |
|---|---|---|---|
| 1 | [01-Kotlin-Mastery](01-Kotlin-Mastery/) | 1–4 | Know Kotlin as well as you know English: coroutines, Flow, generics, compiler-level details |
| 2 | [02-Android-Platform](02-Android-Platform/) | 5–7 | Understand what the OS does to your app: lifecycle, process death, background work |
| 3 | [03-Jetpack-Compose](03-Jetpack-Compose/) | 8–11 | Compose internals: recomposition, stability, custom layouts, performance, accessibility, text input and forms |
| 4 | [04-Architecture](04-Architecture/) | 12–15 (+2) | Design apps that scale: SOLID, UDF/MVI, clean architecture, DI, modularization, DDD, architecture styles and fitness functions, legacy code and large refactors |
| 5 | [05-Data-and-Networking](05-Data-and-Networking/) | 16–18 | Networking, persistence, offline-first, sync, paging |
| 6 | [06-Testing](06-Testing/) | 19–21 | Testing strategy, test doubles, coroutine testing, UI and screenshot tests, TDD |
| 7 | [07-Performance](07-Performance/) | 22–23 | Profiling, memory, startup, jank, R8, baseline profiles |
| 8 | [08-Security](08-Security/) | 24–25 (+2) | Mobile security: storage, network, auth, OWASP MASVS, HMAC, IPC/WebView attacks, self-pentesting, supply chain, fraud and incident response (critical for medical apps) |
| 9 | [09-Build-Release-CI](09-Build-Release-CI/) | 26–27 (+1) | Gradle in depth, convention plugins, CI/CD, releases, monitoring, A/B test statistics |
| 10 | [10-CS-Fundamentals](10-CS-Fundamentals/) | 28–32 | Data structures, algorithms, OS, networking and database theory |
| 11 | [11-Backend](11-Backend/) | 33–37 (+3) | Build the server side: APIs, Ktor/Spring, SQL, auth, caching, queues, event-driven systems (Kafka, outbox, sagas), search, AI features with LLMs, healthcare standards (FHIR, HL7) |
| 12 | [12-Cloud-DevOps](12-Cloud-DevOps/) | 38–40 (+1) | Linux, Docker, Kubernetes basics, cloud, observability, Terraform and cloud cost, load and chaos testing |
| 13 | [13-System-Design](13-System-Design/) | 41–43 (+3) | Design large systems, both mobile and backend: distributed systems theory, mobile architecture at scale, and two practice sets for the senior interview |
| 14 | [14-Cross-Platform](14-Cross-Platform/) | 44–45 (+2) | Kotlin Multiplatform (data, presentation, native features, interop, testing, migration), Compose Multiplatform, iOS/Swift basics and beyond |
| 15 | [15-Career-and-Seniority](15-Career-and-Seniority/) | 46 + ongoing | Code review, leading, communication, interviews, portfolio, negotiation and avoiding burnout, UX basics, freelancing and open source |
| 16 | [16-Firebase](16-Firebase/) | 47–49 | Firebase in depth: Auth, App Check, Firestore, Realtime Database, Remote Config, FCM, Crashlytics, Functions, rules, emulators, KMP (can be studied right after Phase 5) |
| 17 | [17-Android-Platform-Features](17-Android-Platform-Features/) | 50–54 | Platform features: adaptive layouts, maps and location, Play Billing, payments (Paymob/Stripe), ads, in-app updates, on-device AI, camera/media, BLE and Health Connect, biometrics and passkeys, widgets and Wear OS, video calls (WebRTC) |
| 18 | [18-Memory-Management](18-Memory-Management/) | 55–58 | Memory end to end: virtual memory and pages, JVM object layout, GC (ART, HotSpot), lmkd and process death, leaks and heap dumps, bitmaps and graphics, native memory and memory safety, Compose/coroutines, profiling and production monitoring, server JVM and databases, Swift ARC and Kotlin/Native (can be studied right after Phase 7) |

There's a parallel track running **all year**: [10-CS-Fundamentals/01-dsa-practice-plan.md](10-CS-Fundamentals/01-dsa-practice-plan.md).
It's 2 algorithm problems a week from week 1, so Phase 10 is review, not new material.

### Weekly template (10 h)
| Day | Time | Activity |
|---|---|---|
| Sat | 3 h | Main topic: read and type the code |
| Sun | 2 h | Exercises, plus spaced-repetition review |
| Mon–Thu | 4 × 1 h | Continue the topic, or the capstone |
| One weekday | 1 h | 2 DSA problems (parallel track) |

---

## The year-long project: "MedicaLab"

Instead of toy apps, you build **one project across the whole year**, and each phase adds a layer:

- **Phase 1–3:** an Android app (Compose) for a small clinic: appointments and patients.
- **Phase 4–9:** turn it into a production-grade, multi-module, tested, secured app with CI.
- **Phase 11–12:** write its backend (Ktor + PostgreSQL), containerize it, deploy it.
- **Phase 13:** write a design doc for scaling it to 1M users.
- **Phase 14:** share the domain layer with an iOS app through KMP.
- **Phase 16:** add live features on Firebase (clinic queue, presence, chat, remote flags), tested on the Emulator Suite.
- **Phase 17:** add platform features: adaptive tablet layouts, clinics map, Pro subscription + paid bookings, lab-report scanning, Health Connect readings, biometric and passkey sign-in, a widget.
- **Phase 18:** write a memory report: per-screen budgets in CI, zero leaks, image audit, production memory signals, and a container-tuned backend.

At the end, it's a portfolio piece that proves senior-level skills end to end.

---

## Status of the files

- ✅ **All 148 topic files are written in full** across the 18 phases, along with each phase's
  overview, this README and PROGRESS.md.
- Every topic file follows the same structure:
  1. Why it matters
  2. Deep sections with Kotlin/SQL/config examples
  3. Pitfalls
  4. Interview questions
  5. Exercises tied to MedicaProf, Pro or MedicaLab
  6. **Resources (with what you'll learn there):** links to official docs, plus books, articles
     and talks given by exact title, each with bullet points on what it teaches
  7. Checklist
  8. A "My notes" section for your 5-line summary
- **About the resources:** the link summaries describe what each source covers. Libraries,
  versions and URLs change, so check the official docs for current versions when you reach a
  phase. Release notes are linked in most files.
