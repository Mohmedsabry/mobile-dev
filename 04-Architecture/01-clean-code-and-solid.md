# Clean Code, SOLID and Design Principles

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 1 (Kotlin)

## Why it matters

Juniors are judged by whether their code works. Seniors are judged by **how cheap their code is
to change**. Six months from now someone (probably you) will add "video consultations" to the
ticket screen. Whether that takes a day or two weeks depends on the principles in this file.

They're also the vocabulary of code review: "this violates SRP", "feature envy", "leaky
abstraction". You need to use these terms precisely, and know when each principle is
**overkill**.

---

## 1. The core idea: managing complexity

John Ousterhout (*A Philosophy of Software Design*) defines complexity as **anything that makes
software hard to understand or modify**. It shows up as:
- **Change amplification:** one simple change touches many places.
- **Cognitive load:** how much you must know to make a change safely.
- **Unknown unknowns:** it's not obvious what you need to change (the worst one).

Its two causes are **dependencies** and **obscurity**. Every principle below attacks one of these.

### Deep vs shallow modules

A **deep module** has a simple interface hiding a lot of functionality (`File.readText()`, Room's
`@Query`). A **shallow module** has an interface almost as complex as what it does: a
`UseCase` that only calls `repository.getX()`, or a wrapper that renames parameters.

> Good abstractions **hide** complexity. Bad abstractions just **move** it around.

---

## 2. Naming

Names are the main documentation of your code.

| Bad | Better | Why |
|---|---|---|
| `data`, `info`, `item`, `manager` | `appointment`, `clinicSchedule` | says *what* it is |
| `flag`, `check` | `isExpired`, `hasUnsavedChanges` | booleans read as questions |
| `getData()` doing a network call | `fetchAppointments()` / `loadAppointments()` | `get` suggests cheap and local |
| `handle()` | `onBookClicked()`, `submitBooking()` | intention |
| `list1`, `tmp` | `upcomingAppointments` | context |
| `AppointmentUtils` | functions on the type (extensions) or a specific service | "utils" is a junk drawer |

Rules of thumb:
- The **length of a name scales with its scope**: `i` in a 3-line loop is fine; a class-level
  property needs a full name.
- **Avoid encodings:** no `mAppointment`, `strName`, `IRepository` (Kotlin doesn't use the `I`
  prefix).
- **Use domain language** (*ubiquitous language*, from DDD): if doctors say "consultation ticket",
  the class is `ConsultationTicket`, not `SupportRequest`.
- **Be consistent:** don't mix `fetch`/`load`/`retrieve` for the same idea.

---

## 3. Functions

- **Do one thing, at one level of abstraction.** Mixing "validate the form" with
  `string.substring(3, 7)` in the same function forces the reader to switch levels constantly.

```kotlin
// ❌ Mixed levels
fun submit() {
    if (phone.length < 11 || !phone.startsWith("01")) { error = "Invalid"; return }
    val body = JSONObject().put("phone", phone).put("name", name.trim())
    scope.launch { api.post("/patients", body.toString()) … }
}

// ✅ One level: reads like a story
fun submit() {
    val validation = validate(form)
    if (validation is Invalid) return showErrors(validation)
    viewModelScope.launch { repository.createPatient(form.toNewPatient()) }
}
```

- **Small**, but not as a dogma. A 40-line function that does one clear thing is better than eight
  3-line functions you must jump between ("lasagna code").
- **Few parameters.** More than three or four is a sign of a missing concept (group them into a
  data class like `AppointmentFilter`). Kotlin's **named and default arguments** make this less
  painful than in Java, but the missing concept is still missing.
- **No boolean flag parameters** that switch behavior (`render(isCompact = true)` doing two
  different things). Make two functions.
- **Command-query separation:** a function either changes state or returns a value, not both
  (with practical exceptions like `MutableList.removeLast()`).
- **No hidden side effects:** `checkPassword()` must not also start a session.

---

## 4. Comments

- Good code explains **what**. Comments explain **why**: business rules, workarounds, links to
  bugs, non-obvious constraints.

```kotlin
// Egyptian mobile numbers are 11 digits starting with 010/011/012/015.
// Landlines are rejected because SMS verification is mandatory (product decision #482).
private val EgyptianMobile = Regex("^01[0125]\\d{8}$")
```

- **Bad comments:** restating the code (`// increment i`), commented-out code (git remembers),
  outdated comments (worse than none), "journal" comments listing changes.
- **KDoc** on public APIs (especially `newdesign`): purpose, parameters, edge cases, threading.

---

## 5. SOLID with Kotlin

### S: Single Responsibility Principle
"A module should have **one reason to change**" (one actor it serves). It's not "do one thing".

Your `ConsultationTicketDetailsScreen` at ~1,500 lines changes when:
- the ticket header design changes,
- the chat changes,
- attachments change,
- the rating flow changes.

That's four reasons, so split it into four files and components, each owned by one concern.

**Overkill when:** you split a 50-line class into five classes "for SRP". Cohesive code that
changes together should stay together.

### O: Open/Closed Principle
"Open for extension, closed for modification": add behavior without editing existing, tested code.

```kotlin
// ❌ Every new notification type edits this function
fun render(n: Notification) = when (n.type) {
    "appointment" -> …
    "lab_result" -> …
    else -> …
}

// ✅ Sealed hierarchy: adding a type forces handling everywhere (exhaustive when),
//    OR a strategy map when types come from plugins/modules:
interface NotificationRenderer { fun canRender(n: Notification): Boolean; @Composable fun Render(n: Notification) }
```

Kotlin nuance: **sealed classes + exhaustive `when`** deliberately go *against* OCP. Adding a
subtype modifies every `when`, and the compiler helps you find them all. That's great for **closed
sets** you own (UI states). Use polymorphism or strategies for **open sets** (plugins, per-module
features).

### L: Liskov Substitution Principle
Subtypes must be usable wherever the base type is expected, **without surprises**.

```kotlin
interface AppointmentRepository { suspend fun cancel(id: String) }

class ReadOnlyCacheRepository : AppointmentRepository {
    override suspend fun cancel(id: String) = throw UnsupportedOperationException()   // ❌ LSP violation
}
```

Signs of a violation:
- overrides that throw "not supported",
- overrides that ignore input,
- stronger preconditions or weaker guarantees,
- callers checking `is SubType`.

The classic example is `Square extends Rectangle`. Kotlin's read-only `List` vs `MutableList`
split is LSP done right.

### I: Interface Segregation Principle
Clients shouldn't depend on methods they don't use.

```kotlin
// ❌ Fat interface: the profile screen depends on payment methods
interface UserRepository { fun profile(); fun updateProfile(); fun payments(); fun addCard(); fun notifications() }

// ✅ Role interfaces
interface ProfileRepository { … }
interface PaymentRepository { … }
```

In Kotlin, **function types** are the smallest interface: a component that needs to load data
can take `suspend () -> List<Doctor>` instead of a whole repository. That's very test-friendly.

### D: Dependency Inversion Principle
High-level policy shouldn't depend on low-level details. **Both depend on abstractions**, and the
abstraction is owned by the high-level side.

```kotlin
// domain (high level) owns the interface
interface AppointmentRepository { fun observeUpcoming(): Flow<List<Appointment>> }

// data (low level) implements it
class AppointmentRepositoryImpl(private val api: AppointmentApi, private val dao: AppointmentDao) : AppointmentRepository
```

DIP is a **design** principle. Dependency **injection** (file 05) is the **technique** that wires
implementations in. They're related but not the same.

**Overkill when:** you create an interface for every class "in case". An interface with exactly
one implementation and no test fake needing it is just noise. Kotlin classes are easy to fake
with a constructor-injected function or `open` class when needed. Add the interface when a second
implementation (or a fake) actually appears.

---

## 6. Other principles you'll be quoted in reviews

| Principle | Meaning | Caveat |
|---|---|---|
| **DRY** (Don't Repeat Yourself) | each piece of **knowledge** has one representation | it's about knowledge, not identical-looking code. Two validators that look alike but follow different business rules should stay separate |
| **WET / Rule of three** | duplicate once, abstract on the third occurrence | prevents premature abstraction |
| **AHA** (Avoid Hasty Abstractions, Kent C. Dodds) | prefer duplication over the wrong abstraction | "duplication is far cheaper than the wrong abstraction" (Sandi Metz) |
| **KISS** | simplest thing that works | simple ≠ easy; simple means few concepts |
| **YAGNI** | don't build for imagined futures | build extension points when the 2nd case arrives |
| **Law of Demeter** | talk to friends, not strangers: avoid `a.b().c().d()` | fluent APIs and data navigation are fine |
| **Composition over inheritance** | build behavior by combining objects (delegation `by`) | inheritance couples to the parent's internals ("fragile base class") |
| **Coupling / cohesion** | minimize dependencies between modules, maximize relatedness inside | the measure behind all the rest |
| **Tell, don't ask** | ask objects to do things instead of pulling their data and deciding outside | `appointment.canBeCancelled(now)` vs `if (a.status == X && a.date > now …)` |
| **Immutability** | prefer `val`, read-only collections, data class `copy` | makes state predictable, thread-safe, and Compose-stable |

### Primitive obsession and value classes

```kotlin
fun book(doctorId: String, patientId: String, slotId: String)   // easy to swap arguments silently

@JvmInline value class DoctorId(val value: String)
@JvmInline value class PatientId(val value: String)
fun book(doctorId: DoctorId, patientId: PatientId, slotId: SlotId)  // compiler catches swaps, zero runtime cost
```

---

## 7. Code smells catalog (Fowler) and their refactorings

| Smell | Symptom | Refactoring |
|---|---|---|
| **Long function** | scrolling to understand | Extract Function, Replace Temp with Query |
| **Large class / God object** | 1,000-line ViewModel | Extract Class, split by responsibility |
| **Long parameter list** | 6+ params | Introduce Parameter Object, Preserve Whole Object |
| **Primitive obsession** | `String` for IDs, phones, money | Value classes, small types |
| **Feature envy** | function uses another class's data more than its own | Move Function to that class |
| **Data clumps** | the same 3 fields travel together | Extract a data class |
| **Shotgun surgery** | one change → edits in 10 files | Move related code together (Inline/Move) |
| **Divergent change** | one class changes for many reasons | Split (SRP) |
| **Switch statements** repeated on the same type | many `when(type)` | Sealed class with behavior, polymorphism |
| **Speculative generality** | unused abstractions, params "for later" | Inline, remove (YAGNI) |
| **Temporary field** | field only valid in some states | Model the states (sealed class) |
| **Message chains** | `a.b.c.d.e` | Hide Delegate |
| **Middle man** | class that only delegates | Remove Middle Man (pass-through use cases!) |
| **Comments as deodorant** | comments explaining confusing code | Rename, extract |
| **Mutable shared state** | `var` lists passed around | Immutable data + copy |

---

## 8. Refactoring safely

Refactoring means **changing structure without changing behavior**, in small steps, with tests
green after each one.

1. **Characterization tests first.** If code has no tests, write tests that capture current
   behavior (even weird behavior) before touching it (Michael Feathers, *Working Effectively with
   Legacy Code*).
2. **Use IDE refactorings** (Android Studio: Extract Function `Ctrl+Alt+M`, Extract Variable
   `Ctrl+Alt+V`, Rename `Shift+F6`, Move `F6`, Change Signature `Ctrl+F6`, Inline `Ctrl+Alt+N`).
   They're mechanical and safe.
3. **One refactoring per commit**, separate from behavior changes. Reviewers can verify
   "pure refactor" commits quickly.
4. **Strangler fig** for big rewrites: build the new version next to the old one, move callers
   gradually, then delete the old one. That's what you're doing with the newdesign migration.
5. **Boy Scout rule:** leave code a little better than you found it, but keep unrelated cleanups
   out of feature PRs (or in separate commits).

---

## 9. Reading these books critically

- *Clean Code* (2008) has great principles but some dated advice. Its function-size rules taken
  literally create fragmented code, and some examples are Java-specific. Ousterhout's book
  disagrees with it on several points, and that debate is worth knowing (see Resources).
- Principles are **heuristics, not laws**. In reviews, say *why* something hurts (change
  amplification, testability) rather than just naming a principle.

---

## Pitfalls

1. Applying SOLID mechanically: an interface per class, five-line classes everywhere.
2. DRY-ing code that only *looks* similar and coupling unrelated features.
3. "Utils" and "Manager" classes as junk drawers.
4. Refactoring and changing behavior in the same commit.
5. Refactoring without tests.
6. Comments that restate code, or that are outdated.
7. Primitive IDs everywhere.
8. Huge ViewModels and screens "because it's one screen".

---

## Interview questions

1. Explain each SOLID principle with an Android example, and a case where applying it is overkill.
2. What's the difference between DIP and DI?
3. Why can a sealed class + `when` be both good design and an OCP violation?
4. What's a deep module? Give examples of shallow modules in Android code.
5. When is duplication better than abstraction?
6. Name five code smells and the refactoring for each.
7. How do you refactor a 1,500-line class without breaking it?
8. What makes a good name? How long should names be?
9. What's the Law of Demeter, and when is it fine to break it?
10. How would you explain "complexity" to a junior developer?

---

## Exercises

1. **Split the ticket screen.** Plan (on paper, then on a branch) the split of
   `ConsultationTicketDetailsScreen` by responsibility: list files, components, state owned by each.
2. **Smell hunt.** Find five code smells in Pro or the patient app. For each: name, location,
   refactoring. Fix two with characterization tests first.
3. **Value classes.** Introduce `DoctorId`, `ClinicId`, `AppointmentId` in one feature and
   count the call sites where the compiler found real mix-up risk.
4. **Naming conventions.** Write one page of naming conventions for your team (fetch vs load,
   Screen/Content/State naming, test names).
5. **Book debate.** Read Ousterhout chapters 1–6 and the "Clean Code vs Philosophy of Software
   Design" discussion. Write five lines on where you agree with each.

---

## Resources (with what you'll learn there)

### Books
- **A Philosophy of Software Design** (John Ousterhout, 2nd ed. 2021): **read first**
  - Complexity, deep modules, information hiding.
  - "Define errors out of existence", comments as design.
  - The best modern book on design. Short and practical.
- **Refactoring, 2nd edition** (Martin Fowler, 2018): https://refactoring.com/catalog/
  - The full catalog of smells and refactorings with mechanics (step-by-step safe moves).
  - The online catalog is free to browse.
- **Clean Code** (Robert C. Martin, 2008)
  - Naming, functions, comments, error handling.
  - Read critically: the principles hold, some examples are dated.
- **Working Effectively with Legacy Code** (Michael Feathers)
  - Characterization tests, seams, breaking dependencies to get code under test.
- **The Pragmatic Programmer, 20th anniversary edition** (Hunt & Thomas)
  - DRY (the real definition), orthogonality, tracer bullets, broken windows.

### Articles and talks (search by exact title)
- **"The Wrong Abstraction"**, Sandi Metz (sandimetz.com/blog)
  - "Duplication is far cheaper than the wrong abstraction". How abstractions rot when special
    cases pile up, and the fix: inline them back.
- **"AHA Programming"**, Kent C. Dodds (kentcdodds.com/blog/aha-programming)
  - Avoid Hasty Abstractions: optimize for change first, and abstract when patterns are clear.
- **"Clean Code vs. A Philosophy of Software Design"**, a written debate between Robert Martin and
  John Ousterhout (GitHub: johnousterhout/aposd-vs-clean-code)
  - Where the two authors disagree (method length, comments, TDD), argued point by point.
- **"Code Smells"**, Refactoring Guru: https://refactoring.guru/refactoring/smells
  - An illustrated catalog of smells and refactorings with examples. Great for quick reference.
- **"SOLID Principles in Kotlin"**, *ProAndroidDev* (Medium)
  - Kotlin-specific SOLID examples (sealed classes, extension functions, delegation).
- **"Simple Made Easy"**, Rich Hickey, Strange Loop 2011 (talk)
  - The difference between simple (few intertwined concepts) and easy (familiar).
  - One of the most influential programming talks.
- **"Kotlin coding conventions"**: https://kotlinlang.org/docs/coding-conventions.html
  - Official naming, formatting and idiom guidance for Kotlin.
- **"Android Kotlin style guide"**: https://developer.android.com/kotlin/style-guide
  - Google's Kotlin style rules used in AndroidX.

---

## Checklist

- [ ] I can explain SOLID with examples and counter-examples
- [ ] I found and refactored code smells with tests first
- [ ] I introduced value classes for IDs in one feature
- [ ] I wrote team naming conventions
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
