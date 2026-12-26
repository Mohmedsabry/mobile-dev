# Gradle in Depth

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** Phase 4 file 06 (modularization)

## Why it matters

Gradle runs every build, test and release. Developers lose **hours per week** to slow builds and
mysterious dependency problems. You've already felt one: publishing `newdesign` to **mavenLocal**,
bumping versions to avoid stale caches, and the Material3 binary mismatch.

Understanding Gradle turns these from "magic" into **engineering problems you can fix**, and build
expertise is a very visible senior skill on any team.

---

## 1. The Gradle lifecycle

Every build runs three phases:

| Phase | What happens | Files involved | Keep it fast by… |
|---|---|---|---|
| **1. Initialization** | determine which projects (modules) take part, set up included builds | `settings.gradle.kts` | few included builds, no heavy logic |
| **2. Configuration** | **evaluate every project's build script**, create tasks, build the **task graph** | `build.gradle.kts`, plugins, convention plugins | **configuration cache**, lazy task APIs, no I/O or network in configuration |
| **3. Execution** | run the requested tasks and their dependencies (skipping up-to-date or cached ones) | task actions | build cache, incremental tasks, parallelism |

```bash
./gradlew :app:assembleDebug --dry-run     # see which tasks would run (no execution)
./gradlew :app:dependencies                # dependency tree per configuration
./gradlew help --task assembleDebug        # task details
./gradlew assembleDebug --scan             # build scan: full timeline and insights
./gradlew assembleDebug --profile          # local HTML profile report
```

### Tasks and the task graph
- A **task** is a unit of work (`compileDebugKotlin`, `mergeDebugResources`, `packageDebug`).
- Tasks declare **inputs** (files, properties) and **outputs**. Gradle uses them for:
  - **up-to-date checks:** inputs and outputs unchanged → `UP-TO-DATE`, skip,
  - **build cache:** the same input hash was built before (locally or remotely) → `FROM-CACHE`,
    reuse the outputs,
  - **dependencies between tasks:** if task B consumes task A's output, A runs first
    automatically.

### Lazy configuration (why it matters)

```kotlin
// ❌ Eager: creates/configures the task during configuration even if never run
tasks.create("printVersion") { … }
val v = project.version.toString()                // resolved immediately

// ✅ Lazy: configured only if the task is in the graph
tasks.register("printVersion") {
    val versionName = providers.gradleProperty("appVersion")          // Provider<String>, resolved at execution
    doLast { println(versionName.get()) }
}
```

Use `register` (not `create`), `Provider`/`Property` types, and `named(...)`/`configureEach`
instead of `getByName`/`all`. That lets Gradle skip configuring tasks it won't run, and it's
required for configuration cache compatibility.

---

## 2. Kotlin DSL, version catalogs and BOMs

### Version catalog (`gradle/libs.versions.toml`): you already use it

```toml
[versions]
kotlin = "2.2.20"
agp = "8.13.0"
composeBom = "2025.10.00"
newdesign = "1.2.6"

[libraries]
androidx-compose-bom = { group = "androidx.compose", name = "compose-bom", version.ref = "composeBom" }
androidx-compose-material3 = { group = "androidx.compose.material3", name = "material3" }    # version from BOM
medicaprof-newdesign = { group = "com.medicaprof", name = "newdesign", version.ref = "newdesign" }

[bundles]
compose-ui = ["androidx-compose-ui", "androidx-compose-material3", "androidx-compose-ui-tooling-preview"]

[plugins]
android-application = { id = "com.android.application", version.ref = "agp" }
kotlin-compose = { id = "org.jetbrains.kotlin.plugin.compose", version.ref = "kotlin" }
```

(The version numbers above are illustrative. Use the current ones.)

### Platforms and BOMs

```kotlin
dependencies {
    implementation(platform(libs.androidx.compose.bom))   // aligns all Compose artifact versions
    implementation(libs.androidx.compose.material3)       // no version needed
    implementation(platform("com.squareup.okhttp3:okhttp-bom:5.1.0"))
}
```

A BOM is a **platform**: it recommends versions for a group of artifacts so they stay compatible.
`enforcedPlatform` forces them (use rarely).

### Dependency resolution and conflicts
- When two dependencies need different versions of the same library, Gradle picks the **highest**
  version by default (optimistic upgrade), unless constraints say otherwise.
- This is exactly how your **Material3 1.4 vs 1.5** problem happened: Pro resolved Material3 1.5
  (through its BOM), while `newdesign` was **compiled against 1.4**. At runtime, newdesign called
  a method signature that changed in 1.5 → `NoSuchMethodError`.
- Tools:

```bash
./gradlew :app:dependencyInsight --dependency androidx.compose.material3:material3 --configuration releaseRuntimeClasspath
# shows which version was selected and WHY (which dependency requested what)
```

- Controls:

```kotlin
dependencies {
    constraints {
        implementation("androidx.compose.material3:material3:1.5.0") { because("align with newdesign compiled version") }
    }
}
configurations.configureEach {
    resolutionStrategy {
        failOnVersionConflict()              // strict: make conflicts explicit (noisy, but educational)
        force("com.google.code.gson:gson:2.11.0")
    }
}
// Strict version (refuse anything else):
implementation("androidx.compose.material3:material3") { version { strictly("1.4.0") } }
```

- **Dependency locking** (`dependencyLocking { lockAllConfigurations() }` + `--write-locks`)
  makes builds reproducible by locking resolved versions in `gradle.lockfile`.
- **Dependency verification** (`gradle/verification-metadata.xml`) checks checksums and
  signatures against supply chain attacks (Phase 8, file 01).

---

## 3. Making builds fast

### `gradle.properties` essentials

```properties
org.gradle.jvmargs=-Xmx6g -XX:+UseParallelGC -Dfile.encoding=UTF-8
org.gradle.parallel=true                 # build independent modules in parallel
org.gradle.caching=true                  # build cache (local; add remote in CI)
org.gradle.configuration-cache=true      # skip configuration when nothing changed
org.gradle.configuration-cache.parallel=true   # newer Gradle: parallel configuration-cache loading/storing
kotlin.incremental=true
android.nonTransitiveRClass=true         # default in AGP 8; smaller R classes, faster builds
```

### Configuration cache
It caches the **result of the configuration phase** (the task graph). Subsequent builds with the
same inputs skip configuration entirely: seconds saved on every build in multi-module projects.

Requirements:
- No access to `project` at execution time.
- No reading files or environment variables eagerly during configuration (use `providers.*`).
- Plugin support. Gradle reports problems in an HTML report and tells you what to fix.

### Build cache
- **Local:** `~/.gradle/caches/build-cache-1`. Reuses outputs across branches and clean builds.
- **Remote:** CI populates it, and developers download outputs (Develocity, the Gradle remote cache
  node, or `gradle-build-action`/`setup-gradle` cache in GitHub Actions). Huge wins for teams.
- **Cacheability** requires tasks with well-declared inputs and outputs and **relative path
  sensitivity**. Some tasks aren't cacheable. The build scan shows cache misses and the reasons.

### Diagnosing slow builds
1. `--scan` → **Timeline** (which tasks take the longest, serial bottlenecks), **Performance →
   Configuration** (slow plugins and scripts), **Build cache** (miss reasons), **Dependency
   resolution** time.
2. **Gradle Profiler** for reproducible benchmarks of scenarios (an ABI change in a core module,
   a resource change).
3. Usual suspects:
   - kapt (migrate to **KSP**),
   - too many `api` dependencies (recompilation cascades),
   - dynamic versions (`1.+` triggers network checks),
   - custom tasks without inputs/outputs (always rerun),
   - `buildSrc` changes (invalidate everything),
   - huge modules,
   - Jetifier still enabled (`android.enableJetifier=true`: remove it if no old support-library
     deps remain),
   - low JVM heap causing GC thrashing.

---

## 4. Composite builds: fixing the newdesign mavenLocal workflow

### The current pain
- Change `newdesign` in `F:\MedicalProf` → `./gradlew :newdesign:publishToMavenLocal` → bump the
  version in Pro → sync Pro.
- Stale mavenLocal artifacts, forgotten publishes, and a "works on my machine" CI (CI has no
  mavenLocal!).
- **Binary mismatches**, because newdesign compiles against different dependency versions than Pro.

### Composite build: Gradle substitutes the binary dependency with the source project

```kotlin
// f:\MedicaProfPro\settings.gradle.kts
includeBuild("../MedicalProf") {                  // path to the build that contains :newdesign
    dependencySubstitution {
        substitute(module("com.medicaprof:newdesign")).using(project(":newdesign"))
    }
}
```

Now:
- `implementation(libs.medicaprof.newdesign)` in Pro builds **newdesign from source** as part of
  Pro's build.
- Edits in newdesign appear in Pro immediately (no publish step).
- **Both are compiled in one dependency resolution**, so newdesign compiles against the **same**
  Material3 version as Pro, which eliminates the binary-compat class of bugs during development.
- The IDE shows both projects together, with navigation and refactoring across them.

### Caveats
- The included build needs the `group`/`artifactId` coordinates set (`group = "com.medicaprof"`)
  so Gradle can match the module automatically, or explicit `dependencySubstitution` as shown.
- Including the **whole patient app build** also configures its `:app`. That's acceptable, or you
  can split `newdesign` into its own Gradle build (or repository) that both apps include.
- Make it **optional** for CI and other developers:

```kotlin
// settings.gradle.kts
val newdesignPath = providers.gradleProperty("newdesign.local.path").orNull
if (newdesignPath != null) includeBuild(newdesignPath)   // devs opt in via ~/.gradle/gradle.properties or local.properties
```

- For releases, still publish versioned artifacts to a **real repository** (GitHub Packages, a
  private Maven/Artifactory/Nexus, or Google Artifact Registry), not mavenLocal. CI can then
  resolve them.

**Long term:** put `newdesign` in its own repository with **semantic versioning**, the **binary
compatibility validator** (Phase 3, file 06), CI publishing to GitHub Packages, and both apps
consuming tagged versions, plus `includeBuild` for local co-development.

---

## 5. Convention plugins and build-logic

(Covered in Phase 4, file 06.) A short recap:
- Put shared configuration in `build-logic/convention` as **binary plugins** (Kotlin classes
  implementing `Plugin<Project>`) or **precompiled script plugins** (`*.gradle.kts` files in
  `src/main/kotlin`).
- `pluginManagement { includeBuild("build-logic") }` in settings.
- Module scripts shrink to `plugins { id("medicaprof.android.feature") }` + a namespace +
  feature-specific dependencies.
- Access the version catalog inside plugins:
  `extensions.getByType<VersionCatalogsExtension>().named("libs")`.

```kotlin
class AndroidLibraryComposeConventionPlugin : Plugin<Project> {
    override fun apply(target: Project) = with(target) {
        pluginManager.apply("com.android.library")
        pluginManager.apply("org.jetbrains.kotlin.plugin.compose")
        val libs = extensions.getByType<VersionCatalogsExtension>().named("libs")
        extensions.configure<LibraryExtension> {
            compileSdk = 36
            defaultConfig { minSdk = 24 }
            buildFeatures { compose = true }
        }
        extensions.configure<KotlinAndroidProjectExtension> { jvmToolchain(17) }
        dependencies {
            add("implementation", platform(libs.findLibrary("androidx-compose-bom").get()))
            add("implementation", libs.findBundle("compose-ui").get())
            add("debugImplementation", libs.findLibrary("androidx-compose-ui-tooling").get())
        }
    }
}
```

---

## 6. Android Gradle Plugin: variants, flavors, build types, source sets

### Build types and product flavors

```kotlin
android {
    buildTypes {
        debug { applicationIdSuffix = ".debug"; isDebuggable = true }
        release {
            isMinifyEnabled = true; isShrinkResources = true
            proguardFiles(getDefaultProguardFile("proguard-android-optimize.txt"), "proguard-rules.pro")
        }
        create("benchmark") { initWith(getByName("release")); signingConfig = signingConfigs.getByName("debug"); matchingFallbacks += "release" }
    }

    flavorDimensions += "environment"
    productFlavors {
        create("dev") { dimension = "environment"; applicationIdSuffix = ".dev"; buildConfigField("String", "API_URL", "\"https://dev-api.medicaprof.com/\"") }
        create("staging") { dimension = "environment"; applicationIdSuffix = ".staging"; buildConfigField("String", "API_URL", "\"https://staging-api.medicaprof.com/\"") }
        create("prod") { dimension = "environment"; buildConfigField("String", "API_URL", "\"https://api.medicaprof.com/\"") }
    }
    buildFeatures { buildConfig = true }
}
```

**Variants** = flavors × build types (`devDebug`, `stagingRelease`, `prodRelease`…). Each gets its
own tasks (`assembleProdRelease`). That's why your earlier `compileDevDebugKotlin` didn't exist:
Pro has no `dev` flavor, so the task is `compileDebugKotlin`.

### Source sets

```
src/main/        — shared
src/debug/       — debug only (e.g., network_security_config allowing user CAs, Chucker)
src/release/
src/dev/  src/prod/          — per flavor (e.g., google-services.json, icons with "DEV" badge)
src/devDebug/                — per variant
src/test/  src/androidTest/  src/testFixtures/  src/screenshotTest/
```

Resources and manifests **merge** from most specific to least specific (variant > build type >
flavor > main). Check the **merged manifest** tab in Android Studio.

### Variant API (AGP 7+/8+)
Customize variants lazily through `androidComponents`:

```kotlin
androidComponents {
    beforeVariants(selector().withBuildType("debug").withFlavor("environment" to "prod")) { it.enable = false }  // drop prodDebug
    onVariants { variant ->
        variant.manifestPlaceholders.put("appLabel", if (variant.buildType == "release") "MedicaProf Pro" else "Pro (${variant.name})")
    }
}
```

The old `applicationVariants.all { }` API is deprecated and removed in AGP 9.

### Signing configs
Keep keystores and passwords **out of the repo**. Read them from environment variables or
`local.properties` in CI (file 02). With **Play App Signing**, you upload with an **upload key**,
and Google signs with the app signing key.

---

## Pitfalls

1. Eager APIs (`tasks.create`, `getByName`, resolving providers in configuration).
2. Network, file or environment reads during configuration (breaks the configuration cache).
3. Dynamic versions (`+`) and no dependency locking or verification.
4. mavenLocal as a dependency source for shared libraries (and on CI).
5. Version conflicts resolved silently, causing runtime `NoSuchMethodError`.
6. kapt instead of KSP, Jetifier left on.
7. Copy-pasted module scripts instead of convention plugins.
8. `buildSrc` for frequently-changing build logic.
9. Secrets in build scripts.

---

## Interview questions

1. Explain Gradle's three build phases.
2. How do up-to-date checks and the build cache work?
3. What's the configuration cache, and what breaks it?
4. How does Gradle resolve version conflicts? How do you debug them?
5. What are BOMs/platforms?
6. What's a composite build? How would you use it for a shared design system?
7. What are convention plugins?
8. Build types vs product flavors vs variants? How do source sets merge?
9. How would you speed up a slow Android build?

---

## Exercises

1. **Composite build.** On a branch, replace mavenLocal for newdesign with an optional
   `includeBuild` (property-controlled). Document the steps in the Pro README and verify that the
   Material3 version is aligned.
2. **dependencyInsight.** Run `dependencyInsight` for `material3` in Pro and explain exactly why
   the selected version was chosen.
3. **Build scan.** Run `--scan` for Pro's `assembleDebug`. Fix the top two slow tasks or
   configuration costs (KSP migration, configuration cache problems, Jetifier).
4. **Convention plugin.** Write an "android library + compose" convention plugin and apply it to a
   new module.
5. **Configuration cache.** Enable it in Pro and fix any incompatibilities reported.
6. **Flavors.** Design dev/staging/prod flavors for MedicaLab with separate applicationIds, API
   URLs and app labels.

---

## Resources (with what you'll learn there)

### Official documentation
- **Gradle build lifecycle**: https://docs.gradle.org/current/userguide/build_lifecycle.html
  - Initialization, configuration, execution, and when scripts and tasks run.
- **Gradle: Lazy configuration (Providers/Properties)**: https://docs.gradle.org/current/userguide/lazy_configuration.html
  - Why `Provider`s exist, wiring task inputs and outputs lazily.
- **Task configuration avoidance**: https://docs.gradle.org/current/userguide/task_configuration_avoidance.html
  - `register` vs `create`, and eager APIs to avoid.
- **Version catalogs**: https://docs.gradle.org/current/userguide/version_catalogs.html
  - TOML format, bundles, plugins, and accessing catalogs in plugins.
- **Dependency resolution / conflict resolution**: https://docs.gradle.org/current/userguide/dependency_resolution.html
  - How Gradle selects versions, constraints, rich versions (`strictly`, `require`, `prefer`),
    and platforms.
- **Viewing and debugging dependencies**: https://docs.gradle.org/current/userguide/viewing_debugging_dependencies.html
  - `dependencies`, `dependencyInsight`, and build scans for dependency analysis.
- **Build cache**: https://docs.gradle.org/current/userguide/build_cache.html
  - Local and remote caches, cacheable tasks, and debugging cache misses.
- **Configuration cache**: https://docs.gradle.org/current/userguide/configuration_cache.html
  - How it works, requirements, and fixing problems.
- **Composite builds**: https://docs.gradle.org/current/userguide/composite_builds.html
  - `includeBuild`, dependency substitution, and plugin builds. **Exactly the newdesign fix.**
- **Dependency locking and verification**: https://docs.gradle.org/current/userguide/dependency_locking.html and https://docs.gradle.org/current/userguide/dependency_verification.html
  - Reproducible builds and supply-chain protection.
- **Configure your build (AGP)**: https://developer.android.com/build
  - Build types, flavors, variants, source sets, manifest merging, and signing.
- **Android Gradle plugin API / Variant API**: https://developer.android.com/build/extend-agp
  - `androidComponents`, `onVariants`, `beforeVariants`, and writing custom tasks for variants.
- **Migrate to version catalogs / KSP**: https://developer.android.com/build/migrate-to-catalogs and https://developer.android.com/build/migrate-to-ksp
  - Migration guides from Google.

### Articles, talks and tools (search by exact title)
- **"Gradle Profiler"**: https://github.com/gradle/gradle-profiler
  - Benchmarking build scenarios reproducibly.
- **"Build scans"**: https://scans.gradle.com/
  - Free build scans for insights into performance and dependencies.
- **"Herding Elephants: Gradle best practices"** and **"Stop using buildSrc"**, Tony Robalik /
  Josef Raska (blogs)
  - Convention plugins, avoiding `buildSrc`, and plugin authoring practices.
- **"Gradle Build Performance in Android"**, Android Developers talks (Android Dev Summit 2022/2023)
  - Configuration cache, non-transitive R, KSP, and measuring builds.
- **"Understanding Gradle"** video series, Jendrik Johannes (onepiece.software / YouTube)
  - An excellent free series that explains Gradle concepts from first principles.
- **"Composite builds for library development"**, *ProAndroidDev* (Medium)
  - Practical setup of `includeBuild` for co-developing libraries and apps.

---

## Checklist

- [ ] I can explain the lifecycle, caching and the configuration cache
- [ ] I diagnosed a version conflict with dependencyInsight
- [ ] I replaced mavenLocal with a composite build (on a branch)
- [ ] I sped up a build using a build scan
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
