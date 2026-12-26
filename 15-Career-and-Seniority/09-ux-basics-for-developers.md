# UX Basics for Developers: Usability, User Testing and Working with Designers

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** file 05 of this phase (product thinking), Phase 3 file 07 (accessibility)

## Why it matters

A design file shows the perfect case. You build everything else: slow networks, long names, empty
lists, errors, large text. **Developers make many UX decisions every day**, often without noticing.

You don't need to become a designer. You need enough to spot problems early, ask good questions, and
make sensible choices when the design says nothing.

---

## 1. Usability rules you can apply today

These are Jakob Nielsen's 10 usability heuristics, with examples from a doctor's app:

| Heuristic | Example |
|---|---|
| Visibility of system status | show "Saving…", then "Saved", after editing clinic hours |
| Match the real world | say "Visit", not "Encounter record" |
| User control and freedom | Undo after cancelling an appointment |
| Consistency and standards | the same action has the same name and place on every screen |
| Error prevention | don't offer time slots that are already taken |
| Recognition over recall | show recent patients instead of asking for an ID |
| Flexibility and efficiency | shortcuts for a doctor who does this 40 times a day |
| Minimalist design | show what this decision needs, and hide the rest |
| Help users recover from errors | say what happened and what to do next |
| Help and documentation | short hints at the moment they're needed |

**A few more useful ideas:**
- **Fitts's law:** targets that are bigger and closer are faster to hit. Use at least 48 × 48 dp.
- **Hick's law:** more choices take longer. Pick a good default.
- **Jakob's law:** people expect your app to work like the other apps they use.
- **Response times:** about 0.1 s feels instant, 1 s keeps the flow of thought, and after 10 s people
  leave. Show feedback accordingly.

---

## 2. Design every state

For every screen, ask about:

| State | Question |
|---|---|
| Loading | Skeleton or spinner? What if it takes 10 seconds? |
| Empty | Why is it empty, and what can the user do now? |
| Error | Can they retry? Is their input kept? |
| Partial | One section failed. Does the rest still show? |
| Offline | Is old data shown, and is it marked as old? |
| Extreme content | 40-letter name, 0 items, 5,000 items, 200% font |
| No permission | What works without it? |

**Dangerous actions:** prefer **Undo** when the action can be reversed. Use a confirmation dialog when
it can't, and name the action on the button: "Cancel appointment" / "Keep it", not "Yes" / "No". If
every action asks for confirmation, people stop reading.

---

## 3. Writing in the interface

- Start buttons with a verb: "Add clinic", not "Submit".
- Errors: what happened + how to fix it. No codes, no blame.
- Use one word for one thing across the app.
- Leave room: translated text is often longer than English, and Arabic needs its own review by a native
  speaker, not only a translation.
- Avoid building sentences from pieces of strings. Word order changes between languages.

---

## 4. Talking to users and testing

**Usability testing** means watching people try real tasks. A small round finds many problems. Nielsen's
well-known advice is about 5 people per round, then fix and test again. That works for **finding
problems**. It can't measure how common they are.

**How to run a 30-minute test:**
1. Write 3 or 4 tasks as goals: "A patient calls to move tomorrow's visit to Thursday. Show me what
   you'd do." Don't use the words on the buttons.
2. Say: "We're testing the app, not you. Please think out loud."
3. **Stay quiet.** When they ask "Should I press this?", answer "What would you expect?"
4. Note where they stop, go back, or look surprised.
5. List the problems, rate each by severity × how many people hit it, and fix the top 3.

**Good interview questions are about the past:** "Tell me about the last time you rescheduled a
patient." Avoid "Would you use this feature?", because people politely say yes.

**Privacy:** in a medical app, test with **fake patient data**. Ask before recording, and delete
recordings when you're done.

**No access to users?** Read support tickets and store reviews, sit with the support team, or watch
one receptionist work for an hour.

---

## 5. Working with designers

**Before you code, ask:**
- What do the loading, empty, error and offline states look like?
- What happens with long text, large fonts and Arabic?
- Which existing component is this? Is a new variant really needed?
- What is fixed and what stretches on a tablet?
- What problem does this solve for the user?

**When a design is expensive to build,** don't just say no. Explain the cost and offer an option: "The
custom animation takes 3 days. The standard one takes 2 hours. Is the difference worth it here?"

**When you disagree,** talk about user tasks, not taste: "A doctor with gloves may miss this button"
works better than "I don't like it".

**Show work early.** A rough build on a real phone after one day saves a week of corrections.

**Design tokens** (named colors, type and spacing) are the shared language between Figma and code. If
the design uses a value with no token, ask whether it's a mistake or a new token (Phase 3 file 06).

---

## 6. Honest design

**Dark patterns** trick people: hidden costs, a hard-to-find cancel option, guilt-trip buttons, or
consent boxes already ticked. They may lift a number for a while, but they cost trust and can break
consumer or privacy law. If you're asked to build one, say so clearly and suggest an honest version.

---

## Pitfalls

- Building only the happy path, because it's the only one in Figma.
- Assuming users are like you. You know where everything is.
- Explaining the app during a usability test.
- Asking people what they want instead of watching what they do.
- A confirmation dialog on every action.
- Following a heuristic blindly when real users show something different.

---

## Interview questions

1. Name three usability heuristics and give an example of each from an app you built.
2. Which states should every screen handle?
3. When do you use Undo, and when a confirmation dialog?
4. How would you run a quick usability test, and what can't it tell you?
5. A designer asks for something that takes two weeks. What do you do?
6. What is a dark pattern, and how would you respond if asked to build one?

---

## Exercises

1. **Heuristic review.** Check one Pro flow (for example Add Clinic) against the 10 heuristics. Write
   down the top 5 problems with a severity from 1 to 4.
2. **State audit.** Pick 3 Pro screens and fill in the state table from section 2. Note what's missing.
3. **Usability test.** Test one task with 3 people who don't work on the app, using fake data.
   Summarize it on half a page.
4. **Error rewrite.** Find 10 error messages in the app and rewrite them, in English and Arabic.
5. **Design questions.** For your next Figma screen, send the questions from section 5 before you start
   coding.

---

## Resources (with what you'll learn there)

### Guidelines
- **10 Usability Heuristics** (Nielsen Norman Group): https://www.nngroup.com/articles/ten-usability-heuristics/
  - The original list, with explanations and examples.
- **Why You Only Need to Test with 5 Users** (Nielsen Norman Group): https://www.nngroup.com/articles/why-you-only-need-to-test-with-5-users/
  - The reasoning behind small, repeated tests, and its limits.
- **Material Design 3**: https://m3.material.io/
  - Android components, layout and interaction guidance.
- **WCAG overview** (W3C): https://www.w3.org/WAI/standards-guidelines/wcag/
  - The accessibility standard behind most legal requirements.
- **Apple Human Interface Guidelines** (search the title)
  - What iOS users expect. Useful for KMP work.

### Books
- **"Don't Make Me Think"** (Steve Krug)
  - Short and practical. If you read only one UX book, choose this one.
- **"The Design of Everyday Things"** (Don Norman)
  - Why people make mistakes with objects and software, and how design prevents them.
- **"The Mom Test"** (Rob Fitzpatrick)
  - How to ask questions that give honest answers.
- **"Refactoring UI"** (Adam Wathan and Steve Schoger)
  - Visual design tips written for developers.

---

## Checklist

- [ ] I can review a screen against usability heuristics
- [ ] I handle loading, empty, error, partial and offline states every time
- [ ] I write clear buttons and error messages
- [ ] I have run at least one usability test
- [ ] I ask designers the right questions before coding
- [ ] I can recognize and push back on dark patterns

## My notes

_Write your 5-line summary here after finishing the file._
