# Testing Strategy: What, Where and How Much

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** Phase 4 (architecture)

## Why it matters

Tests are how you change code without fear. Without them:
- every refactor (like your newdesign migration) risks silent regressions,
- every release needs long manual QA,
- seniors become afraid to touch old code.

But tests also cost time to write, run and maintain. A **strategy** decides which tests give the
most confidence per hour spent. That's a senior responsibility, and a common interview topic
("how would you test this app?").

---

## 1. Models: pyramid, trophy, honeycomb

### Test pyramid (Mike Cohn)

```
          ▲  few      E2E / UI tests on devices      slow, flaky, expensive, high confidence per test
         ▲▲▲          Integration tests
       ▲▲▲▲▲▲▲  many  Unit tests                      fast, cheap, isolated
```

### Testing trophy (Kent C. Dodds, web-oriented)

Static analysis at the base (types, lint), then unit, then **a big integration layer**, then E2E.
"Write tests. Not too many. Mostly integration."

### Honeycomb (Spotify, for microservices)
Mostly **integration** tests of each service through its real API, and few implementation-detail
unit tests.

### What it means for Android
- **Static analysis** is free confidence: Kotlin's type system, Lint, Detekt, the Compose compiler
  checks.
- **Unit tests (local JVM)** for logic: ViewModels, reducers, use cases, mappers, validators,
  formatting. Milliseconds each.
- **Integration tests** for layers working together: repository + Room + MockWebServer, ViewModel +
  real repository + fake API, Hilt graphs. Still on the JVM with Robolectric where possible.
- **UI tests** for screens: Compose tests on stateless screens with fake state (JVM via
  Robolectric, or a device).
- **Screenshot tests** for visual regressions: very high value for design systems like newdesign.
- **E2E tests** on devices for a few critical flows: login, booking, payment.

The exact shape matters less than the principle: **push tests as low as they can go while still
catching the bugs you care about.**

---

## 2. Android test types and where they run

| Type | Source set | Runs on | Speed | Use for |
|---|---|---|---|---|
| Local unit | `src/test` | JVM | ⚡ ms | pure Kotlin logic |
| Robolectric | `src/test` | JVM with simulated Android framework | 🚀 100s of ms (first test slow) | Android APIs (Context, resources), Compose UI, Room |
| Instrumented | `src/androidTest` | emulator or device | 🐢 seconds | real framework behavior, real SQLite, hardware, system UI |
| Screenshot (Paparazzi/Roborazzi) | `src/test` (or `screenshotTest`) | JVM | 🚀 | visual regressions |
| Macrobenchmark / Baseline Profile | separate `:benchmark` module | device | 🐢 | performance (Phase 7) |

```bash
./gradlew testDebugUnitTest                # local + Robolectric
./gradlew connectedDebugAndroidTest        # instrumented on a connected device
./gradlew pixel6api34DebugAndroidTest      # Gradle Managed Device (file 06)
```

---

## 3. What to test

### Test behavior, not implementation

```kotlin
// ❌ Tests implementation: breaks on any refactor, proves little
verify { repository.getDoctors() }
verify(exactly = 1) { mapper.map(any()) }

// ✅ Tests behavior: what the user or caller observes
assertEquals(ContentState.Loaded(listOf(expectedDoctorUi)), viewModel.state.value.content)
```

Good tests:
- **survive refactoring** (they only change when behavior changes),
- **fail for real bugs** (and only real bugs),
- **are readable as specifications**,
- **run fast and deterministically**.

### Priorities (where bugs hurt)
1. **Business rules:**
   - cancellation policy, slot availability, prices, age calculation,
   - validation (phone, national ID, DOB),
   - dosage or medical calculations (**critical in a health app**).
2. **State transitions:** reducers, ViewModels (loading → content → error), booking flows.
3. **Mappers and parsing:** DTO → domain (null handling, unknown enums, date and time zone parsing).
4. **Data layer:** repository caching, sync, outbox, migrations.
5. **Critical UI flows:** login, booking, payment, plus accessibility semantics.
6. **Design system components:** screenshots in all locales, themes and font scales.

### What not to test (much)
- Trivial getters, data classes, framework code (Room's generated DAOs, Retrofit itself).
- Private functions directly. Test them through the public API. (If you badly want to test a
  private function, it may want to be its own class.)
- Exact log lines or analytics call counts (unless they're business-critical).

---

## 4. Code coverage

Coverage tools (**Kover** for Kotlin, **JaCoCo**) report which lines and branches ran during
tests.

```kotlin
// build.gradle.kts
plugins { id("org.jetbrains.kotlinx.kover") version "0.9.1" }
kover {
    reports {
        filters { excludes { classes("*_Factory", "*_HiltModules*", "*ComposableSingletons*", "*.BuildConfig") } }
        verify { rule { minBound(60) } }       // fail the build under 60% line coverage
    }
}
// ./gradlew koverHtmlReport  → build/reports/kover/html/index.html
```

**What coverage tells you:** which code is **definitely untested**. That's useful for finding
risky gaps.

**What it doesn't tell you:** whether the tests **assert anything meaningful**. A test that calls
everything and asserts nothing gets 100% coverage.

Better practices:
- Use coverage to **find gaps in critical code**, not as a vanity number.
- **Coverage on changed lines** (diff coverage in CI) beats a global percentage.
- **Mutation testing** (Pitest + `pitest-kotlin`, or Arcmutate) changes your code (flips `>` to
  `>=`) and checks if tests fail. It measures **test quality**. Expensive, but eye-opening on core
  logic.
- Typical healthy targets: 70–90% for domain and data logic, lower for UI glue. **Set targets by
  module, not globally.**

---

## 5. Flaky tests

A flaky test passes and fails without code changes. It destroys trust: people start ignoring red
builds.

| Cause | Cure |
|---|---|
| Real time (`delay`, `Thread.sleep`, `System.currentTimeMillis`) | virtual time (`runTest`), injected `Clock` |
| Real dispatchers (`Dispatchers.IO` in code under test) | inject dispatchers, `MainDispatcherRule` (file 03) |
| Shared mutable state between tests (singletons, static caches, DB files) | fresh instances per test, in-memory DB, reset in `@After` |
| Test order dependence | each test sets up its own state. Run tests in random order to detect it |
| Animations in UI tests | disable animations (`testOptions.animationsDisabled = true`), the `mainClock` API |
| Network calls to real servers | MockWebServer, fakes |
| Async UI without synchronization | Compose's auto-sync, `waitUntil`, idling resources. Never `sleep` |
| Locale, time zone, device differences | pin `Locale.setDefault`, time zone, and screen config in tests |
| Emulator instability | Gradle Managed Devices, retries **only** at the infrastructure level, ATD images |

Policy:
- **Quarantine** a flaky test immediately (move it to a separate suite or `@Ignore` with a ticket).
- **Fix or delete it within days.**
- Track flakiness in CI (most CI systems can report it).

---

## 6. Making code testable

Testability is a design property. Code is hard to test when it **hides its dependencies**.

| Hidden dependency | Make it injectable |
|---|---|
| `LocalDate.now()`, `Instant.now()`, `System.currentTimeMillis()` | inject `java.time.Clock` (or a `TimeProvider`) |
| `Dispatchers.IO` / `Default` hard-coded | inject `CoroutineDispatcher` (qualifiers in Hilt) |
| `UUID.randomUUID()`, `Random` | inject an `IdGenerator` / `Random` |
| Singletons (`Analytics.log`) | interface + DI |
| `Context` for strings in ViewModels | `UiText` (Phase 4, file 03) |
| Static Android APIs (`Build.VERSION`, `ConnectivityManager`) | small wrapper interfaces |
| Network and DB | repository interfaces + fakes |

```kotlin
class AgeCalculator(private val clock: Clock) {
    fun ageOn(dateOfBirth: LocalDate): Int = Period.between(dateOfBirth, LocalDate.now(clock)).years
}

@Test fun `age on birthday counts the new year`() {
    val clock = Clock.fixed(Instant.parse("2026-12-19T10:00:00Z"), ZoneOffset.UTC)
    assertEquals(30, AgeCalculator(clock).ageOn(LocalDate.of(1996, 12, 19)))
}
```

- **Pure functions** (output depends only on input) are the easiest code to test. Push logic into
  them: reducers, validators, calculators, mappers.
- **Functional core, imperative shell** (Gary Bernhardt): pure decision logic in the core, and a
  thin shell doing I/O. Test the core heavily and the shell lightly.

---

## 7. A test strategy document

A one-page strategy answers:
1. **Goals:** what confidence we need (for example "no regression in booking and payment; design
   system visually stable in EN/AR/FR").
2. **Layers and tools:**
   - unit: JUnit + Truth/AssertK + Turbine + fakes,
   - Robolectric for Compose screens,
   - Paparazzi/Roborazzi for components,
   - a few instrumented E2E tests on GMD.
3. **What each layer covers** (with examples).
4. **Coverage targets per module** and diff coverage in CI.
5. **CI policy:** which tests run per PR (unit, screenshot, Robolectric) vs nightly (instrumented,
   E2E, macrobenchmarks).
6. **Flaky test policy.**
7. **Ownership:** who writes tests (everyone, in the same PR as the feature).

---

## Pitfalls

1. Only E2E tests (the "ice cream cone" anti-pattern): slow and flaky.
2. Testing implementation details with mocks everywhere.
3. Chasing a coverage percentage with assertion-free tests.
4. Tolerating flaky tests.
5. Hidden time, randomness and dispatchers in production code.
6. No tests for medical and business calculations.
7. Tests written "later" (never).

---

## Interview questions

1. Explain the test pyramid. What would your pyramid look like for an Android app?
2. Local, Robolectric and instrumented tests: when do you use each?
3. What does code coverage measure, and what doesn't it? What's mutation testing?
4. What causes flaky tests, and how do you fix them?
5. How do you make code that uses the current time testable?
6. What should you test in a ViewModel?
7. "Functional core, imperative shell": what does it mean?
8. How would you introduce testing into a legacy app with no tests?

---

## Exercises

1. **Test strategy.** Write a one-page test strategy for MedicaProf Pro (layers, tools, coverage
   targets per module, CI policy).
2. **Kover.** Add Kover to Pro. Find the five riskiest untested classes (business logic with low
   coverage) and write tests for two.
3. **Clock injection.** Find a ViewModel or class that uses `LocalDate.now()` (calendar, age,
   appointment status) and inject a `Clock`. Test boundary cases (midnight, time zones, DST).
4. **Flakiness hunt.** Run the Pro unit test suite ten times (`--rerun-tasks`) and look for any
   test that changes result.
5. **Mutation testing spike.** Run Pitest on one pure-logic class and fix the surviving mutants.

---

## Resources (with what you'll learn there)

### Official documentation
- **Fundamentals of testing Android apps**: https://developer.android.com/training/testing/fundamentals
  - Test types, scope (small/medium/large), and where tests run.
- **What to test in Android**: https://developer.android.com/training/testing/fundamentals/what-to-test
  - Google's recommendations per layer: ViewModels, data layer, UI, edge cases.
- **Testing strategies**: https://developer.android.com/training/testing/fundamentals/strategies
  - Test scope vs fidelity, the testing pyramid for Android, and architecture for testability.
- **Robolectric**: https://robolectric.org/
  - Running Android tests on the JVM: configuration, shadows, and SDK versions.
- **Kover**: https://kotlin.github.io/kotlinx-kover/gradle-plugin/
  - Setup, filters, verification rules, and merged reports for multi-module projects.
- **Now in Android testing approach**: https://github.com/android/nowinandroid/blob/main/docs/ArchitectureLearningJourney.md#testing
  - "No mocks": test doubles via fakes, and the structure of tests across modules.

### Articles, talks and books (search by exact title)
- **"The Practical Test Pyramid"**, Ham Vocke (martinfowler.com/articles/practical-test-pyramid.html)
  - The best long-form explanation of test layers, with concrete examples of each test type.
- **"Write tests. Not too many. Mostly integration."**, Kent C. Dodds (kentcdodds.com)
  - The testing trophy and the cost/confidence trade-off.
- **"Testing of Microservices"** (the honeycomb), Spotify engineering blog
  - Why integration-heavy testing works for services.
- **"Eradicating Non-Determinism in Tests"**, Martin Fowler (martinfowler.com)
  - The causes of flakiness (isolation, async, time, remote services) and remedies. A classic.
- **"Flaky Tests at Google and How We Mitigate Them"**, Google Testing Blog
  - Flakiness statistics at scale and mitigation strategies.
- **"Boundaries"**, Gary Bernhardt (talk, 2012)
  - "Functional core, imperative shell": designing for testability with pure functions.
- **Unit Testing: Principles, Practices, and Patterns** (Vladimir Khorikov, Manning)
  - What makes a good test (protection against regressions, resistance to refactoring), mocks vs
    fakes, and the London vs classical schools. **The best book on this topic.**
- **Software Engineering at Google** (free online: https://abseil.io/resources/swe-book), chapters
  11–14 on testing
  - Test sizes, test doubles, larger tests, and how Google scales testing culture.

---

## Checklist

- [ ] I wrote a test strategy for Pro
- [ ] I set up Kover and tested risky gaps
- [ ] I injected a Clock and tested time edge cases
- [ ] I can explain flakiness causes and cures
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
