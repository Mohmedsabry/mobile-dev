# Code Review and Collaboration

> **Status:** ✅ Written in full · **Time:** ~4 hours (+ ongoing practice) · **Prerequisites:** none

## Why it matters

Code review is where:
- quality is protected,
- knowledge spreads,
- standards are set,
- **your seniority is most visible day to day**.

A great reviewer catches the real problems and teaches without slowing the team. A great author
makes reviews fast and easy. Collaboration habits (pairing, async communication, handling
feedback) decide whether a team of good engineers becomes a good team.

---

## 1. What to look for, in order

Spend your attention where the risk is. **Don't start with formatting.**

| Priority | Area | Questions |
|---|---|---|
| 1 | **Correctness** | Does it do what the PR claims? Edge cases (empty, null, max values, time zones/DST, RTL, large fonts, process death, rotation, offline)? Concurrency (races, cancellation, main-thread work)? Error handling? Backward compatibility (old app versions, DB migrations, API changes)? |
| 2 | **Design** | Does it fit the architecture (layers, UDF, SSOT)? Is the responsibility in the right place? Is it simpler than it could be, or overly abstract? Will it be easy to change? Duplicates existing utilities or components (e.g., a hand-made button instead of a `newdesign` component)? |
| 3 | **Tests** | Are the important behaviors tested (not just lines)? Do tests fail if the code is broken? Deterministic (no sleeps, real time, or network)? Screenshot tests for UI changes? |
| 4 | **Readability** | Clear names? Small functions? Comments explaining **why** (not what)? Consistent with codebase conventions (`REFACTORING_RULES.md`: colors via theme, exact dp/sp, previews)? |
| 5 | **Security and privacy** | Input validation, authorization checks, secrets, logging of PHI/tokens, exported components, WebView settings, dependency risk |
| 6 | **Performance** | Only where relevant: unnecessary recompositions, work on the main thread, N+1 network or DB calls, large allocations in lists, image sizes |
| — | **Style** | **Automate it** (ktlint/Spotless, Detekt, Android Lint). Humans shouldn't comment on formatting |

**Also check:**
- the PR description matches the change,
- the scope is focused (no unrelated refactors mixed in),
- translations added for all locales (EN/AR/FR),
- accessibility (content descriptions, touch targets, contrast),
- feature flags for risky changes,
- release notes if user-facing.

**Review the tests first** sometimes. They tell you what the author thinks the code should do.

---

## 2. Writing kind, specific, actionable comments

### Principles
- **Comment on the code, not the person:** "This function does X" rather than "You did X wrong".
- **Be specific and explain why:** link to a doc, a rule, or a bug it would cause.
- **Suggest, don't just criticize:** offer an alternative, or ask a question that leads there.
- **Ask genuine questions** when unsure: "What happens if `slots` is empty here?" (Maybe they
  handled it elsewhere.)
- **Praise good work:** "Nice use of `derivedStateOf` here: avoids recomposing on every scroll."
  It reinforces good patterns and makes critical feedback easier to hear.
- **Label severity** so authors know what's required.

### Conventional Comments (a labeling standard)

```
issue (blocking): `collectAsState()` here keeps collecting while the app is in background, so the
location flow keeps the GPS active. Use `collectAsStateWithLifecycle()` (REFACTORING_RULES §state).

suggestion: Consider `UiStateWrapper` with `DoctorDetailsShimmer` instead of the custom
`if (loading)` branch — keeps loading/error/empty consistent with other screens.

question: Is `startsAt` in the clinic's zone or UTC here? The label shows local phone time,
which would be wrong for patients traveling.

nitpick (non-blocking): `appts` → `appointments` for readability.

praise: Great test for the DST gap day — exactly the case that bit us last year.

thought: Not for this PR, but this mapper is now duplicated in 3 modules; maybe a shared
`:core:model` later?
```

Labels: `praise`, `nitpick`, `suggestion`, `issue`, `question`, `thought`, `chore`, plus
decorations `(blocking)` / `(non-blocking)` / `(if-minor)`.

### Blockers vs nits
- **Blocking:** bugs, security issues, data loss risks, architecture violations with real cost,
  missing tests for critical logic, accessibility regressions.
- **Non-blocking:** naming preferences, minor style, alternative approaches of similar quality.
  **Approve with comments** if only nits remain. Don't hold PRs hostage to preferences.
- **Google's standard:** approve once the change **definitely improves the overall code health**,
  even if it isn't perfect.

### Speed matters
- **Respond to review requests within about one business day** (ideally a few hours). Slow
  reviews kill flow and encourage giant PRs.
- If a PR is too big to review well, say so and suggest how to split it.
- For long back-and-forth (more than 2–3 rounds on one point), **switch to a call**, then write
  the outcome in the PR.

---

## 3. Small PRs, stacked PRs and good PR descriptions

### Small PRs
- **Aim for under ~400 changed lines** (excluding generated files and snapshots). Review quality
  drops sharply on bigger diffs.
- **One logical change per PR:** a refactor separate from behavior changes, mechanical renames
  separate from logic.
- Use **feature flags** to merge incomplete features safely (trunk-based development).

### Stacked PRs
Split a big feature into a chain of dependent PRs, each reviewable on its own:

```
main
 └─ PR1: add BottomActionBarState + unit tests            (base: main)
     └─ PR2: use it in DoctorDetails screen               (base: PR1)
         └─ PR3: migrate remaining 12 screens             (base: PR2)
             └─ PR4: delete old padding hacks             (base: PR3)
```

- **Tools:** Graphite, `git town`, ghstack, Sapling, GitHub's native support for stacked flows
  (evolving), or plain branches with care.
- Rebase the stack when an earlier PR changes (`git rebase --update-refs` updates all branches in
  the stack).
- Merge bottom-up.

### A PR description reviewers love

```markdown
## What
Adds `BottomActionBarState` so screens with a bottom action bar reserve exactly the bar's height
for content padding. Migrates DoctorDetails (other screens in follow-up PRs).

## Why
Notes section on Doctor Details was half hidden behind the bar on small screens / large fonts
(bug #482). Fixed padding values broke when the bar grew with font scale.

## How
- Bar measures itself via `onSizeChanged`, exposes `contentPadding` through the state object.
- Screen passes `state.contentPadding` to `LazyColumn(contentPadding = …)`.
- Alternative considered: `Scaffold(bottomBar)` — rejected because the bar overlays a scrim and
  needs custom insets handling (see thread in #design-system).

## Testing
- Unit test for padding calculation; screenshot tests at font scale 1.0 / 1.5 / 2.0 (EN + AR).
- Manual: Pixel 4a + Galaxy A14, gesture and 3-button navigation.

## Screenshots
| Before | After (font 2.0, AR) |
|---|---|
| <img …> | <img …> |

## Risks / rollout
Low risk; UI only. No API or DB changes.
Closes #482
```

- **Self-review first:** read your own diff in the PR UI before requesting review. You'll catch
  about 30% of the issues yourself.
- Add **inline comments on your own PR** to guide reviewers ("This is the core change; the rest
  is mechanical").
- Keep PRs **ready** (CI green, no debugging leftovers, no commented-out code).

---

## 4. Receiving feedback without ego

- **You are not your code.** Comments on the code are free improvement and learning.
- **Assume good intent.** Text loses tone. Re-read harsh-sounding comments charitably, or ask.
- **Understand before responding.** Ask clarifying questions. If they're right, say "Good catch,
  fixed in abc123". Thank people for catches.
- **Push back with reasons when you disagree** (it's expected): "I considered that; I went with X
  because Y (link). Happy to change if you see a case I'm missing." Don't silently ignore
  comments.
- **Resolve threads explicitly:** reply with what you did, then resolve (or let the reviewer
  resolve it, depending on the team's norm).
- **Patterns in feedback** (the same comment three times) mean learning opportunities. Add them
  to your personal checklist or propose a lint rule.
- **As a senior, model it:** accept feedback gracefully from juniors too. It makes the whole team
  safer.

---

## 5. Pairing, mob programming and async collaboration

### Pair programming
- **Driver/navigator:** the driver types, and the navigator thinks ahead (design, edge cases,
  next steps). **Switch every 15–30 minutes** (a Pomodoro timer helps).
- **Ping-pong pairing (with TDD):** A writes a failing test, B makes it pass and writes the next
  failing test, and so on.
- **Strong-style pairing:** "for an idea to go from your head into the computer, it must go
  through someone else's hands". Great for mentoring (the junior drives).
- **When it pays off:** complex or risky code, onboarding, knowledge transfer, debugging hard
  issues, designing APIs.
- **When it doesn't:** routine work. All day every day (exhausting).
- **Remote pairing:** Android Studio/IntelliJ **Code With Me**, VS Code Live Share, Tuple, screen
  share + voice.

### Mob (ensemble) programming
The whole team works on one thing at one computer, rotating the driver. It's useful for:
- hard problems,
- establishing conventions (the first screen migrated to the new design system!),
- spreading knowledge quickly.
It's expensive, so use it deliberately.

### Async collaboration across time zones
- **Write things down:** decisions in docs and ADRs, not just calls. Meeting notes with decisions
  and action items.
- **Make requests self-contained:** context + question + what you've tried + a deadline. "Hi" by
  itself wastes a round trip across time zones (nohello.net).
- **Overlap hours** for synchronous needs. Protect focus time otherwise.
- **Recorded demos** (Loom) for UI changes and walkthroughs.
- **Status visibility:** draft PRs early, async standups (threads), project boards.
- **Response-time norms:** chat isn't an emergency channel. Define how urgent issues are escalated
  (on-call, pages).
- **Be explicit about decisions:** "Decision: we'll use cursor pagination. If no objections by
  Thursday 12:00 UTC, I'll proceed."

---

## Pitfalls

1. Nitpicking style while missing logic bugs.
2. Vague comments ("this is confusing") without suggestions.
3. Blocking on preferences. Many review rounds on minor points.
4. Slow reviews (days), so authors batch huge PRs.
5. Giant PRs mixing refactors and features.
6. Rubber-stamp approvals ("LGTM" without reading).
7. Defensive or dismissive responses to feedback.
8. Decisions made in calls and never written down.

---

## Interview / reflection questions

1. What do you look for when reviewing code? In what order?
2. How do you give critical feedback to a senior colleague? To a junior one?
3. Tell me about feedback on your code you initially disagreed with.
4. How do you keep PRs small for a large feature?
5. When is pair programming worth it?
6. How do you collaborate effectively with a team in another time zone?

---

## Exercises

1. **Review three old PRs** from your repos (e.g., the forgot-password redesign, the accessibility
   feature, a clinic refactor) as if you were the senior reviewer. Write 5–10 Conventional
   Comments each, labeled blocking/non-blocking. Note what you'd do differently now.
2. **PR template for MedicaProf.** Create `.github/pull_request_template.md` with What / Why /
   How / Testing (including EN/AR/FR, large fonts, dark mode) / Screenshots / Risks, plus a
   checklist from `REFACTORING_RULES.md` (newdesign components, `UiStateWrapper` + Shimmer +
   EmptyState, theme colors, exact dp/sp, `@ProPreviews`).
3. **Split a large change into a stack.** Take a big branch (e.g., the accessibility changes) and
   split it into 3–5 stacked PRs with clear descriptions. Practice `git rebase --update-refs`.
4. **Pairing session.** Do a 90-minute strong-style pairing session with someone (you navigate,
   they drive) on a small feature, then a short retro.

---

## Resources (with what you'll learn there)

### Guides
- **Google Engineering Practices: Code Review Developer Guide**: https://google.github.io/eng-practices/review/
  - "The Standard of Code Review", what to look for, speed of reviews, writing comments, handling
    pushback, and **the author's guide** (small CLs, good descriptions). **Read all of it.**
- **Conventional Comments**: https://conventionalcomments.org/
  - The labeling format for clear review comments.
- **"How to Make Your Code Reviewer Fall in Love with You"**, Michael Lynch (mtlynch.io, 2020)
  - An author-side checklist: self-review, small changes, automating the easy stuff, and
    responding gracefully.
- **"How to Do Code Reviews Like a Human"** (Parts 1 & 2), Michael Lynch (mtlynch.io)
  - Kind, effective reviewer techniques, and handling stalemates.

### Books
- **Software Engineering at Google** (free: https://abseil.io/resources/swe-book), chapter 9 "Code Review" and chapter 2 "How to Work Well on Teams"
  - Code review at scale, readability certification, and humility/respect/trust.
- **The Art of Agile Development, 2nd ed.** (James Shore)
  - Pair and mob programming, collective code ownership, and team practices.
- **Radical Candor** (Kim Scott)
  - Caring personally while challenging directly: a framework for feedback.

### Articles and tools (search by exact title)
- **"Stacked Diffs Versus Pull Requests"**, Jackson Gabbard (2018) and **"Stacked pull requests"** (Graphite docs/blog)
  - Why stacking speeds up reviews, and how to work that way.
- **"Code Reviews at Google are lightweight and fast"** (research paper: "Modern Code Review: A Case Study at Google", ICSE-SEIP 2018)
  - Data on review size, speed, and benefits (knowledge transfer).
- **"On Pair Programming"**, Birgitta Böckeler & Nina Siessegger (martinfowler.com, 2020)
  - Styles, benefits, challenges, and remote pairing tips.
- **"No Hello"**: https://nohello.net/
  - Why "hi" alone wastes time in async chat.
- **"Ship / Show / Ask"**, Rouan Wilsenach (martinfowler.com, 2021)
  - A branching strategy: not every change needs a blocking review. Choose per change.

---

## Checklist

- [ ] I review in priority order and label comment severity
- [ ] I reviewed three old PRs as a senior reviewer
- [ ] MedicaProf has a PR template tied to our rules
- [ ] I split a large change into a stack of small PRs
- [ ] I practiced pairing and async collaboration habits

## My notes

_Write your 5-line summary here after finishing the file._
