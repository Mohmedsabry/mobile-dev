# Communication and Technical Writing

> **Status:** ✅ Written in full · **Time:** ~4 hours (+ ongoing practice) · **Prerequisites:** none

## Why it matters

As you grow, **more of your impact flows through words**:
- design docs that align teams,
- status updates that build trust,
- incident write-ups that prevent repeats,
- explanations that help product managers make good decisions.

Clear writing is clear thinking made visible. For engineers working in English as a second
language, **clarity beats sophistication**. Simple, precise English is more professional than
complex sentences.

---

## 1. Writing for an audience: the pyramid principle

### Know your reader
Before writing, answer:
1. **Who** will read this (an engineer, a PM, an executive, a doctor using the app)?
2. **What do they need** to do after reading (decide, approve, implement, be informed)?
3. **What do they already know** (jargon, context)?
4. **How much time** will they spend (5 seconds? 5 minutes?)?

### The pyramid principle (Barbara Minto): conclusion first

```
                ┌───────────────────────────────┐
                │  Main point / recommendation   │  ← first sentence
                └───────────────┬───────────────┘
          ┌─────────────────────┼─────────────────────┐
   Supporting argument 1  Supporting argument 2  Supporting argument 3
          │                     │                     │
     data / details        data / details        data / details
```

**Bad (chronological):**
> "On Monday I started investigating the crash reports. I looked at Crashlytics and saw many
> crashes on the settings screen. Then I checked the Material3 versions and found that the
> newdesign library was compiled against 1.4 while the app uses 1.5. After testing… so I think we
> should change the Slider."

**Good (pyramid):**
> "**The settings crash is fixed in 3.8.1. We should add a binary-compatibility check to CI to
> prevent this class of bug.** Cause: `newdesign` was compiled against Material3 1.4, and the app
> runs 1.5, where the `Slider` overload changed. Impact: 2.1% of sessions on the settings screen
> crashed for 2 days. Fix: replaced the changed overload; rebuilt newdesign against 1.5."

### Clarity rules for technical English
- **Short sentences** (about 15–20 words). One idea per sentence.
- **Active voice:** "The worker retries the job" rather than "The job is retried by the worker".
- **Concrete words and numbers:** "p95 latency rose from 300 ms to 1.2 s" instead of "it got a
  lot slower".
- **Consistent terms:** pick "appointment" and don't alternate with "booking", "reservation" and
  "visit".
- **Define acronyms** on first use (ANR, PHI, SLO).
- **Delete filler:** "basically", "in order to" → "to", "it should be noted that".
- **Use structure:** headings, bullet lists, tables for comparisons, code blocks for code.
- **Bold the key sentence** in long documents for skimmers.

---

## 2. Document types

### Design docs, RFCs and ADRs
Covered in depth in Phase 13, file 03. In short:
- **design doc:** context → goals/non-goals → proposal → alternatives → risks → rollout,
- **RFC:** a proposal seeking broad input,
- **ADR:** one decision, with context and consequences.

### Post-mortems (incident reviews), blameless

```markdown
# Post-mortem: Settings screen crash (Slider) — 2026-11-xx

**Status:** Complete · **Severity:** SEV-2 · **Author:** <you> · **Reviewers:** <team>

## Summary (3–4 sentences)
For ~2 days, 2.1% of sessions opening Settings crashed with NoSuchMethodError in Slider.
Cause: binary incompatibility — newdesign AAR built against Material3 1.4, app on 1.5.
Fixed in 3.8.1 (staged rollout paused at 20%, hotfix shipped within 6 h of detection).

## Impact
- Users affected: ~<N> (Crashlytics), crash-free users dropped 99.6% → 98.9%.
- Duration: <start> → <end> (UTC). No data loss.

## Timeline (UTC)
- 11-03 09:10 — 3.8.0 rollout to 20%.
- 11-04 08:40 — Crashlytics velocity alert on Settings.
- 11-04 09:05 — Rollout halted. Investigation started.
- 11-04 11:30 — Root cause identified (M3 version mismatch).
- 11-04 15:00 — 3.8.1 released to 20%; crash rate normal; 100% next day.

## Root cause
<technical explanation, with diagram/links>. Contributing factors: no check comparing compile-time
vs runtime dependency versions for the AAR; Settings not covered by UI tests on the release build.

## What went well
- Staged rollout limited impact; alert fired within 24 h.

## What went wrong
- Detection relied on users hitting the crash; no automated test opened Settings.

## Where we got lucky
- The crash was on a non-critical screen (not booking).

## Action items
| Action | Type | Owner | Due |
|---|---|---|---|
| Add binary-compatibility check / align M3 versions in newdesign build | prevent | <name> | 11-15 |
| Smoke UI test opening every top-level screen on release build in CI | detect | <name> | 11-20 |
| Document "avoid changed M3 overloads" in newdesign README / ADR | mitigate | <name> | 11-10 |
```

**Blameless:**
- focus on **systems and conditions** that allowed the failure, not on individuals ("the process
  allowed an AAR built against a different M3 version", not "X forgot to update"),
- people describe their actions honestly only when they're safe,
- ask **"how did this make sense at the time?"** and the **5 whys** (but don't stop at a single
  root cause: incidents usually have several contributing factors).
- **Action items must be specific, owned and tracked.** Otherwise the post-mortem is theater.

### Status updates

```markdown
**MedicaLab backend — weekly update (Dec 19)**
🟢 On track for Jan 15 beta.

**Done**
- Booking API with idempotency + exclusion constraint (concurrency test passing).
- Cloud Run + Cloud SQL deployed to dev via Terraform.

**Next**
- Reminder queue + FCM (target Dec 27).
- Load test at 200 req/s.

**Risks / needs**
- 🟡 FCM HTTP v1 service account approval pending from <name> — blocks reminders if not done by Dec 23.
```

- Status (🟢🟡🔴) first. Done / next / **risks and asks** (be explicit about what you need from
  whom, by when).
- Same format every time, short enough to read in 30 seconds.
- **Never let yellow surprise people as red.** Escalate early.

### Other writing
- **READMEs** (what, why, how to run, how to contribute),
- **runbooks** (step-by-step operations for incidents),
- **commit messages** (imperative subject ≤ 50–72 characters + a body explaining why),
- **release notes** (user-facing language, not ticket titles),
- **bug reports** (steps, expected vs actual, environment, logs/request IDs, frequency, impact).

---

## 3. Explaining technical topics to non-technical stakeholders

### Techniques
- **Start from their goal:** what do they care about? (Users, revenue, risk, deadlines.)
- **Analogies** that map the important properties correctly (and say where the analogy breaks).
- **Impact in their terms:** "users lose what they typed" instead of "the Activity is recreated
  and state isn't restored".
- **Options with trade-offs and a recommendation:** not just problems.
- **Avoid jargon or translate it** immediately. Check understanding ("Does that make sense for
  how we plan the release?").
- **Visuals:** a simple diagram or before/after screenshots beat paragraphs.

### Example: process death for a product manager (five sentences)
> "When someone leaves our app to check WhatsApp, Android may quietly close our app in the
> background to free memory for other apps. When they come back, Android reopens it and expects
> us to put everything back exactly as it was. Right now, on the booking screen, we lose the
> selected doctor and time slot, so users must start over. That's likely part of the drop-off we
> see between selecting a slot and confirming. Saving that selection properly is about two days
> of work, and I recommend we do it in the next sprint."

Notice:
- no "Activity", "ViewModel" or "SavedStateHandle",
- the **user impact** and **business link** are clear,
- it ends with a **recommendation, cost and timing**.

### Saying no or "not yet"
"We can do X by the 15th if we drop Y, or do both by the 29th. Given the clinic launch on the
20th, I'd recommend X now and Y after." Give choices, not refusals.

---

## 4. Presenting: demos and tech talks

### Demos (sprint reviews, stakeholder demos)
- **Show the user's story**, not the code: "A patient opens the app offline in the clinic basement
  and still sees their appointment."
- **Prepare the environment:**
  - test data,
  - stable builds,
  - a backup video recording in case something fails,
  - large fonts / screen mirroring readable for the audience,
  - notifications muted.
- Keep it short (5–10 minutes), with a clear "what's next" and "what feedback we need".

### Tech talks (internal or meetups)
**Structure:**
1. **Hook:** a problem the audience feels ("Why our screens broke at large font sizes").
2. **Context:** why it matters (accessibility, users, numbers).
3. **The journey:** what you tried, what failed, what worked (stories stick).
4. **Key lessons:** 3 takeaways max.
5. **Call to action:** what the audience should do Monday morning.

**Slides:**
- one idea per slide,
- large text (≥ 24 pt),
- real screenshots and code snippets of ≤ 10 lines with highlights,
- more diagrams than bullets.

**Delivery:**
- rehearse aloud 2–3 times with a timer,
- **speak slowly** (especially in a second language: slower is clearer),
- pause after key points,
- prepare answers for likely questions,
- "I don't know, I'll find out" is a fine answer.

**Recording yourself** once is uncomfortable and the fastest way to improve.

---

## 5. English for engineers: clarity over complexity

- **Plain English is professional English.** Native speakers prefer clear, direct writing too
  (see the Plain English movement and Google's tech writing courses).
- **Useful phrases:**
  - Proposing: "I propose we…", "One option is…, the trade-off is…", "I recommend X because…"
  - Disagreeing politely: "I see it differently because…", "Have we considered…?", "My concern
    is…"
  - Uncertainty: "I'm not sure yet, I'll check and get back to you by…", "My best estimate is…,
    with the main risk being…"
  - Asking for clarity: "Just to confirm, you mean…?", "Could you share an example?"
  - Status: "This is blocked on…", "I need X from Y by Z to stay on track."
- **Common mistakes to watch:**
  - "I have a doubt" → "I have a question",
  - "Please do the needful" → state the actual request,
  - "Revert back" → "reply" / "get back to you",
  - "informations" → "information" (uncountable), "softwares" → "software", "feedbacks" →
    "feedback",
  - missing articles (the/a).
- **Tools:**
  - Grammarly or LanguageTool for grammar,
  - **Hemingway Editor** for readability (long sentences, passive voice),
  - reading good engineering blogs daily builds vocabulary naturally,
  - an AI assistant to review drafts for clarity (but keep your own voice and verify facts).
- **Practice:**
  - write one short technical post per month,
  - summarize each DevMastery file in five lines (the "My notes" sections!),
  - explain concepts aloud in English (rubber-duck in English).

---

## Pitfalls

1. Burying the conclusion at the end. Chronological storytelling.
2. Jargon for non-technical audiences. Analogies that mislead.
3. Status updates without risks or asks. Surprising people with late bad news.
4. Post-mortems that blame individuals, or produce untracked action items.
5. Walls of text without structure.
6. Demos without preparation or a backup.
7. Trying to sound sophisticated instead of being clear.

---

## Interview / reflection questions

1. Tell me about a time you explained a complex technical issue to a non-technical stakeholder.
2. Describe an incident you handled and how you communicated during and after it.
3. How do you write a document that busy people will actually read?
4. How do you communicate a delay or a risk?
5. Tell me about a time your writing changed a decision.

---

## Exercises

1. **Blameless post-mortem:** write a full post-mortem for a bug you shipped (e.g., the Slider
   crash from the newdesign Material3 1.4 vs 1.5 mismatch) using the template: summary, impact,
   timeline, root cause and contributing factors, what went well and wrong, owned action items.
2. **Five-sentence explanation:** explain process death to a product manager in five sentences
   (then also "why the first API request is slower" and "why we need a design system") without
   jargon. Have a non-engineer friend read them and tell you what they understood.
3. **Internal talk:** give a 15-minute talk on what you learned in one DevMastery phase (e.g.,
   "Compose performance: stability in practice"). Rehearse with a timer, record it, watch it once,
   and note three improvements.
4. **Rewrite exercise:** take one of your old PR descriptions or messages and rewrite it with the
   pyramid principle and plain English. Compare the word counts.

---

## Resources (with what you'll learn there)

### Writing
- **Google Technical Writing courses (One and Two)**, free: https://developers.google.com/tech-writing
  - Short sentences, active voice, lists and tables, audience, organizing documents, and
    illustrations. **Do both (each takes about 2–3 hours).**
- **The Pyramid Principle** (Barbara Minto)
  - The classic on structuring arguments top-down (dense; summaries online are enough to start).
- **On Writing Well** (William Zinsser)
  - Simplicity, clutter removal, and clear nonfiction writing.
- **Docs for Developers** (Bhatti, Corleissen, et al., Apress 2021)
  - Writing READMEs, guides, API references, and maintaining documentation.
- **"Write Like an Amazonian"** / **"The Narrative Memo"**, articles on Amazon's six-page memo culture (e.g., by Justin Garrison, Brad Porter)
  - Why narratives beat slides for decisions, and how to write them.
- **Hemingway Editor**: https://hemingwayapp.com/
  - Highlights long sentences, passive voice, and adverbs.

### Post-mortems and incidents
- **Google SRE Book, chapter 15 "Postmortem Culture: Learning from Failure"**: https://sre.google/sre-book/postmortem-culture/
  - Blameless culture, templates, and making post-mortems actually lead to change.
- **"The Field Guide to Understanding 'Human Error'"** (Sidney Dekker)
  - Why "human error" is a symptom of system problems. The foundation of blameless thinking.
- **"Atlassian Incident Handbook: Postmortems"**: https://www.atlassian.com/incident-management/postmortem
  - A practical template and process.
- **"Increment: On-call / Incident response issues"** and **"How Complex Systems Fail"**, Richard Cook (short paper)
  - Eighteen observations on failure in complex systems. Two pages that change how you see
    incidents.

### Speaking and stakeholders
- **"Talk Like TED"** (Carmine Gallo) and **"Resonate"** (Nancy Duarte)
  - Story structure and delivery for presentations.
- **"How to give a great tech talk"**, various (e.g., Kent C. Dodds, Saron Yitbarek posts)
  - Practical talk preparation from experienced speakers.
- **"Explaining technical things to non-technical people"** / **"The Art of Explanation"** (Lee LeFever, book)
  - Using context, stories, and analogies to explain complex ideas.

---

## Checklist

- [ ] I write conclusion-first and in plain English
- [ ] I wrote a blameless post-mortem with owned action items
- [ ] I can explain technical topics to non-technical people in five sentences
- [ ] I gave and recorded a 15-minute talk
- [ ] My status updates always include risks and asks

## My notes

_Write your 5-line summary here after finishing the file._
