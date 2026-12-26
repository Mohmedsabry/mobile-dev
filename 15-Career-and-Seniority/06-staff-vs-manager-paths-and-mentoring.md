# Staff Engineer vs Engineering Manager, and Mentoring

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** files 01 (what senior means), 02 (code review) and 03 (communication)

## Why it matters

After senior, the career path **splits**:
- **Individual contributor (IC) track:** Staff → Senior Staff → Principal engineer. Impact
  through technical direction across teams.
- **Management track:** Engineering Manager (EM) → Senior EM → Director. Impact through people,
  teams and organizations.

Both are leadership jobs. Neither is "the promotion" and the other a side path. Many people
switch once or twice in their careers (the "engineer/manager pendulum"). Choosing well depends on
knowing what the jobs **really** are day to day.

On both paths, **mentoring** is expected long before the title. It's also one of the best ways to
grow yourself.

---

## 1. Levels at a glance (typical, varies by company)

| Level | Scope | Typical question they answer |
|---|---|---|
| Senior | a feature / a team's area | "How do we build this well?" |
| Staff | several teams / a domain (for example "all of mobile", "payments") | "What should we build, and how do these teams fit together?" |
| Principal | the whole organization / multi-year direction | "Where must our technology be in 3 years?" |
| EM | one team (about 5–9 people) | "Is my team healthy, growing, and delivering the right things?" |
| Director | several teams / managers | "Are my teams organized and staffed for the strategy?" |

Use your company's **career ladder** document. If there isn't one, look at public ladders (see
the Resources).

---

## 2. The Staff engineer path

### Staff archetypes (from Will Larson's *Staff Engineer*)
- **Tech Lead:** guides one team's approach and execution, works closely with the PM and EM.
- **Architect:** owns the direction of a critical technical area (for example the mobile platform,
  or the data layer).
- **Solver:** goes deep on hard, high-risk problems wherever they appear (performance crisis,
  migration rescue).
- **Right Hand:** extends an executive's attention, and runs cross-org initiatives.

### What Staff engineers actually do
- **Set technical direction:** write strategy docs and RFCs/ADRs (Phase 13 file 03), for example
  "Move MedicaProf and the patient app to a shared KMP core over 12 months".
- **Find and fix the problems nobody owns:** slow CI for everyone, a flaky release process, a
  security gap between teams.
- **Make other engineers better:** reviews that teach, design reviews, internal talks, golden paths
  (templates, convention plugins, shared libraries).
- **Align people:** "glue work" (coordination, onboarding, writing down decisions) is real work at
  this level, and it must be **visible**. Tanya Reilly's talk "Being Glue" explains the trap of
  doing glue work at levels where it isn't recognized.
- **Still code**, but often on the critical path, prototypes, or platform pieces, not every ticket.

### Signs you might enjoy Staff
- You love deep technical problems **and** you're willing to spend half your time writing,
  aligning and persuading.
- You get energy from making systems (and engineers) better across teams.
- You're comfortable with **influence without authority**.

### How people get to Staff
- **Sustained** senior-level impact beyond your own team.
- A **sponsor** (a director or Staff+ who argues for you in calibration meetings), not only mentors.
- A **brag document**: a running list of your impact with evidence (metrics, links to docs, quotes
  from others). Promotions are decided by people who don't see your daily work.
- A **promotion packet / narrative** that matches the ladder's expectations, with examples.

---

## 3. The Engineering Manager path

### What EMs actually do
- **People:**
  - weekly 1:1s,
  - career growth plans,
  - feedback (positive and corrective),
  - performance reviews,
  - handling underperformance,
  - hiring and onboarding,
  - sometimes letting people go.
- **Team health:** psychological safety, sustainable pace, clear roles, resolving conflicts.
- **Delivery:** with the PM, make sure the team works on the right things and ships predictably.
  Remove blockers, manage dependencies and risk.
- **Organization:** headcount planning, team structure, cross-team relations, representing the
  team upward.
- **Little or no coding.** First-line managers may code a bit, but **not on the critical path**,
  where they would block the team when meetings take their time.

### Core manager skills
- **1:1s:** the report's meeting, not a status update. Ask open questions: "What's frustrating
  you right now?", "What would you like to learn this quarter?"
- **Feedback:** specific, timely, about behavior and impact. For example, the **SBI** model:
  Situation, Behavior, Impact. "In yesterday's review (S), you rewrote Ali's code without
  comments (B). He felt his work wasn't valued and stopped asking questions (I)."
- **Delegation:** give ownership of outcomes, not just tasks. Match the level of guidance to the
  person's experience with that task.
- **Hiring:** structured interviews, clear rubrics, and reducing bias (file 04).
- **Performance management:** clear expectations, regular check-ins, documented support plans.
  No surprises at review time.

### Signs you might enjoy management
- You get energy from other people's growth and from team success more than from your own code.
- You're OK with slow, fuzzy feedback loops (people change over months, not minutes).
- You can have hard conversations calmly.
- You can live with **less coding**. Many new managers underestimate how much they'll miss it.

### The pendulum
Charity Majors's "The Engineer/Manager Pendulum" argues for switching between the tracks every
few years: managers who've been engineers recently, and engineers who've managed, are both
better. A switch back to IC is **not** a failure.

---

## 4. The Tech Lead role (the bridge)

Many companies have a **Tech Lead (TL)** role at senior or Staff level: the technical owner of a
team's work, without people management.
- Typical work: break down projects, make technical decisions, review designs, unblock engineers,
  and own technical quality and operational health.
- It's the best way to **try leadership** before choosing a track. Treat it as an experiment: what
  energized you, and what drained you?
- **TL + EM partnership:** agree explicitly on who owns what (people matters → EM; technical
  direction → TL; delivery → shared). Write it down.

---

## 5. Mentoring

### Mentoring, coaching and sponsorship
- **Mentoring:** sharing your experience and advice. "Here's how I would approach this."
- **Coaching:** asking questions so the person finds their own answer. "What options do you see?
  What's the risk of each one?"
- **Sponsorship:** using your influence for them. You recommend them for a project, you mention
  their work in rooms they're not in, you nominate them for promotion. This is the most powerful
  of the three, and the rarest.

### How to mentor well
- **Start with goals:** "Where do you want to be in a year? What's one skill to build this quarter?"
- **Regular, short sessions** (30 minutes every 1–2 weeks) beat occasional long ones. The
  **mentee** owns the agenda.
- **Teach through real work:**
  - pair programming (let them drive),
  - code reviews with explanations ("why", not just "change this"),
  - letting them present the design they wrote.
- **Ask before telling:** "What have you tried? What do you think is happening?" Then share your
  view.
- **Let them struggle productively**, but not alone. Time-box it: "Try for 2 hours, then call me."
- **Stretch assignments with a safety net:** for example, own the in-app update feature (Phase 17
  file 06) end to end, with you as the reviewer.
- **Give credit publicly**, and give corrective feedback privately.
- **Write things down:** onboarding docs, "how we do X here" pages, and recorded walkthroughs scale
  mentoring to many people.

### Being a good mentee (you, now)
- Bring specific questions and context. "How do I get better?" is too vague. "My PRs get many
  comments about naming. How did you learn naming?" is good.
- Find **several** mentors for different areas (architecture, career, communication), plus peers.
- Follow up: tell your mentor what you tried and what happened. Mentors invest more in people who
  act on advice.
- Look for **sponsors** as you grow: people who see your work and will speak for you.

### Mentoring in interviews
"Tell me about a time you helped a junior engineer grow" is a standard senior interview question.
Prepare a STAR story (file 04) with a concrete before/after: "She went from needing help on every
PR to owning the payments module in 4 months."

---

## 6. Choosing (and a 2-year plan)

**Questions to ask yourself:**
1. In a great week, what did I spend most of my time doing?
2. Do I want to be **the** expert people come to, or the person who builds a team of experts?
3. How do I feel after a day full of meetings vs a day of deep work?
4. What do the Staff engineers and managers I admire actually do all day? (Ask them.)

**A practical plan from senior:**
- Months 0–6: mentor 1–2 people. Lead one cross-team technical initiative (for example, the
  shared design system migration between Pro and the patient app). Keep a brag document.
- Months 6–12: act as Tech Lead on a project. Run design reviews. Write a strategy document.
- Months 12–24: talk with your manager about the track. Ask for the ladder expectations, a
  sponsor, and a stretch role (TL, or an "acting manager" period).

---

## Pitfalls

- Thinking management is the only "real" promotion.
- Becoming a manager to escape a bad technical situation, or because it's the only way to get a
  raise.
- New managers who keep coding on the critical path and block their team.
- Staff engineers who only write code and never write, align or teach. Or the opposite: Staff
  engineers who lose touch with the code completely.
- Doing a lot of invisible glue work without making it visible or recognized.
- Mentoring by giving answers only, so the mentee never learns to think it through.
- No brag document, so your impact is forgotten at review time.
- Waiting for a title before acting at the next level.

---

## Interview questions

1. What's the difference between a Staff engineer and an engineering manager?
2. Describe a time you influenced a technical decision across teams without authority.
3. Tell me about a time you mentored someone. What changed for them?
4. How do you give difficult feedback to a peer?
5. What does a Tech Lead do differently from a senior engineer?
6. How do you balance coding with leadership work?
7. Where do you see yourself in 3 years: IC or management? Why?
8. What's the difference between mentorship and sponsorship?

---

## Exercises

1. **Brag document.** Start one today. Add the last 6 months of impact with evidence (PR links,
   metrics, messages). Update it every Friday.
2. **Ladder gap analysis.** Get your company's ladder (or a public one). For the next level, write
   one example where you already meet each expectation, and one gap with a plan.
3. **Mentor someone.** Agree on goals with a junior or mid-level teammate. Meet every 2 weeks for 3
   months. Keep short notes, and use coaching questions before advice.
4. **Lead an initiative.** Pick one cross-team problem (for example "screenshot tests in CI for
   Pro and the patient app"). Write a one-page proposal, get buy-in, and deliver it.
5. **Interview your future self.** Talk to one Staff engineer and one EM for 30 minutes each about
   their typical week. Write what excited you and what didn't.
6. **Feedback practice.** Write three pieces of feedback with the SBI model (two positive, one
   corrective), and deliver one.

---

## Resources (with what you'll learn there)

### Books
- **"The Staff Engineer's Path"** (Tanya Reilly, O'Reilly)
  - The best practical guide to Staff work: big-picture thinking, executing large projects, and
    leveling up others.
- **"Staff Engineer: Leadership Beyond the Management Track"** (Will Larson) and **staffeng.com**: https://staffeng.com/
  - The four Staff archetypes, many interviews with real Staff engineers, and how they got there.
- **"The Manager's Path"** (Camille Fournier)
  - Every stage from mentor to tech lead to manager to CTO. Ideal for choosing a track.
- **"An Elegant Puzzle: Systems of Engineering Management"** (Will Larson)
  - Team sizing, organizational design, and managing through growth.
- **"Radical Candor"** (Kim Scott)
  - Caring personally while challenging directly: a framework for feedback.
- **"The Coaching Habit"** (Michael Bungay Stanier)
  - Seven coaching questions that make mentoring conversations far more effective.

### Articles and talks (search by exact title)
- **"The Engineer/Manager Pendulum"** and **"Engineering Management: The Pendulum or the Ladder"** (Charity Majors)
  - Why switching between IC and management makes you better at both.
- **"Being Glue"** (Tanya Reilly, talk and article at noidea.dog/glue)
  - How glue work can hurt careers when it isn't recognized, and how to make it visible.
- **"Get your work recognized: write a brag document"** (Julia Evans, jvns.ca)
  - Why and how to keep a brag document, with a template.
- **"On Being a Senior Engineer"** (John Allspaw)
  - Maturity, influence and mentoring as core senior expectations.
- **"Mentorship vs sponsorship"** (Harvard Business Review, "The Key Role of Sponsorship" / Sylvia Ann Hewlett's research)
  - Why sponsorship matters for career progression, especially for under-represented groups.
- **"Tech Lead role"** / **"The Tech Lead"** (Pat Kua, patkua.com) and his book **"Talking with Tech Leads"**
  - The responsibilities of a tech lead and how they differ from management.
- **Engineering ladders collection**: https://github.com/bmoeskau/engineering-ladders
  - A collection of public engineering career ladders from many companies, to compare levels.
- **"Lara Hogan: Resilient Management"** (book and blog at larahogan.me)
  - Practical tools for new managers: 1:1 questions, feedback equations, and team-building.

---

## Checklist

- [ ] I can describe the day-to-day of Staff, Principal, Tech Lead and EM roles
- [ ] I keep a brag document and know my ladder's next-level expectations
- [ ] I'm mentoring someone, using coaching questions and sponsorship
- [ ] I've led at least one cross-team initiative
- [ ] I have a 2-year plan and a provisional track choice

## My notes

_Write your 5-line summary here after finishing the file._
