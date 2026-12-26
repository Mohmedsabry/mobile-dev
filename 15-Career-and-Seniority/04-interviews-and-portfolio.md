# Interviews, Portfolio and Job Search

> **Status:** ✅ Written in full · **Time:** ~6 hours (+ interview practice over weeks) · **Prerequisites:** ideally most other phases

## Why it matters

Skills you can't **demonstrate** in interviews and a portfolio don't change your career. Interviews
are a separate skill: structured, practicable, and learnable. This file brings everything from
DevMastery into:
- **interview readiness** (all four loop types),
- **public proof** (MedicaLab, blog posts, open source),
- **an effective job search** for senior mobile roles.

---

## 1. Interview loop types

| Round | What they assess | How to prepare | DevMastery link |
|---|---|---|---|
| **Coding (DSA)** | problem solving, clean code, complexity analysis, communication | 150–250 LeetCode-style problems by pattern. Mock interviews. Kotlin fluency | Phase 10, files 01–03 |
| **Android deep dive / practical** | platform knowledge, Compose, coroutines, architecture, debugging. Sometimes a take-home or live feature build | question bank (below), build small apps under time pressure | Phases 1–9 |
| **Mobile system design** | client architecture, data flow, offline, API design, trade-offs | framework + 8–10 practiced designs | Phase 13, file 02 |
| **(Backend) system design** | for some full-stack or senior roles | file 01 problems | Phase 13, files 01, 03 |
| **Behavioral / leadership** | ownership, conflict, impact, collaboration, growth | 10+ STAR stories, company values research | Phase 15 |
| **Hiring manager / culture** | motivation, career goals, fit | know your story and your questions | — |

### Coding round tips
- **Clarify** inputs, outputs, constraints and edge cases first. Give **examples**.
- **State a brute force**, then optimize. Explain time and space complexity.
- **Talk while you think** (the interviewer evaluates the process). Write clean Kotlin (meaningful
  names, small helpers).
- **Test your code** by walking through an example and edge cases before saying "done".
- If stuck: say what you're considering, and ask for a hint gracefully (it's better than silence).

### Take-home assignments
- Read the requirements twice. **Deliver exactly what's asked**, polished: architecture (layers,
  UDF), tests, error/loading/empty states, accessibility, a README with decisions and trade-offs
  and "what I'd do with more time".
- Time-box it (respect your time and theirs). Note the time spent.
- This is where your Compose + architecture + testing skills shine: **a small, excellent app
  beats a big, sloppy one.**

---

## 2. Android deep-dive question bank

Prepare **concise answers with examples from your own work** (MedicaProf / Pro / MedicaLab).

### Kotlin and coroutines
1. `val` vs `var` vs `const val`. `lateinit` vs `by lazy`.
2. Data classes, sealed classes/interfaces, value classes: when and why?
3. Extension functions: how are they compiled? Limitations?
4. Inline functions, `reified`, `crossinline`, `noinline`.
5. Variance: `in`/`out`, star projections.
6. What is a coroutine? How does `suspend` work (continuations, state machines)?
7. `launch` vs `async`. `coroutineScope` vs `supervisorScope`.
8. Dispatchers: Main, IO, Default, `limitedParallelism`.
9. Structured concurrency and cancellation. Why must cancellation be cooperative?
10. Exception handling in coroutines (`CoroutineExceptionHandler`, `SupervisorJob`).
11. Flow vs StateFlow vs SharedFlow vs Channel. Cold vs hot.
12. `stateIn` / `shareIn` and `SharingStarted.WhileSubscribed(5000)`: why 5000?
13. `flatMapLatest`, `combine`, `debounce`: real use cases.
14. Testing coroutines: `runTest`, `TestDispatcher`, Turbine.

### Android platform
15. Activity lifecycle. What happens on rotation? On process death?
16. Configuration changes vs process death: how do you survive both?
17. `ViewModel` scope and `SavedStateHandle`.
18. Services vs WorkManager vs foreground services (types and restrictions).
19. Doze, App Standby buckets, background execution limits.
20. Intents, PendingIntent mutability flags, deep links and App Links.
21. Permissions model (runtime, notification permission, photo picker).
22. ANRs: causes, detection, fixes.
23. Memory leaks: common causes, LeakCanary, how it works.
24. App startup: cold, warm and hot. How to measure and optimize (baseline profiles).

### Jetpack Compose
25. How does Compose work (composition, recomposition, slot table)?
26. `remember` vs `rememberSaveable` vs ViewModel state.
27. State hoisting and unidirectional data flow.
28. Side effects: `LaunchedEffect`, `DisposableEffect`, `SideEffect`, `rememberUpdatedState`,
    `produceState`.
29. Stability, skippability, strong skipping mode. How to debug recompositions.
30. `derivedStateOf`: when is it useful?
31. Lazy lists: keys, `contentType`, performance.
32. Modifiers: order, custom modifiers, `Modifier.Node`.
33. Custom layouts (`Layout`, `SubcomposeLayout`) and intrinsics.
34. CompositionLocal: when to use it (and not).
35. Theming and design systems in Compose (your `newdesign` experience!).
36. Accessibility in Compose: semantics, merging, font scaling (**your `ScaledDensity` work**).
37. Navigation with type-safe routes. Passing arguments. Results.
38. Testing Compose UIs. Screenshot testing.

### Architecture and data
39. MVVM vs MVI. UDF. How do you model UI state and events?
40. Clean architecture layers: when are use cases worth it?
41. DI with Hilt: scopes, components, testing with fakes.
42. Modularization strategy for a large app.
43. Offline-first: SSOT, sync, conflict resolution, outbox.
44. Retrofit/OkHttp: interceptors, authenticators, token refresh concurrency, caching.
45. Room: relations, migrations, Flow queries, transactions.
46. Paging 3 with RemoteMediator.
47. Secure storage (Keystore, encrypted storage), certificate pinning trade-offs.
48. CI/CD for Android: signing, Play tracks, staged rollouts, monitoring.

**Answer format:**
1. Definition in one sentence.
2. How it works.
3. A trade-off or pitfall.
4. A real example from your work.

For example: "`rememberSaveable` survives configuration changes **and process death** by saving
to the Bundle, so it's limited to Bundle-able types and small sizes; in MedicaProf's booking
filters we keep the selected filters in `SavedStateHandle` in the ViewModel instead, because the
screen state must survive process death and be shared with the results screen."

---

## 3. Behavioral interviews with the STAR method

### STAR
- **S**ituation: the context (brief: 1–2 sentences).
- **T**ask: your responsibility or goal.
- **A**ction: **what *you* did** (the longest part. Say "I", not "we". Include decisions and
  trade-offs).
- **R**esult: the outcome with **numbers**, plus what you learned.

Two minutes per story. Have a 30-second version and a deeper version ready for follow-ups.

### Ten stories to prepare (from your real work)
| # | Theme | Candidate story |
|---|---|---|
| 1 | **Technical challenge / hard bug** | the large-font layout breakage: root cause in Android 14's nonlinear font scaling + fixed heights → `ScaledDensity` cap + `heightIn(min)` conventions across 2 apps and the library |
| 2 | **Ownership beyond your scope** | the shared `BottomActionBarState` for all screens after the Doctor Details notes bug, fixing the whole class of problem |
| 3 | **Design system / influence** | migrating screens to `newdesign`, writing `REFACTORING_RULES.md`, aligning the patient and doctor apps on one design language |
| 4 | **Mistake / failure** | the Slider crash from the Material3 binary incompatibility: how you detected, fixed, and prevented recurrence (post-mortem) |
| 5 | **Trade-off decision** | e.g., keeping reschedule as a page instead of a sheet in the calendar refactor, or mavenLocal AAR vs composite build for newdesign |
| 6 | **Conflict / disagreement** | a disagreement with design, backend or a teammate (API shape, timeline, UX) and how you resolved it |
| 7 | **Delivering under pressure / ambiguity** | a deadline-driven redesign (forgot-password flow, clinics flow): how you scoped and prioritized |
| 8 | **Helping others / mentoring** | onboarding someone, reviewing, pairing, documenting |
| 9 | **Learning something new fast** | Ktor/backend/KMP through DevMastery and MedicaLab, applied to a real need |
| 10 | **User impact / accessibility** | accessibility settings (text size, high contrast) for older doctors and patients: why it mattered and the result |

**Also prepare:**
- "Tell me about yourself" (90 seconds: present → past highlights → why this role),
- "Why are you leaving / why this company?",
- "Your biggest weakness" (a real one + what you're doing about it),
- "A time you received tough feedback".

### Questions to ask them
- "What does success look like for this role in 6 months?"
- "How are architecture decisions made? Who owns the design system?"
- "What's your release process and app quality situation (crash-free rate, release frequency)?"
- "How do mobile and backend teams collaborate on APIs?"
- "What's the biggest technical challenge the mobile team faces this year?"
- "How does career progression work for senior ICs?"

---

## 4. Portfolio: making your skills visible

### MedicaLab as the flagship project
A public repository that demonstrates senior-level engineering:

```markdown
# MedicaLab — doctor appointment platform (Android + KMP + Ktor)

[![CI](badge)](link) [![Coverage](badge)](link) [![License: MIT](badge)](link)

<1-paragraph pitch + 3 screenshots/GIF (EN + AR RTL + dark mode)>

## Features
- Offline-first appointments (Room + outbox + WorkManager sync)
- Booking with double-booking prevention (Postgres exclusion constraint + idempotency keys)
- Accessibility: TalkBack, font scaling to 200%, RTL Arabic, high contrast
- Push reminders in the clinic's time zone (DST-safe)

## Architecture
<C4 container diagram + module graph image>
- UDF/MVVM, Compose, Hilt/Koin, KMP shared domain & data
- Backend: Ktor, PostgreSQL, Redis, Cloud Run, Terraform

## Engineering practices
- Tests: unit, Compose UI, screenshot (Roborazzi/Paparazzi), Testcontainers
- CI: lint, Detekt, tests, Macrobenchmark, baseline profiles, Play internal track
- ADRs in docs/adr, design docs in docs/design

## Getting started
<run commands; docker compose up; emulator 10.0.2.2>

## Decisions & trade-offs
<links to ADRs: why Ktor, why exclusion constraints, why KMP for logic only>
```

**What reviewers look for (in about 2 minutes):**
- a clear README,
- screenshots,
- architecture clarity,
- tests and CI badges,
- sensible commits,
- **evidence of decision-making** (ADRs),
- no secrets in the repo.

### Blog posts (2 to start, then 1 per month)
Write about what you actually solved:
1. **"Making a Compose app survive 200% font scaling"**: nonlinear font scaling, `ScaledDensity`,
   fit-or-stack rows with `TextMeasurer`, chrome caps. A real, uncommon, valuable topic.
2. **"The day a Material3 minor version crashed our app: binary compatibility for Android
   libraries"**: AAR builds against one version, runtime on another, and prevention.

Other ideas:
- double-booking prevention end to end,
- design system migration lessons,
- shimmer/empty-state conventions,
- KMP for a health app.

**Where:**
- your own blog (Hashnode or dev.to with a custom domain, or a static site),
- cross-post to Medium / ProAndroidDev publication,
- share on LinkedIn with a short summary,
- submit to Android Weekly / Kotlin Weekly newsletters.

### Other proof
- **Conference or meetup talks** (GDG Cairo, Droidcon, Kotlin user groups): your file-03 talk can
  become a meetup talk.
- **Open source** (section 6).
- A **Google Developer Expert (GDE)** path in the long term (community contributions + expertise).

---

## 5. CV, LinkedIn and negotiation

### CV for senior mobile roles
- **One or two pages**, reverse chronological, clean and ATS-friendly (simple formatting, standard
  headings, a PDF).
- **Headline:** "Senior Android Engineer: Kotlin, Jetpack Compose, design systems, accessibility".
- **Bullets = impact, not duties.** Formula: **accomplished X, measured by Y, by doing Z**:
  - ❌ "Responsible for UI development using Compose."
  - ✅ "Led migration of 40+ screens across two medical apps to a shared Compose design system,
    cutting UI code duplication by ~35% and making new screens ~2× faster to build."
  - ✅ "Re-engineered font scaling (capped nonlinear scaling, flexible layouts), making both apps
    usable at 200% text size for older doctors and patients."
  - ✅ "Diagnosed a production crash caused by library binary incompatibility; shipped a hotfix in
    6 h and added CI safeguards."
- **Skills section:** grouped (Languages, Android/Compose, Architecture, Testing, CI/CD, Backend,
  Cloud). Only what you can discuss deeply.
- Links: GitHub (MedicaLab), blog, LinkedIn, and Play Store links to apps you worked on.
- Tailor the top bullets to each role's job description (keywords matter for ATS and recruiters).

### LinkedIn
- **Headline** with role + specialties (not just "Android Developer at X").
- **About:** a 3–5 line story + specialties + what you're looking for.
- **Featured:** MedicaLab, blog posts, talks.
- Experience bullets matching your CV impact statements.
- **Open to Work** (recruiters-only visibility if you're currently employed).
- Post occasionally (lessons learned, blog links). Engage thoughtfully in Android communities.

### Job search strategy
- **Target list:** companies in your market (Egypt / MENA: fintech, health-tech, delivery, mobility,
  e-commerce) + **remote-first international companies** (EU/Gulf/US remote roles; check
  contractor/EOR arrangements and time-zone overlap).
- **Referrals have the highest conversion rate:** reach out to people you know or engineers you've
  interacted with in communities. A short, specific message works best.
- Track applications in a spreadsheet (company, role, stage, contacts, next step, date).
- Run **practice interviews** with lower-priority companies first.

### Salary negotiation basics
- **Research ranges:** levels.fyi (international), Glassdoor, local communities and surveys,
  recruiters. Remote salaries vary widely by company policy.
- **Let them name a number first** when possible. If asked, give a **researched range** with your
  target near the bottom: "Based on my research for senior Android roles with this scope, I'm
  looking at X–Y."
- **Negotiate total compensation:** base, bonus, equity (understand vesting and valuation), remote
  allowance, learning budget, equipment, title/level (**level matters more long term than a small
  base difference**), start date, and vacation.
- **Always negotiate politely**, once or twice, with reasons (competing offers, scope, market data).
  Most offers have room.
- Get the final offer **in writing**. Don't accept on the spot: "Thank you, I'm excited. Can I get
  back to you by Thursday?"

---

## 6. Open-source contributions as proof

**Why:** public, verifiable evidence of code quality, collaboration and communication with
maintainers you don't know.

**How to start:**
1. **Use what you know:** libraries you depend on (Coil, Ktor, Koin, Turbine, Detekt rules,
   Compose-related libraries, KMP libraries, Now in Android samples).
2. **Start small:** docs fixes, sample improvements, tests, reproducing bugs with minimal
   projects. Look for `good first issue` / `help wanted` labels.
3. **Read CONTRIBUTING.md**, follow the code style, and **discuss larger changes in an issue
   first**.
4. Write excellent PR descriptions (file 02). Be patient and responsive with maintainers.
5. **Bug reports are contributions too:** minimal reproductions in a sample project are gold for
   maintainers (and teach you deep debugging).
6. **Publish your own small libraries** extracted from real work (e.g., a font-scale-capping
   utility, Compose shimmer helpers, a KMP time-zone slot utility) with docs, tests, CI, and
   Maven Central publishing (Phase 9).
7. **Consistency beats bursts:** a few meaningful contributions over months tell a better story
   than 50 typo PRs in a week.

---

## Pitfalls

1. Grinding LeetCode only, and neglecting system design and behavioral rounds (they decide the
   level).
2. Answering Android questions with textbook definitions and no real examples.
3. Stories that say "we" without your specific actions and results.
4. A portfolio repo without a README, screenshots, tests, or with committed secrets.
5. A CV listing duties and technologies instead of impact.
6. Applying cold to hundreds of jobs instead of targeted applications + referrals.
7. Accepting the first offer without negotiating, or negotiating aggressively instead of
   collaboratively.

---

## Interview / reflection questions

1. Tell me about yourself (90 seconds).
2. What's the most complex technical problem you've solved recently?
3. How would you architect a new medical appointment app today?
4. What are you proudest of in your career so far?
5. Where do you want to be in three years?
6. Why should we hire you for a senior role?

---

## Exercises

1. **10 STAR stories:** write all ten from the table above, in STAR format with numbers (estimate
   honestly where exact data isn't available). Practice saying each aloud in two minutes.
2. **Three mock interviews (one of each type):**
   - coding (45 min, Pramp/interviewing.io or a friend),
   - Android deep dive (20 random questions from the bank),
   - mobile system design ("design a doctor booking app").
   Record them or get written feedback. Write three improvements per mock.
3. **Publish MedicaLab:** a strong README (template above), screenshots and a GIF, architecture
   diagram, CI badges, ADRs, no secrets (scan with gitleaks). **Publish two blog posts** (the
   font-scaling and binary-compatibility topics) and share them.
4. **CV + LinkedIn refresh:** rewrite your CV with 8–12 impact bullets, update your LinkedIn
   headline/About/Featured, and get feedback from one senior engineer.
5. **First open-source contribution:** find a `good first issue` in a library you use and submit a
   PR (or a high-quality bug report with a reproduction).

---

## Resources (with what you'll learn there)

### Interview preparation
- **Cracking the Coding Interview** (Gayle Laakmann McDowell) and **Beyond Cracking the Coding Interview** (McDowell, Aline Lerner, et al., 2025)
  - Problem-solving approaches, patterns, and (in the new book) how interviews are evaluated today
    and how to practice effectively.
- **NeetCode roadmap**: https://neetcode.io/roadmap and **LeetCode**: https://leetcode.com/
  - Pattern-based problem lists (NeetCode 150) with video explanations.
- **Android interview questions repos**: e.g., https://github.com/amitshekhariitbhu/android-interview-questions and https://github.com/MindorksOpenSource/android-interview-questions (check freshness)
  - Large curated question banks. Use them for self-quizzing, and update the answers to modern
    Compose/coroutines practice.
- **"Mobile System Design Interview"** (Manuel Barbero and Tjeerd in 't Veen, ByteByteGo) and **weeeBox/mobile-system-design** (GitHub)
  - The framework and worked examples (Phase 13, file 02).
- **interviewing.io** / **Pramp** (free peer mocks) / **Exponent**
  - Mock interviews with peers or engineers, and recorded examples of real interviews.
- **Tech Interview Handbook**: https://www.techinterviewhandbook.org/
  - Free and comprehensive: coding patterns, behavioral questions, resume tips, and negotiation.

### Behavioral and career
- **"The STAR method explained"** and the behavioral sections of **Tech Interview Handbook**
  - Templates, common questions, and examples.
- **Amazon Leadership Principles**: https://www.amazon.jobs/content/en/our-workplace/leadership-principles
  - Many companies ask similar behavioral themes. Use them to brainstorm stories (ownership, dive
    deep, disagree and commit).
- **The Tech Resume Inside Out** (Gergely Orosz)
  - How tech resumes are read, impact bullets, and senior-level resumes (written by an ex-Uber
    engineering manager).
- **levels.fyi**: https://www.levels.fyi/ and **"Ten Rules for Negotiating a Job Offer"**, Haseeb Qureshi (Free Code Camp / haseebq.com, 2016)
  - Compensation data, and the classic practical negotiation guide.

### Portfolio and open source
- **"How to write a good README"** / **Make a README**: https://www.makeareadme.com/
  - README structure and examples.
- **"Open Source Guides"** (GitHub): https://opensource.guide/how-to-contribute/
  - How to find projects, make contributions, and communicate with maintainers.
- **Android Weekly**: https://androidweekly.net/ and **Kotlin Weekly**: https://kotlinweekly.net/
  - Stay current, and submit your blog posts for wider reach.
- **ProAndroidDev** (Medium publication): https://proandroiddev.com/
  - A popular Android publication that accepts community articles.

---

## Checklist

- [ ] I prepared for all four interview types
- [ ] I can answer the Android question bank with my own examples
- [ ] I have ten STAR stories with numbers
- [ ] MedicaLab is public with a strong README, and two blog posts are published
- [ ] My CV and LinkedIn show impact, and I know my target salary range
- [ ] I made at least one open-source contribution

## My notes

_Write your 5-line summary here after finishing the file._
