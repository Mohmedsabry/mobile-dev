# Modularization

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 01–05, Phase 9 basics of Gradle helpful

## Why it matters

As apps grow:
- builds slow down,
- every change recompiles everything,
- "internal" classes are visible everywhere,
- architecture rules exist only on paper.

Modularization fixes these by turning package boundaries into **compiler-enforced module
boundaries**. You already work with modules (`newdesign` is a separate library). This file
teaches you to design a module graph for a whole app.

---

## 1. Why modularize (and why not)

| Benefit | How |
|---|---|
| **Build speed** | Gradle compiles modules in parallel, and unchanged modules are cached (incremental + build cache). A change in `:feature:clinics` doesn't recompile `:feature:chat` |
| **Encapsulation** | `internal` = module-private. Implementation details are hidden for real |
| **Enforced architecture** | `:core:domain` can't import Retrofit if it doesn't depend on it |
| **Ownership** | teams own modules (CODEOWNERS per directory) |
| **Reuse** | share `:core:designsystem` across apps (your newdesign!) |
| **Dynamic delivery** | Play Feature Delivery: download features on demand |
| **Faster tests** | run only the tests of affected modules |

Costs:
- More Gradle configuration (mitigated by convention plugins).
- Navigation and DI across modules need design.
- Over-modularizing (100 tiny modules) increases configuration time and complexity.
- An initial migration effort.

**When:** once the app has several features or developers, or builds take more than about 1–2
minutes incrementally. A small app with one developer may not need it, but `:core:designsystem`
and feature separation pay off early.

---

## 2. Module types (the Now in Android model)

```
:app                         (wires everything: NavHost, DI graph, Application)
 ├── :feature:clinics        (screens + ViewModels for one feature)
 ├── :feature:calendar
 ├── :feature:chat
 ├── :core:designsystem      (theme, components: like newdesign)
 ├── :core:ui                (shared composables that depend on domain models)
 ├── :core:domain            (use cases, pure Kotlin)
 ├── :core:data              (repositories)
 ├── :core:database          (Room)
 ├── :core:network           (Retrofit/OkHttp, DTOs)
 ├── :core:datastore         (preferences/proto)
 ├── :core:model             (domain models, pure Kotlin, no deps)
 ├── :core:common            (dispatchers, result types, utils)
 ├── :core:testing           (fakes, test rules shared by all modules)
 └── :sync                   (WorkManager sync)
```

Dependency rules:
- **Features never depend on other features.** They depend on `core` modules.
- `:app` depends on all features.
- `core` modules form a DAG (no cycles): `data → network, database, model`.
- `:core:model` and `:core:domain` are pure Kotlin/JVM modules: no Android, fast to build, easy
  to test.

### Variations
- **API/impl split** for big features: `:feature:clinics:api` (route classes, public interfaces)
  + `:feature:clinics:impl`. Other modules depend only on `api`. Changing `impl` never
  recompiles dependents.
- **Layer modules per feature** (`:feature:clinics:data/domain/ui`) for large teams. Usually
  overkill.

---

## 3. `api` vs `implementation`

```kotlin
// :core:data/build.gradle.kts
dependencies {
    api(projects.core.model)              // consumers of :core:data also see :core:model (it's in public signatures)
    implementation(projects.core.network) // hidden: consumers can't use Retrofit DTOs
    implementation(projects.core.database)
}
```

- **`implementation`**: the dependency is private. Consumers don't see it, and changes to it
  **don't** force consumers to recompile. **Default to this.**
- **`api`**: the dependency is part of your public ABI (your public functions expose its types).
  Consumers get it transitively. Use it only when your public API mentions its types.
- `compileOnly` (annotations, provided at runtime), `testImplementation`,
  `androidTestImplementation`, `testFixtures`.

Overusing `api` causes **recompilation cascades** and leaks internals. The
**dependency-analysis-gradle-plugin** (Tony Robalik) tells you which dependencies are unused,
should be `api`, or should be `implementation`.

### Type-safe project accessors

```kotlin
// settings.gradle.kts
enableFeaturePreview("TYPESAFE_PROJECT_ACCESSORS")
// then: implementation(projects.core.designsystem)
```

---

## 4. Navigation and DI across feature modules

### Navigation
Features expose a graph-builder function and route types. `:app` connects them through callbacks:

```kotlin
// :feature:clinics
@Serializable object ClinicsGraph
fun NavGraphBuilder.clinicsGraph(onOpenCalendar: (ClinicId) -> Unit) { … }
fun NavController.navigateToClinics() = navigate(ClinicsGraph)

// :feature:calendar
@Serializable data class CalendarRoute(val clinicId: String)
fun NavGraphBuilder.calendarGraph(onBack: () -> Unit) { … }

// :app
NavHost(navController, startDestination = HomeRoute) {
    clinicsGraph(onOpenCalendar = { id -> navController.navigate(CalendarRoute(id.value)) })
    calendarGraph(onBack = navController::popBackStack)
}
```

`:feature:clinics` never imports `:feature:calendar`. If many features need to navigate to one
destination, put its route in an `api` module.

### DI
Each module declares its own Hilt `@Module`s with `@InstallIn`. Hilt aggregates them in `:app`.
Interfaces live in `api`/`core` modules, and bindings in impl modules. Multibindings let features
contribute (initializers, deep link handlers) without central registration.

---

## 5. Convention plugins (build-logic)

Without them, every module copy-pastes 50 lines of `android { compileSdk … kotlinOptions … }`.
Convention plugins centralize that configuration:

```
build-logic/
└── convention/
    ├── build.gradle.kts
    └── src/main/kotlin/
        ├── AndroidLibraryConventionPlugin.kt
        ├── AndroidFeatureConventionPlugin.kt
        ├── AndroidComposeConventionPlugin.kt
        └── HiltConventionPlugin.kt
```

```kotlin
class AndroidFeatureConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) = with(target) {
        pluginManager.apply("medicaprof.android.library")
        pluginManager.apply("medicaprof.android.compose")
        pluginManager.apply("medicaprof.hilt")
        dependencies {
            add("implementation", project(":core:designsystem"))
            add("implementation", project(":core:ui"))
            add("implementation", libs.findLibrary("androidx-hilt-navigation-compose").get())
            add("testImplementation", project(":core:testing"))
        }
    }
}
```

```kotlin
// settings.gradle.kts
pluginManagement { includeBuild("build-logic") }

// :feature:clinics/build.gradle.kts: the whole file
plugins { alias(libs.plugins.medicaprof.android.feature) }
android { namespace = "com.medicaprof.feature.clinics" }
dependencies { implementation(projects.core.data) }
```

- Prefer `includeBuild("build-logic")` over `buildSrc`. A `buildSrc` change invalidates the whole
  build cache, while included builds are more cache-friendly.
- Combine it with the **version catalog** (`libs.versions.toml`), which you already use.

---

## 6. Measuring build performance

- **Build scans:** `./gradlew assembleDebug --scan` gives a timeline, task durations, cache hits
  and configuration time. Develocity is free for public scans.
- **Gradle Profiler:** benchmark scenarios like "ABI change in `:core:model`" vs "non-ABI change
  in a feature".
- **Configuration cache:** `org.gradle.configuration-cache=true` skips the configuration phase
  when nothing changed. A big win in multi-module builds.
- **Build cache:** `org.gradle.caching=true`, plus a remote cache for CI.
- **Parallel:** `org.gradle.parallel=true`.
- **Module graph visualization:** the Now in Android `graph` task, `gradle-dependency-graph-generator`,
  or the **Module Graph Assert** plugin to forbid feature → feature dependencies.
- Measure **before and after** every structural change. Modularization can make builds slower if
  done badly (too many modules, too much `api`).

Key metric: **incremental build time after a typical change** (for example editing one
ViewModel). That's what developers feel 100 times a day.

---

## 7. Migration strategy for an existing app (Pro)

Don't rewrite. Migrate incrementally (strangler pattern):

1. **Set up build-logic** and the version catalog (if not already done). Zero behavior change.
2. **Extract leaf core modules first**, the ones with no app dependencies:
   - `:core:model` (data classes),
   - `:core:common` (dispatchers, Result),
   - `:core:designsystem` (Pro-specific components; newdesign stays external).
3. **Extract `:core:network` and `:core:database`.** Move Retrofit services, DTOs and Room.
4. **Extract `:core:data`** (repositories) with interfaces.
5. **Extract one feature** (pick a well-bounded one, like Accessibility settings or Clinics).
   Fix the visibility errors. They show you the hidden coupling.
6. **Repeat per feature.** `:app` shrinks to wiring.
7. **Add guards:** the module graph assert plugin, the dependency analysis plugin, and CODEOWNERS.

Tips:
- **Move files with git** (`git mv`) to preserve history. Do one module per PR.
- Expect **circular dependency** discoveries. Break them by moving shared types down into `core`
  or by introducing interfaces.
- Resources (strings, drawables) move with their feature. Shared strings go in `:core:ui` or a
  resources module. Watch for `R` class namespace changes (`nonTransitiveRClass=true` is the
  default now and speeds builds).

---

## Pitfalls

1. Feature → feature dependencies.
2. `api` everywhere, causing recompilation cascades.
3. A giant `:core:common` junk-drawer module that everyone depends on and that changes often.
4. Too many tiny modules (configuration overhead).
5. Copy-pasted Gradle config instead of convention plugins.
6. Using `buildSrc` for frequently-changing logic.
7. Not measuring. Assuming modularization automatically speeds builds.
8. Big-bang migration PRs.

---

## Interview questions

1. Why modularize an Android app? What are the costs?
2. Describe a typical module graph (app, feature, core).
3. `api` vs `implementation`? How does it affect build speed?
4. How do features navigate to each other without depending on each other?
5. What are convention plugins? Why prefer `includeBuild` over `buildSrc`?
6. How would you measure the impact of modularization?
7. How would you modularize an existing monolithic app step by step?
8. What's an API/impl module split?

---

## Exercises

1. **Module map.** Plan Pro's module map (features + core) with a migration order. List the
   expected circular dependencies.
2. **Extract one feature.** On a branch, extract `:feature:accessibility` (small and well-bounded).
   Measure the incremental build time for a ViewModel change before and after with Gradle Profiler.
3. **Convention plugin.** Create `build-logic` with an Android library + Compose plugin and use it
   in the new module.
4. **Dependency analysis.** Run the dependency-analysis plugin on the patient app (which has
   `newdesign` as a module) and fix its advice.
5. **Build scan.** Run a build scan on both apps. Find the three slowest tasks and the cache hit
   rate.

---

## Resources (with what you'll learn there)

### Official documentation
- **Guide to Android app modularization**: https://developer.android.com/topic/modularization
  - Benefits, pitfalls, and when to modularize.
- **Common modularization patterns**: https://developer.android.com/topic/modularization/patterns
  - Module types, communication between features, DI and navigation across modules,
    high-cohesion/low-coupling rules.
- **Now in Android: modularization learning journey**: https://github.com/android/nowinandroid/blob/main/docs/ModularizationLearningJourney.md
  - The reasoning behind Now in Android's module graph, with diagrams. **Must read.**
- **Now in Android build-logic**: https://github.com/android/nowinandroid/tree/main/build-logic
  - Real convention plugins (Android app, library, feature, Compose, Hilt, Jacoco, Room).
- **Gradle: sharing build logic with convention plugins**: https://docs.gradle.org/current/userguide/implementing_gradle_plugins_convention.html
  - How to write convention plugins and share build logic between modules.
- **Gradle: api vs implementation (java-library plugin)**: https://docs.gradle.org/current/userguide/java_library_plugin.html#sec:java_library_separation
  - How API and implementation configurations affect compile classpaths and recompilation.
- **Gradle configuration cache**: https://docs.gradle.org/current/userguide/configuration_cache.html
  - How it works, requirements, and common incompatibilities.
- **Optimize your build speed**: https://developer.android.com/build/optimize-your-build
  - Android-specific build tips: non-transitive R classes, KSP, configuration cache, profiling.
- **Play Feature Delivery**: https://developer.android.com/guide/playcore/feature-delivery
  - Dynamic feature modules and on-demand/conditional delivery.

### Tools
- **Dependency Analysis Gradle Plugin** (Tony Robalik): https://github.com/autonomousapps/dependency-analysis-gradle-plugin
  - Finds unused dependencies, `api` vs `implementation` misuse, and redundant plugins.
- **Gradle Profiler**: https://github.com/gradle/gradle-profiler
  - Benchmarks build scenarios (ABI and non-ABI changes) reproducibly.
- **Module Graph Assert**: https://github.com/jraska/modules-graph-assert
  - Enforces module dependency rules (max height, forbidden feature → feature).

### Articles and talks (search by exact title)
- **"Modularization: a successful journey"**, Josef Raska (Medium)
  - A real migration story with build time measurements and lessons learned.
- **"Herding Elephants"** and **"Stop using Gradle buildSrc. Use composite builds instead"**,
  Josef Raska / Tony Robalik (Medium / dev.to)
  - Why `buildSrc` invalidates caches and how included builds fix it.
- **"Android at Scale: modularization at Square / Airbnb / Uber"** engineering blog posts
  - How large companies structure hundreds of modules (API/impl splits, build performance teams).
- **"Gradle best practices for Android"**, Google I/O / Android Dev Summit talks (Xavier Ducrohet
  and the AGP team)
  - The AGP team's recommendations on configuration time, caching and plugin authoring.

---

## Checklist

- [ ] I can design an app/feature/core module graph with rules
- [ ] I extracted one feature module and measured build times
- [ ] I wrote a convention plugin
- [ ] I can explain api vs implementation and its build impact
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
