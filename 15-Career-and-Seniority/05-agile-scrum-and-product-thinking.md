# Agile, Scrum and Product Thinking

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01 (what senior means) and 02 (code review and collaboration)

## Why it matters

Juniors receive tasks. Seniors help decide **which** tasks matter, **how big** they are, and **how
to ship them safely in small steps**. Most companies run some form of Agile (Scrum, Kanban, or a
mix). Interviewers ask "how do you estimate?", "what do you do when the sprint goes wrong?" and
"tell me about a time you pushed back on a requirement".

**Product thinking** (understanding users, metrics and trade-offs) is what turns a good engineer
into the person the team relies on for decisions. In a medical product it also protects patients:
someone has to ask "what happens if this shows the wrong appointment time?".

---

## 1. Agile in one page

The **Agile Manifesto** (2001) values:
- individuals and interactions over processes and tools,
- **working software** over comprehensive documentation,
- customer collaboration over contract negotiation,
- **responding to change** over following a plan.

The core idea: **deliver small increments, get feedback, adjust.** Every method below is one way
to do that. "Agile" doesn't mean "no planning" or "no documentation". It means planning and
documenting **just enough**, often.

---

## 2. Scrum

**Roles (accountabilities):**
- **Product Owner:** owns the product backlog and its order (value).
- **Scrum Master:** helps the team use Scrum well and removes blockers. A coach, not a manager.
- **Developers:** everyone who builds the increment (engineers, QA, designers in some teams).

**Events** (for a typical 2-week sprint):

| Event | Purpose | Senior behavior |
|---|---|---|
| Sprint planning | choose the sprint goal and the backlog items, plan the first tasks | push for **one clear sprint goal**; flag risks and dependencies early |
| Daily scrum (15 min) | inspect progress toward the goal, re-plan the day | talk about blockers and the goal, not a status report to the manager |
| Sprint review | show the increment to stakeholders, get feedback | demo working software on a real device, not slides |
| Retrospective | improve how the team works | bring data (cycle time, bugs, incidents); turn one idea into a real action item |
| Backlog refinement (ongoing) | clarify, split and estimate upcoming items | split big stories, write acceptance criteria, find technical unknowns |

**Artifacts:** product backlog, sprint backlog, and the **increment** (working, done software),
plus the commitments: product goal, sprint goal, **Definition of Done**.

**A Definition of Done for a mobile team (example):**
- code reviewed, CI green (unit, UI and screenshot tests),
- strings in EN/AR/FR, RTL checked, accessibility checked (TalkBack, font scale),
- analytics events added (no PHI),
- feature flag configured, with a rollback plan,
- release notes written,
- QA verified on the minimum SDK and on a small and a large screen.

---

## 3. Kanban

- Visualize the work on a board (To do → In progress → Review → QA → Done).
- **Limit work in progress (WIP):** for example, at most 2 items in review per person. Finishing
  beats starting.
- Manage **flow** with metrics:
  - **Cycle time:** how long an item takes from start to done.
  - **Throughput:** items finished per week.
  - **Work item age:** how long items in progress have been open (it catches stuck work early).
- No sprints required. Works well for teams with many interruptions (support, bugs,
  maintenance).
- Many teams use "Scrumban": sprints for planning rhythm, plus WIP limits and flow metrics.

**Shape Up** (Basecamp) is another model: 6-week cycles, work is **shaped** (problem, appetite,
rough solution) before it's given to a team, and there's a 2-week cool-down. Its idea of
**appetite** ("how much time is this worth?" instead of "how long will it take?") is useful in
any process.

---

## 4. User stories and acceptance criteria

**User story:** "As a **doctor**, I want to **see today's appointments grouped by clinic**, so
that **I know where to go next**."

**INVEST:** Independent, Negotiable, Valuable, Estimable, Small, Testable.

**Acceptance criteria** (Given / When / Then, which also map directly to tests):
```
Given I have appointments in 2 clinics today
When I open the Calendar tab
Then I see appointments grouped under each clinic name, ordered by time
And  cancelled appointments are hidden unless I enable "Show cancelled"

Given I have no appointments today
When I open the Calendar tab
Then I see the empty state "No appointments today" with a "Add availability" button
```

Senior additions that are often missing:
- **Edge cases:** time zones (doctor in Cairo, patient abroad), Arabic/RTL, offline mode, slow
  network, process death, very long names.
- **Non-functional requirements:** performance ("the list shows in < 1 s with 200
  appointments"), accessibility, privacy ("no patient names in notifications on the lock screen").
- **Analytics:** what event proves this feature works?
- **Rollout:** flag name, rollout plan, kill switch.

### Splitting big stories
Split **vertically** (thin slices of user value through all layers), not horizontally ("backend
story", "UI story").
- **By workflow step:** book → pay → confirm.
- **By rule:** basic booking first, then cancellation rules.
- **By data / variations:** cards first, then wallets.
- **By platform or market:** Egypt first, then France.
- **Happy path first**, then errors and edge cases (but before release).
- **Spike:** a time-boxed investigation (for example "1 day to test Health Connect reading on 3
  devices") when the unknowns are too big to estimate.

---

## 5. Estimation

**Why estimate at all?** To decide whether something is **worth doing**, to plan dependencies
(the backend must be ready first), and to find hidden complexity early. The conversation is worth
more than the number.

**Methods:**
- **Story points** (relative size: effort + complexity + uncertainty, often Fibonacci 1, 2, 3, 5,
  8, 13) with **planning poker**. Everyone shows their estimate at once, and the high and low
  estimators explain. The discussion surfaces unknowns.
- **T-shirt sizes** (S/M/L/XL) for roadmap-level planning.
- **Time ranges with confidence:** "3–5 days, 70% confident; the risk is the Paymob sandbox". This
  is more honest than a single number.
- **#NoEstimates:** slice everything small and similar, then forecast from throughput ("we finish
  about 6 items a week; 30 items ≈ 5 weeks"). **Monte Carlo** forecasting on historical cycle
  times gives dates with probabilities.

**Senior estimation habits:**
- Break work down until each piece is ≤ 1–2 days. Unknowns become visible.
- Include the **invisible work**: tests, translations, accessibility, analytics, code review, QA,
  release, store review, migration, documentation.
- **Communicate uncertainty and update early.** "This is going to take longer than we said,
  because X. Options: cut Y, or move the date" is a senior sentence. Silence until the deadline
  is not.
- Never use story points to compare teams or as a productivity target. Velocity is a planning
  tool only.

---

## 6. When the sprint goes wrong

| Situation | What a senior does |
|---|---|
| A story is much bigger than estimated | say so immediately, propose a smaller slice that still meets the sprint goal, move the rest |
| A production incident takes 2 days | handle the incident first (Phase 12, incident response), then re-plan openly with the PO |
| A stakeholder adds "urgent" work mid-sprint | ask what it replaces; make the trade-off visible to the PO instead of silently absorbing it |
| Requirements are unclear in the middle of the work | stop and ask; write down the decision in the ticket |
| The team always carries over work | look at the data in the retro: too much WIP, stories too big, too many interruptions? Change one thing |
| Tech debt slows every sprint | quantify it ("every change to booking takes +2 days because of X"), propose a plan with a capacity budget (for example 15–20% per sprint) |

---

## 7. Product thinking for engineers

### Understand the problem before the solution
- Ask **"what problem are we solving, for whom, and how will we know it worked?"**
- Talk to users when you can. Watch a doctor use the app in a real clinic for an hour. You'll
  find problems no ticket mentions. (*The Mom Test* teaches how to ask questions that get honest
  answers.)
- Separate **outcomes** (fewer no-shows) from **outputs** (an SMS reminder feature).

### Metrics
- **North Star metric:** the value users get, for example "completed appointments per week".
- **Funnels:** search → doctor profile → slot selected → paid → confirmed. Where do users drop?
- **HEART framework (Google):** Happiness, Engagement, Adoption, Retention, Task success. Pick
  **goals → signals → metrics** for each feature.
- **Guardrail metrics:** crash-free users, ANR rate, support tickets, refund rate. A feature that
  improves conversion but doubles support tickets isn't a win.
- **A/B tests** for real uncertainty (Phase 16 file 04), with a hypothesis and decision rule
  written **before** the test starts.

### Prioritization
- **RICE:** (Reach × Impact × Confidence) / Effort.
- **MoSCoW:** Must / Should / Could / Won't (this time).
- **Cost of delay:** what do we lose each week we don't ship this? (A regulatory deadline has a
  very high cost of delay.)
- **Risk-first for medical features:** patient safety, privacy and legal requirements come before
  "nice to have", even when the scores say otherwise.

### Working with designers and PMs
- Join **early**, in discovery, not after the Figma file is "final". Point out the expensive
  parts and suggest cheaper alternatives with almost the same value.
- Review designs for **states**: loading, empty, error, offline, long text, RTL, dark mode, large
  font, tablet. (This is exactly why the CLAUDE.md rules for Pro insist on shimmer and empty
  states.)
- Agree on a **design system** (Phase 3 file 06). Component-level decisions save weeks.
- When you disagree, bring **data or a prototype**, propose options, then **disagree and commit**
  once a decision is made.

### Writing a short product/tech spec (PRD + tech notes)
1. Problem and target users.
2. Goals and non-goals.
3. Success metrics and guardrails.
4. User stories with acceptance criteria.
5. Design links and states.
6. Technical approach, risks, open questions (link an ADR or design doc, Phase 13 file 03).
7. Rollout plan (flags, stages, kill switch), and support and analytics plans.

---

## 8. Roadmaps, OKRs and stakeholders

- **Roadmaps:** "Now / Next / Later" roadmaps communicate priorities without fake dates for
  uncertain work.
- **OKRs:** an Objective ("Doctors trust MedicaProf for their daily schedule") with measurable Key
  Results ("weekly active doctors +20%", "schedule-related support tickets −30%"). Engineers
  should be able to connect their work to a key result.
- **Stakeholders:** clinic owners, doctors, support, sales, legal/compliance. Map who must be
  **consulted** vs **informed**. Over-communicate on anything touching patient data or payments.
- **Saying no:** "Not now, because X is more important for goal Y. Here's what it would take,
  and when we could revisit it." Always offer an alternative or a smaller version.

---

## 9. Engineering health metrics (DORA)

The **DORA metrics** (from *Accelerate*) measure delivery performance:
- **Deployment frequency** (for mobile: release frequency, plus server deploys),
- **Lead time for changes** (commit → in users' hands; for mobile, include store review and
  staged rollout),
- **Change failure rate** (releases that need a hotfix or rollback),
- **Time to restore service** (also: time to halt a staged rollout or flip a kill switch).

Use them to improve the **system** (CI speed, test reliability, release automation), never to
rank individuals.

---

## Pitfalls

- "Agile" as an excuse for no planning, no docs, or constant scope changes.
- Daily standups that turn into 45-minute status meetings.
- Horizontal stories ("backend part") that deliver no user value alone.
- Estimates without the invisible work (tests, translations, QA, store review).
- Hiding delays until the deadline.
- Velocity used as a performance target, so points inflate.
- Retros without action items, or with ten items and no owner.
- Building exactly what the ticket says without asking about the problem.
- Shipping features without metrics, so nobody knows if they worked.
- Treating medical safety and privacy as "nice to have" in prioritization.

---

## Interview questions

1. Describe Scrum's events and what each one is for.
2. Scrum vs Kanban: when would you choose each?
3. How do you estimate a feature you've never built before?
4. How do you split a large feature into small, valuable stories?
5. Tell me about a time a project was late. What did you do?
6. How do you handle a stakeholder who adds urgent work mid-sprint?
7. How do you decide if a feature was successful?
8. How do you balance tech debt and new features?
9. What are the DORA metrics, and how do they apply to mobile?
10. Tell me about a time you disagreed with a product decision.

---

## Exercises

1. **Definition of Done.** Write a DoD for MedicaProf / Pro (use section 2 as a start) and share
   it with your team.
2. **Story writing.** Take a real upcoming feature (for example "Add Clinic" or phone validation
   errors) and write the user stories, acceptance criteria (Given/When/Then), edge cases and
   analytics events.
3. **Splitting practice.** Split "Online payment for appointments" (file 04 of Phase 17) into at
   least 6 vertical slices, each one shippable behind a flag.
4. **Forecast.** Export the last 3 months of tickets. Compute cycle time and throughput, and
   forecast the next milestone with a simple Monte Carlo spreadsheet.
5. **HEART metrics.** Choose goals, signals and metrics for the Calendar feature, including
   guardrails.
6. **Mini PRD.** Write a 2-page spec for "home blood pressure sharing" (Phase 17 file 09) using
   the template in section 7, including risks and the rollout plan.
7. **STAR stories.** Prepare 3 interview stories (late project, disagreement, improving a
   process) in STAR format (file 04).

---

## Resources (with what you'll learn there)

### Official guides and primary sources
- **Manifesto for Agile Software Development** and its **12 principles**: https://agilemanifesto.org/
  - The four values and the principles behind them, in the authors' own words.
- **The Scrum Guide (2020)**: https://scrumguides.org/
  - The official, short definition of Scrum: accountabilities, events, artifacts, commitments.
- **The Kanban Guide**: https://kanbanguides.org/
  - Flow, WIP limits and flow metrics (cycle time, throughput, work item age).
- **Shape Up (Ryan Singer, Basecamp), free online book**: https://basecamp.com/shapeup
  - Appetite, shaping, betting, 6-week cycles, and hill charts.
- **DORA research and the "four keys"**: https://dora.dev/
  - Delivery metrics definitions, benchmarks, and the capabilities that improve them.
- **Google HEART framework** (paper "Measuring the User Experience on a Large Scale", Rodden, Hutchinson, Fu)
  - Goals → signals → metrics for product features.

### Books
- **"User Stories Applied"** and **"Agile Estimating and Planning"** (Mike Cohn)
  - Writing and splitting stories, story points, velocity and release planning.
- **"Inspired: How to Create Tech Products Customers Love"** (Marty Cagan)
  - Product discovery, empowered teams, and the roles of PM, design and engineering.
- **"The Mom Test"** (Rob Fitzpatrick)
  - How to talk to users and get honest, useful answers.
- **"Accelerate"** (Forsgren, Humble, Kim)
  - The research behind the DORA metrics and the practices of high-performing teams.
- **"When Will It Be Done?"** (Daniel Vacanti)
  - Probabilistic forecasting with flow metrics and Monte Carlo simulation.
- **"Continuous Discovery Habits"** (Teresa Torres)
  - Weekly customer touchpoints and opportunity solution trees.

### Articles (search by exact title)
- **"Humanizing Work: The Humanizing Work Guide to Splitting User Stories"** (Richard Lawrence, Peter Green)
  - The best-known patterns for splitting stories vertically, with a flowchart.
- **"Story points are not hours"** / **"Why I don't use story points"** (Ron Jeffries and others; search by title)
  - The debate about estimation, from one of the people who popularized story points.
- **"RICE: Simple prioritization for product managers"** (Intercom blog)
  - The RICE scoring model, with examples.
- **"Lenny's Newsletter"** (lennysnewsletter.com), for example the posts on metrics and prioritization
  - Practical product management advice from many companies.
- **"Disagree and commit"** (Amazon leadership principle "Have Backbone; Disagree and Commit")
  - How to disagree openly and then fully support the decision.

---

## Checklist

- [ ] I can explain Scrum and Kanban and choose between them
- [ ] I write stories with acceptance criteria, edge cases and analytics
- [ ] I split work into vertical slices and estimate with stated uncertainty
- [ ] I raise delays early with options
- [ ] I define success metrics and guardrails for my features
- [ ] I have STAR stories ready for process and product questions

## My notes

_Write your 5-line summary here after finishing the file._
