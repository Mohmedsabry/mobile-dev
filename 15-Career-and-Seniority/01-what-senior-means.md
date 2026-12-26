# What 'Senior' Actually Means

> **Status:** ✅ Written in full · **Time:** ~4 hours (+ ongoing practice) · **Prerequisites:** none (read any time)

## Why it matters

Seniority isn't years of experience or the number of libraries you know. It's **the scope of
problems you can be trusted to own** and **the impact you have on outcomes and on other
engineers**. Many strong coders plateau at "mid-level" because they keep optimizing technical
skill while the next level needs:
- judgment,
- ownership,
- communication,
- multiplying others.

This file makes those expectations explicit, so you can practice them on purpose.

---

## 1. Engineering levels

Titles vary by company. The **expectations** are fairly consistent:

| Level | Scope | Autonomy | Impact | Typical signals |
|---|---|---|---|---|
| **Junior** (L3 / E3 / SE I) | well-defined **tasks** | needs guidance on approach | own code quality | learns the codebase and tools, asks good questions, delivers small features with help |
| **Mid** (L4 / E4 / SE II) | **features** | independent on known problems | team delivery | designs and ships features end to end, writes solid tests, reviews peers, unblocks themselves |
| **Senior** (L5 / E5) | **problems / projects** (multi-week, ambiguous) | **sets direction** for their area | team + adjacent teams | turns vague goals into plans, makes sound trade-offs, anticipates risks, raises the team's quality, mentors, influences without authority |
| **Staff** (L6 / E6) | **multi-team / org problems** | defines what problems to solve | org-wide | technical strategy, cross-team architecture, solves problems nobody owns, grows seniors |
| **Principal** (L7+) | company / industry | sets long-term technical vision | company | shapes the company's technical future |

**Archetypes at staff level** (Will Larson): **Tech Lead** (guides a team's execution),
**Architect** (owns a domain's technical direction), **Solver** (parachutes into the hardest
problems), **Right Hand** (extends an executive's reach).

**Mobile-specific senior signals:**
- owns app architecture decisions (modularization, offline strategy),
- the design system (like `newdesign`),
- performance and stability budgets (crash and ANR rates),
- release health (staged rollouts, monitoring),
- platform upgrades (targetSdk, Compose and AGP migrations),
- cross-platform strategy (KMP),
- collaboration with backend on API contracts,
- **accessibility and i18n done right by default**.

---

## 2. Ownership: from tasks to problems to outcomes

```
Junior:  "I finished the ticket."                         (output)
Mid:     "The feature works, is tested, and shipped."     (delivery)
Senior:  "Bookings from Android went up 12% and the       (outcome)
          double-booking complaints stopped; here's the
          dashboard, and here's what we do next."
```

**Ownership behaviors:**
- **Understand the why:** what user or business problem does this solve? How will we know it
  worked (a metric)?
- **Own the problem end to end:** design → implementation → tests → rollout → monitoring →
  follow-up fixes → documentation. "Done" means **working for users in production**, not merged.
- **Surface problems early:** risks, delays, and scope issues are raised **as soon as you see
  them**, with options. Bad news early is a gift. Bad news late is a crisis.
- **Close loops:** if you say "I'll look into it", report back even when the answer is "it's not
  worth it".
- **Fix the class of bug, not the instance:** the Slider crash → a binary-compatibility check in
  CI plus a note in the memory/ADR, not just a code patch.
- **Care about what's nobody's job:** flaky tests, slow builds, missing docs, the onboarding
  experience.

**Example from your own work:** the large-font accessibility fixes in MedicaProf and Pro:
- investigating the root cause (fixed heights, nonlinear font scaling),
- choosing a systemic approach (`ScaledDensity`, `heightIn(min=)`, `LimitFontScale`),
- applying it across both apps and the shared design library,
- that's **senior-shaped work**. Make it visible (section 6).

---

## 3. Technical judgment

### Trade-offs, always
There are no best solutions, only trade-offs **for a context**. Senior engineers make the context
explicit:
- **Requirements:** what actually matters here (correctness? time to market? battery?)
- **Constraints:** team size and skills, deadlines, existing systems, budget.
- **Time horizon:** a prototype for a demo next week ≠ a core system for five years.

Questions to ask about any decision:
1. What problem does this solve, and do we actually have it?
2. What are two or three alternatives, including "do nothing"?
3. What does each cost now and later (complexity, maintenance, operations, hiring)?
4. **How reversible is it?**
5. How will we know if it was wrong?

### Reversibility (one-way vs two-way doors)
- **Two-way doors** (easily reversed: a UI layout, an internal function, a feature flag
  experiment): **decide fast**, delegate, learn by doing.
- **One-way doors** (expensive to reverse: public API contracts, database schemas, choosing a
  cross-platform framework, data deletion, security models): **slow down**, write a design doc,
  get review, prototype.
- **Make doors two-way when possible:** feature flags, abstractions at volatile boundaries,
  expand/contract migrations, versioned APIs.

### "Choose boring technology" (Dan McKinley)
- Each company has a limited number of **innovation tokens**. Spend them where they create a
  competitive advantage, not on infrastructure fashion.
- Boring = **well-understood failure modes**, documentation, hiring pool, and Stack Overflow
  answers.
- For MedicaLab: Postgres + a monolith + a managed platform is boring and **correct**. A
  Kafka + microservices + Kubernetes stack for 20 req/s spends tokens for nothing.

### Other judgment heuristics
- **YAGNI**, but **design for change at known volatile points** (payment providers, APIs from
  partners).
- **Optimize for readability and deletion:** code is read 10× more than written, and the easiest
  code to change is code that's easy to delete.
- **Measure before optimizing** (Phase 7).
- **Prefer simple and correct over clever.**
- **Know when "good enough" is good enough**, and say so explicitly ("We're accepting X because
  Y; we'll revisit if Z").
- **Disagree and commit:** argue with data, then fully support the decision once it's made.

---

## 4. Estimation, planning and managing ambiguity

### Estimation that works
- **Break work down** until pieces are about 1–2 days. Unknowns become **spikes** (time-boxed
  investigations).
- **Estimate in ranges with confidence:** "3–5 days, 80% confident; the risk is the payment
  provider's sandbox".
- **Account for everything:** tests, code review cycles, QA, release process, translations (AR/FR!),
  accessibility checks, docs, rollout monitoring. Integration is where estimates die.
- **Reference-class forecasting:** compare with similar past work ("the last two screen
  refactors took 4 days each, not 2").
- **Track estimate vs actual**, and learn your multiplier.
- **Communicate changes early:** when new information changes the estimate, update stakeholders
  immediately with options (cut scope, add time, accept risk).

### Planning a project
1. **Goal and success metrics** (outcome, not output).
2. **Milestones** that each deliver something verifiable (a vertical slice first: a thin end-to-end
   path beats finishing layers separately).
3. **Risks first:** do the riskiest or most unknown part early (the "tracer bullet").
4. **Dependencies** (backend APIs, design, legal review) identified and owners agreed.
5. **Rollout plan** (feature flags, staged rollout, monitoring, rollback).
6. **Regular, brief status updates** (Phase 15, file 03).

### Managing ambiguity
Senior-level problems arrive vague: "Doctors complain the app is slow", "We need to support
clinics in Saudi Arabia". The approach:
1. **Clarify the problem:** talk to users and stakeholders, gather data (which screens? which
   devices? what is "slow"?).
2. **Frame it:** write a short problem statement + goals + non-goals. Share it to confirm
   alignment.
3. **Explore options cheaply:** spikes, prototypes, back-of-the-envelope numbers.
4. **Decide and document** (a design doc or ADR). Make the reversible parts move fast.
5. **Iterate:** deliver the first slice, measure, adjust.

**Comfort with not knowing** is a senior trait. Saying "I don't know yet, here's how I'll find
out by Thursday" builds more trust than a confident guess.

---

## 5. Mentoring and raising the team's level

**Your impact multiplies** when others become better because of you.

**Ways to raise the level:**
- **Code reviews that teach:** explain the why, link to resources, and praise good patterns
  (file 02).
- **Pairing:** pair on hard problems with less experienced engineers. Let them drive.
- **Documentation and examples:** a "how we build screens" guide (like `REFACTORING_RULES.md`!),
  templates, sample implementations, ADRs.
- **Tooling that encodes standards:** lint rules, Detekt checks, Konsist architecture tests,
  CI checks, PR templates. Automate what you'd otherwise repeat in reviews.
- **Knowledge sharing:** short internal talks, "lunch and learns", write-ups of incidents and
  learnings.
- **Delegation as growth:** give stretch tasks with support ("you own the accessibility audit;
  let's sync twice a week").
- **Onboarding:** improve the onboarding docs every time someone new joins.

**Mentoring well:**
- **Ask before telling:** "What have you tried? What do you think is happening?" builds problem
  solving, not dependence.
- Tailor to the person's goals (Do they want depth? Leadership? A platform switch?).
- Give **specific, timely feedback** (SBI: Situation → Behavior → Impact).
- **Sponsorship ≠ mentoring:** sponsors advocate for people in rooms they're not in (recommending
  them for projects and promotions). Senior engineers do both.
- Be patient. Remember what it felt like not to know.

---

## 6. Brag documents and tracking impact

Your manager and promotion committee **can't reward impact they don't know about**, and you'll
forget your own wins by review time.

### Brag document template (update weekly or biweekly: 10 minutes)

```markdown
# Brag document — <name> — 2026

## Goals this period
- Become the go-to person for app accessibility and design system work
- Lead the MedicaLab backend learning project to production quality

## Projects (impact first)
### Accessibility and large-font support — MedicaProf & Pro (Q4 2026)
- Problem: layouts broke at large font sizes (clipped text, overlapping buttons), excluding older doctors/patients.
- What I did: root-caused (fixed heights, Android 14 nonlinear font scaling); designed ScaledDensity cap (2.0×)
  + LimitFontScale for chrome + heightIn(min) conventions; applied across 2 apps + newdesign library.
- Impact: <N> screens fixed; accessibility settings shipped (text size + high contrast); <support tickets ↓ / rating ↑ if measured>.
- Links: PRs #…, ADR, before/after screenshots.

### Design system migration (newdesign)
- …

## Collaboration & leadership
- Reviewed ~<N> PRs; wrote REFACTORING_RULES updates; onboarded <name>; presented "Compose stability" talk.

## Learning
- Completed DevMastery phases 1–<n>; built MedicaLab backend (Ktor + Postgres) with CI.

## Feedback received / quotes
- "…" — <colleague>, <date>

## Incidents & fixes
- Slider crash (Material3 binary incompatibility): diagnosed, fixed, added prevention (ADR/CI check).
```

**Tips:**
- **Quantify** where possible (crash-free rate 99.2 → 99.7%, build time 6 → 3 min, cold start
  −30%). If you can't measure it, describe the scope and who benefited.
- Include **glue work** (reviews, docs, mentoring, incident handling). It's real impact and often
  invisible.
- Share a summary with your manager before reviews, and use it for your CV (file 04).

---

## Pitfalls

1. Equating seniority with tenure or technology count.
2. Measuring yourself by output (tickets, lines) instead of outcomes.
3. Hiding problems until they're crises.
4. Over-engineering to look sophisticated. Chasing new technology.
5. Hero mode (solving everything yourself) instead of raising others.
6. Estimates as single numbers without risks. Not updating them.
7. Doing invisible work and never documenting impact.

---

## Interview / reflection questions

1. Tell me about a time you turned an ambiguous problem into a plan.
2. Describe a significant technical decision: the alternatives, the trade-offs, the outcome.
3. How do you decide how much design is needed before coding?
4. How have you made your team better (not just your own code)?
5. Tell me about an estimate that was wrong. What did you learn?
6. What's the difference between a mid-level and a senior engineer, in your view?

---

## Exercises

1. **Self-assessment.** Pick a public career ladder (e.g., Dropbox's, CircleCI's, or
   public career ladder examples). For each competency (technical skill, execution, collaboration,
   influence, ownership), rate yourself with **evidence**, and choose two growth areas for the
   next six months.
2. **Brag document.** Start it now and fill in the last six months: accessibility and large fonts,
   the BottomActionBarState refactor, design system migrations, the clinic and calendar flow
   refactors, the forgot-password redesign, DevMastery progress.
3. **Mentor someone through one feature.** Plan the kickoff (goals, design discussion), check-ins,
   reviews and a retro. Afterwards, write what worked and what you'd change.
4. **Decision journal.** For the next five technical decisions, write the decision, its
   alternatives, the expected outcome and its reversibility. Review them in three months.

---

## Resources (with what you'll learn there)

### Books
- **The Staff Engineer's Path** (Tanya Reilly, O'Reilly 2022)
  - Big-picture thinking, execution of large projects, and leveling up others. Useful well before
    staff level.
- **Staff Engineer: Leadership Beyond the Management Track** (Will Larson): https://staffeng.com/
  - Archetypes, operating at staff level, and many interviews with staff engineers (free stories
    online).
- **The Pragmatic Programmer, 20th anniversary ed.** (Hunt, Thomas)
  - Ownership ("Provide options, don't make lame excuses"), tracer bullets, estimation, and
    orthogonality. Timeless craft advice.
- **An Elegant Puzzle** (Will Larson)
  - Systems of engineering management. Helps seniors understand how organizations work.
- **The Manager's Path** (Camille Fournier)
  - Chapters on mentoring and tech lead roles are valuable for individual contributors too.

### Career ladders and frameworks
- **Engineering ladders collection**: https://github.com/bmoeskau/engineering-ladders
  - A collection of public career frameworks from tech companies (compare expectations per level).
- **Dropbox Engineering Career Framework**: https://dropbox.github.io/dbx-career-framework/
  - Detailed behaviors per level across craft, results, direction, and talent.
- **CircleCI Engineering Competency Matrix** (public spreadsheet; search "CircleCI engineering competency matrix")
  - A level-by-level matrix: technical skill, ownership, communication.

### Articles (search by exact title)
- **"On Being a Senior Engineer"**, John Allspaw (kitchensoap.com, 2012)
  - The classic: mature engineers seek feedback, understand non-technical areas, estimate well,
    and make trade-offs explicit.
- **"Choose Boring Technology"**, Dan McKinley (mcfunley.com, 2015)
  - Innovation tokens, and why boring technology lets you focus on the product.
- **"Get your work recognized: write a brag document"**, Julia Evans (jvns.ca, 2019)
  - Why and how to keep a brag document, with a template.
- **"Being Glue"**, Tanya Reilly (talk and blog post, 2019)
  - Glue work (the invisible work that makes teams succeed), and how to get credit for it.
- **"Software Engineering at Google"** (free online: https://abseil.io/resources/swe-book), chapters "How to Work Well on Teams" and "Knowledge Sharing"
  - Humility, respect, trust, and scaling knowledge across an organization.
- **"The Engineer/Manager Pendulum"**, Charity Majors (charity.wtf)
  - Career paths beyond senior: IC vs management, and moving between them.

---

## Checklist

- [ ] I can describe expectations at each level with examples
- [ ] I completed a self-assessment against a public ladder
- [ ] My brag document covers the last six months with impact
- [ ] I apply reversibility and boring-technology thinking to decisions
- [ ] I mentored someone through a feature

## My notes

_Write your 5-line summary here after finishing the file._
