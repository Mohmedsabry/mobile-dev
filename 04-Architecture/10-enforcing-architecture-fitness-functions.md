# Enforcing Architecture: Fitness Functions, Architecture Tests and Dependency Rules

> **Status:** ✅ Written in full · **Time:** ~4 hours · **Prerequisites:** files 04, 06 and 09 of this phase, Phase 6 file 01, Phase 9 files 01 and 02

## Why it matters

Every architecture looks clean on the day it's designed. Six months later, someone imports a
repository into a composable "just this once", a feature module depends on another feature's
internals, and the domain layer imports `android.content.Context`. Nobody decided to break the
architecture. It **eroded**, one small shortcut at a time.

The fix is to treat architecture rules like any other requirement: **write them as automated checks**
that run in CI. In *Building Evolutionary Architectures*, these checks are called **fitness
functions**: objective measures of how well the system meets an architecture goal.

---

## 1. What a fitness function is

> A fitness function is any mechanism that gives an objective assessment of an architecture
> characteristic.

| Characteristic | Fitness function | Where it runs |
|---|---|---|
| Layering / dependency direction | architecture tests (Konsist, ArchUnit), Gradle module rules | CI on every PR |
| Modularity | module graph checks (no feature → feature dependencies, no cycles) | CI |
| Performance | Macrobenchmark startup ≤ X ms, API p95 latency ≤ Y ms in load tests | nightly / pre-release |
| App size | APK/AAB size budget (fail if +500 KB without approval) | CI |
| Security | dependency vulnerability scans, no secrets in code, lint security rules | CI (Phase 8 file 08) |
| Accessibility | screenshot + accessibility checks (Phase 3 file 07) | CI |
| Reliability | error budget burn alerts (SLOs) | production monitoring (Phase 12 file 04) |
| Cost | Infracost diff threshold in Terraform PRs | CI (Phase 12 file 05) |

- **Atomic** (one rule) vs **holistic** (several together, like a full load test).
- **Triggered** (on each change) vs **continuous** (monitoring in production).
- Start with **a few rules that protect the most important decisions**, not a hundred rules nobody
  understands.

---

## 2. Gradle module rules (Android and backend)

The cheapest enforcement is **making wrong dependencies impossible**:

```
:app
:feature:clinics:api      :feature:clinics:impl
:feature:calendar:api     :feature:calendar:impl
:core:domain   :core:data   :core:designsystem   :core:testing
```

- **`api`/`impl` split:** other features depend only on `:feature:x:api` (interfaces, routes, models).
  `impl` is wired only in `:app` (Phase 4 file 06).
- **`implementation` vs `api` configurations** in Gradle: use `implementation` so transitive
  dependencies don't leak.
- **Convention plugins** set the allowed dependencies per module type (Phase 9 file 01).
- **Module graph checks** (custom Gradle tasks or plugins such as `module-graph-assert`, or a script
  reading `./gradlew :app:dependencies`):

```kotlin
// build-logic: a simple rule — feature impl modules must never depend on other feature impl modules
tasks.register("checkModuleRules") {
    doLast {
        rootProject.subprojects.filter { it.path.endsWith(":impl") }.forEach { p ->
            p.configurations.filter { it.name == "implementation" || it.name == "api" }
                .flatMap { it.dependencies.withType(ProjectDependency::class.java) }
                .filter { it.path.startsWith(":feature:") && it.path.endsWith(":impl") }
                .forEach { throw GradleException("${p.path} must not depend on ${it.path}") }
        }
    }
}
```

- Visualize the graph regularly (module dependency graph tools, or the generated graph in Now in
  Android) to spot cycles and hubs.

---

## 3. Architecture tests in code

### Konsist (Kotlin-first)

```kotlin
class ArchitectureTest {
    @Test
    fun `domain layer has no Android or data dependencies`() {
        Konsist.scopeFromProject()
            .files.withPackage("..domain..")
            .assertFalse { file ->
                file.imports.any { it.name.startsWith("android.") || it.name.contains(".data.") }
            }
    }

    @Test
    fun `ViewModels end with ViewModel and live in presentation packages`() {
        Konsist.scopeFromProject()
            .classes().withParentClassOf(ViewModel::class)
            .assertTrue { it.name.endsWith("ViewModel") && it.resideInPackage("..presentation..") }
    }

    @Test
    fun `screens use UiStateWrapper for loading and error states`() {        // a project-specific rule
        Konsist.scopeFromProject()
            .functions().withAnnotationOf(Composable::class).withNameEndingWith("Screen")
            .assertTrue { it.text.contains("UiStateWrapper") || it.hasAnnotationOf(Preview::class) }
    }
}
```

- Konsist reads Kotlin source code, so it can check naming, packages, annotations, imports and even
  code text.
- Great for **project conventions** like the ones in MedicaProf Pro's `REFACTORING_RULES.md` (use
  `newdesign` components, `ProTheme` colors, `@ProPreviews`): turn the important ones into tests.

### ArchUnit (JVM bytecode, Java/Kotlin)
- Mature, widely used on backends (Spring, Ktor). Layered architecture checks, cycle detection,
  "classes in `..internal..` are not accessed from other modules".
- `layeredArchitecture().layer("Domain")...whereLayer("Domain").mayNotAccessAnyLayer()`.

### Lint and detekt custom rules
- **Android Lint** custom checks: for example "no `Color(0x…)` outside the theme package", "no
  hardcoded strings in composables".
- **detekt** custom rules and the `ForbiddenImport` / `ForbiddenMethodCall` rules: ban
  `android.util.Log` (use Timber/Kermit), ban `GlobalScope`, ban `java.util.Date`.
- These give feedback **in the IDE**, before CI.

---

## 4. Other useful fitness functions

- **Size budgets:** fail the build if the release AAB grows more than a threshold (Phase 9 file 02).
- **Performance budgets:** Macrobenchmark startup and frame timing on a CI device or Firebase Test
  Lab, compared with a baseline (Phase 7 file 03).
- **API compatibility:** Binary Compatibility Validator / `apiDump` for libraries and shared modules
  (Phase 9 file 05). Event and API schema compatibility checks for backends (Phase 11 file 07).
- **Dependency rules:** allowed licenses, no deprecated libraries, Renovate/Dependabot with
  vulnerability gating (Phase 8 file 08).
- **Documentation as code:** ADRs in the repository; C4 diagrams generated from code or kept next to
  it (Phase 13 file 03).
- **Production fitness:** SLOs and error budgets for availability and latency; crash-free rate
  thresholds that stop staged rollouts (Phase 9 file 03).

---

## 5. Introducing rules into an existing codebase

1. **Measure first:** run the rule in "report only" mode and count violations.
2. **Baseline:** record existing violations (detekt and lint support baseline files; Konsist can
   exclude files) so the rule **only fails for new code**.
3. **Burn down:** fix old violations gradually (boy-scout rule, or a tracked tech-debt item).
4. **Explain each rule:** link it to the ADR or rules document ("why we don't depend on feature impl
   modules"). Rules without reasons get disabled.
5. **Keep tests fast:** architecture tests should run in seconds, in the normal test task.
6. **Review rules over time:** delete rules that no longer match the architecture. Fitness functions
   should evolve with the system.

---

## Pitfalls

- Architecture only documented in diagrams and wikis, never checked.
- Too many rules at once, failing on hundreds of old violations (the team disables them).
- Rules without explanations.
- Using `api` instead of `implementation` everywhere (leaking dependencies).
- Slow architecture checks that people skip.
- Treating fitness functions as fixed forever.

---

## Interview questions

1. What is a fitness function? Give examples for different architecture characteristics.
2. How do you stop a modular architecture from eroding over time?
3. How would you enforce "the domain layer must not depend on Android" automatically?
4. Konsist vs ArchUnit vs lint/detekt rules: when do you use each?
5. How do you introduce new architecture rules into a large legacy codebase?
6. What performance or size budgets would you put in CI for a mobile app?

---

## Exercises

1. **Konsist in Pro.** Add Konsist tests to MedicaProf Pro for 3 rules from `REFACTORING_RULES.md` (for
   example: no raw `Color(0x…)` in screens, screens use `UiStateWrapper`, previews use
   `@ProPreviews`/`@ProScreenPreviews`). Use a baseline for existing violations.
2. **Module rule.** Write a Gradle task that fails when a feature `impl` module depends on another
   feature `impl` module, and run it in CI.
3. **detekt rules.** Configure `ForbiddenImport` for `android.util.Log`, `java.util.Date` and
   `kotlinx.coroutines.GlobalScope`.
4. **Size budget.** Add a CI step that compares the release AAB size with `main` and fails above a
   threshold.
5. **Backend.** Add ArchUnit or Konsist tests to the MedicaLab backend that enforce module boundaries
   from file 09's modular monolith.

---

## Resources (with what you'll learn there)

### Books
- **"Building Evolutionary Architectures"** (Neal Ford, Rebecca Parsons, Patrick Kua, Pramod Sadalage; 2nd edition)
  - Fitness functions, incremental change, and architecture that evolves safely. **The main source
    for this file.**
- **"Fundamentals of Software Architecture"** (Richards and Ford), chapters on architecture
  characteristics and governance
  - How to measure and govern characteristics.

### Tools and documentation
- **Konsist**: https://docs.konsist.lemonappdev.com/
  - Kotlin architecture and convention tests: scopes, declarations, assertions, and Android examples.
- **ArchUnit**: https://www.archunit.org/userguide/html/000_Index.html
  - Layered architecture rules, cycle checks and custom rules for JVM projects.
- **detekt (rules and custom rules)**: https://detekt.dev/
  - Static analysis for Kotlin, forbidden imports, and writing custom rules.
- **Android Lint API (custom lint checks)**: https://googlesamples.github.io/android-custom-lint-rules/
  - Writing and testing custom lint checks for Android projects.
- **Binary Compatibility Validator**: https://github.com/Kotlin/binary-compatibility-validator
  - Tracking public API changes of libraries and shared modules.

### Articles and talks (search by exact title)
- **"Fitness function-driven development"** (Thoughtworks)
  - How to choose and write fitness functions as a team.
- **"Now in Android: modularization"** (github.com/android/nowinandroid, `docs/ModularizationLearningJourney.md`)
  - A real modular Android app with convention plugins and a module graph.
- **"Enforcing architecture with Konsist"** (community articles and talks; search by title)
  - Practical Konsist rules for Android clean architecture.

---

## Checklist

- [ ] I can define fitness functions for the most important architecture characteristics
- [ ] My module structure makes wrong dependencies hard (api/impl, `implementation`, convention plugins)
- [ ] I write Konsist/ArchUnit tests and lint/detekt rules for key conventions
- [ ] I use size, performance and API-compatibility budgets in CI
- [ ] I introduce rules with baselines and explanations, and evolve them over time

## My notes

_Write your 5-line summary here after finishing the file._
