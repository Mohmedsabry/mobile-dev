# Working with Legacy Code and Large Refactors

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01, 04, 06 and 10 of this phase, Phase 6 (testing)

## Why it matters

Most of your career will be spent changing code you didn't write, often without tests, with unclear
reasons behind it. **Legacy code** (Michael Feathers' definition: *code without tests*) is the normal
state of real projects, including MedicaProf Pro's move from old UI to the `newdesign` components.

Senior engineers are trusted with exactly this: changing risky code **safely**, and leading refactors
that take months **without stopping feature work**. That requires techniques, not courage.

---

## 1. The legacy change algorithm (Feathers)

1. **Identify change points:** where exactly must the code change?
2. **Find test points:** where can you observe the behavior?
3. **Break dependencies:** make the code testable (section 3).
4. **Write tests** that pin down current behavior (section 2).
5. **Make changes and refactor**, with the tests as a safety net.

**The legacy code dilemma:** to change code safely, you need tests; to add tests, you often need to
change code. Break the circle with **small, safe, mechanical refactors** (IDE-automated: extract
method, introduce parameter, extract interface), which are low risk even without tests.

---

## 2. Characterization tests: pin down what the code does today

A **characterization test** documents **actual** behavior, not desired behavior. Even bugs: you
record them first, then decide whether to fix them deliberately.

```kotlin
class PhoneFormatterCharacterizationTest {
    // Step 1: write a test with a guess, run it, and copy the ACTUAL output into the assertion
    @Test fun egyptLocalNumber() = assertEquals("+201001234567", LegacyPhoneFormatter.format("01001234567", "EG"))
    @Test fun withSpaces()       = assertEquals("+201001234567", LegacyPhoneFormatter.format("010 0123 4567", "EG"))
    @Test fun frenchNumber()     = assertEquals("+33612345678", LegacyPhoneFormatter.format("06 12 34 56 78", "FR"))
    @Test fun emptyInput()       = assertEquals("+20", LegacyPhoneFormatter.format("", "EG"))   // ← surprising! a bug? record it, file a ticket
}
```

- **Approval / snapshot testing** for large outputs: record the output once (JSON, rendered text,
  screenshots), and compare future runs against it. Libraries: ApprovalTests, Paparazzi/Roborazzi
  for UI (Phase 6 file 05), or simple golden files.
- **Screenshot tests before UI refactors:** capture every state of a screen (loading, error, empty,
  content, EN/AR, light/dark) with the old UI. While you move to new components, the diffs show
  exactly what changed, intended or not. This fits Pro's `@ProScreenPreviews` setup well.
- **Coverage as a map:** run coverage on the area you'll change to see which paths your tests touch
  (Kover/JaCoCo), not as a target number.

---

## 3. Breaking dependencies (seams)

A **seam** is a place where you can change behavior without editing the code there. Common
techniques:

| Problem | Technique |
|---|---|
| a class creates its dependencies with `new` / calls a singleton | **parameterize constructor** (inject it, with the old default value) |
| a static/top-level call to the network, clock or Android API | **extract interface + wrap** (`Clock`, `Network`), inject a fake in tests |
| a huge method | **extract method** (IDE), then test the pieces |
| a class you can't instantiate in tests (Activity, Context-heavy) | **extract the logic into a plain class** (a "sprout class") and test that |
| new behavior needed inside messy code | **sprout method/class:** write the new logic as new, tested code, and call it from one line in the old code |
| behavior to add before/after an existing method | **wrap method/class** (decorator) |

```kotlin
// Before: untestable — hidden dependencies
class AppointmentReminder {
    fun shouldRemind(appt: Appointment) =
        System.currentTimeMillis() > appt.start - 3_600_000 && Prefs.get().remindersOn
}

// After: parameterize constructor with defaults → old callers unchanged, tests can inject fakes
class AppointmentReminder(
    private val clock: () -> Long = System::currentTimeMillis,
    private val remindersOn: () -> Boolean = { Prefs.get().remindersOn },
) {
    fun shouldRemind(appt: Appointment) = clock() > appt.start - 3_600_000 && remindersOn()
}
```

---

## 4. Large refactors without stopping the world

### Never do a big-bang rewrite
"We'll rewrite it properly in 3 months" usually becomes 12 months, two systems to maintain, and a
rewrite that misses hidden behavior the old one had (Joel Spolsky's "Things You Should Never Do").

### Strangler fig pattern
Build the new implementation **beside** the old one and move traffic or usage over **piece by piece**,
until the old part can be deleted.
- **Backend:** a router/gateway sends some endpoints to the new service.
- **Mobile:** new screens use the new architecture/design system; old screens migrate one by one
  (exactly MedicaProf's per-screen move to `newdesign`, with progress tracked per frame).

### Branch by abstraction (for changes deep inside the code)
1. Introduce an **abstraction** (interface) in front of the old implementation; switch all callers
   to it.
2. Build the **new implementation** behind the same abstraction.
3. **Switch** with a feature flag (internal users first, then a staged rollout, Phase 9 file 03).
4. **Delete** the old implementation and, if useful, the abstraction.

All on `main`, with small PRs. No long-lived refactor branch that becomes impossible to merge.

### Parallel run / dark launching
Run old and new implementations **side by side**, return the old result, compare outputs, and log
differences (GitHub's **Scientist** library popularized this). Great for rewriting calculations
(pricing, slot availability).

### The Mikado method (for tangled changes)
1. Try the change directly (the "Mikado goal").
2. If it breaks things, **write down the prerequisites** you discovered as a graph, then **revert**.
3. Do the leaf prerequisites first, each as a small, safe commit.
4. Repeat until the goal is easy.
You stay on a working codebase all the time, and the graph doubles as a plan to share.

### Automated large-scale changes
- **IDE refactorings** across the whole project (rename, move, change signature).
- **Structural search and replace** (IntelliJ), **OpenRewrite** recipes (Java/Kotlin migrations,
  dependency upgrades), and scripted codemods for repetitive changes.
- Split into reviewable PRs (per module), and run the full test suite on each.

---

## 5. Leading a refactor (the people side)

- **Make the business case:** connect the refactor to outcomes ("adding a screen takes 5 days instead
  of 2"; "60% of crashes come from this module"; "the new design system is required for the patient
  app consistency"). Engineers like clean code; managers fund faster delivery and fewer incidents.
- **Write a short plan or RFC** (Phase 15 file 03): goal, approach (strangler/branch by abstraction),
  milestones, how to measure progress, how to roll back, what's out of scope.
- **Track progress visibly:** a checklist of screens/modules, a count of remaining old usages (a lint
  rule or a grep in CI that can only go down), and fitness functions that stop new code from using the
  old way (file 10).
- **Mix with feature work:** "migrate the screen when you touch it" (boy-scout rule) plus a fixed
  share of each sprint (for example 20%).
- **Finish:** the last 10% (deleting the old code, the abstraction, the flags) is where refactors
  die. Plan and celebrate the deletion.

---

## 6. Reading unfamiliar code quickly

- Start from **entry points** (Activities/NavHost, API routes) and follow one user flow end to end.
- Use **git history**: `git log -p --follow file`, `git blame` (with `-w -C` to ignore moves), and the
  linked PRs/tickets to learn **why** code is strange (Phase 9 file 04).
- Run the app with the debugger and breakpoints; add temporary logs.
- Draw a quick diagram of the modules and main classes; write down questions and ask the original
  authors if they're around.
- **AI assistants** can summarize unfamiliar modules and suggest characterization tests, but verify
  everything (Phase 15 file 07).
- **Chesterton's fence:** don't remove something until you know why it was put there.

---

## Pitfalls

- Big-bang rewrites.
- Refactoring and changing behavior in the same commit (impossible to review or bisect).
- Long-lived refactor branches.
- "Fixing" surprising behavior found by characterization tests without asking whether someone relies
  on it.
- No way to measure progress, and no rule stopping new code from using the old way.
- Stopping at 90% (two ways to do everything, forever).
- Refactoring code nobody needs to change (focus on hot spots: often-changed and bug-prone files).

---

## Interview questions

1. What is legacy code, and what is the legacy code dilemma?
2. What are characterization tests, and how do you write them?
3. What is a seam? Give three techniques for breaking dependencies.
4. Explain the strangler fig pattern and branch by abstraction.
5. How does the Mikado method work?
6. How would you convince your manager to fund a 3-month refactor?
7. How do you find which parts of a codebase are most worth refactoring?

---

## Exercises

1. **Characterization tests.** Pick an untested class in Pro (a formatter, validator or mapper), write
   characterization tests, and list any surprising behaviors you found.
2. **Screenshot safety net.** Before refactoring a Pro screen to `newdesign`, add screenshot tests for
   all its states (EN/AR × light/dark), then refactor and review the diffs.
3. **Seams.** Take a class with hidden dependencies (clock, preferences, singletons) and make it
   testable with "parameterize constructor" without changing any caller.
4. **Mikado.** Plan a tangled change (for example replacing a legacy navigation helper) with a Mikado
   graph, and do it in small commits.
5. **Hot spots.** Use git history to find the 10 files in Pro that change most often and have the most
   bug-fix commits (`git log --format= --name-only | sort | uniq -c | sort -rn`). Propose which to
   refactor first.
6. **Progress metric.** Add a CI check that counts remaining old-UI usages and fails if the number
   increases.

---

## Resources (with what you'll learn there)

### Books
- **"Working Effectively with Legacy Code"** (Michael Feathers)
  - The classic: seams, characterization tests and 24 dependency-breaking techniques. **The main book
    for this file.**
- **"Refactoring"** (Martin Fowler, 2nd edition)
  - The catalog of safe refactorings and how to do them in small steps.
- **"The Mikado Method"** (Ola Ellnestam and Daniel Brolund)
  - Planning and executing large, tangled changes safely.
- **"Your Code as a Crime Scene"** (Adam Tornhill, 2nd edition)
  - Finding hot spots and hidden coupling from version control history.
- **"Kill It with Fire"** (Marianne Bellotti)
  - Modernizing legacy systems in organizations: strategy, politics and risk.

### Articles and tools (search by exact title)
- **"StranglerFigApplication"** and **"BranchByAbstraction"** (Martin Fowler / Paul Hammant)
  - The incremental replacement patterns.
- **"Things You Should Never Do, Part I"** (Joel Spolsky)
  - Why rewriting from scratch is usually a mistake.
- **"Scientist: Measure Twice, Cut Over Once"** (GitHub Engineering)
  - Parallel-run experiments for safe rewrites.
- **OpenRewrite**: https://docs.openrewrite.org/
  - Automated large-scale refactoring recipes for Java and Kotlin.
- **ApprovalTests** (approvaltests.com)
  - Approval/snapshot testing for complex outputs.

---

## Checklist

- [ ] I follow the legacy change algorithm and use safe automated refactorings
- [ ] I write characterization and screenshot tests before changing risky code
- [ ] I know dependency-breaking techniques (seams, sprout, wrap, parameterize constructor)
- [ ] I run large refactors with strangler fig, branch by abstraction, parallel runs and Mikado
- [ ] I can lead a refactor: business case, plan, visible progress, and finishing the last 10%
- [ ] I can read unfamiliar code quickly using history, debugging and diagrams

## My notes

_Write your 5-line summary here after finishing the file._
