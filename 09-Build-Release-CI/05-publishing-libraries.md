# Publishing Libraries: Maven, Versioning and API Compatibility

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01 (Gradle) and 02 (CI/CD), Phase 4 file 06 (modularization)

## Why it matters

Sooner or later you'll publish a library:
- a **shared design system** used by several apps (like a `newdesign` component library shared
  between a patient app and a doctor app),
- a networking or analytics core,
- a KMP module,
- or an open-source project.

Publishing is easy. **Keeping consumers working** is the hard part. A small change, like adding a
parameter to a composable or a property to a data class, can break the apps that depend on you.
Sometimes that's a compile error. Sometimes it's a **runtime crash**, a `NoSuchMethodError` when two
libraries were compiled against different versions of a shared dependency.

Seniors know how to publish properly, how to version, and how to **protect binary compatibility**.

---

## 1. Where to publish

| Destination | Use |
|---|---|
| **Maven Central** | public open-source libraries. Publishing goes through Sonatype's **Central Portal** (the old OSSRH service was shut down in 2025). Requires a verified namespace (your domain or GitHub), PGP signatures, sources and javadoc JARs |
| **Google Maven** | only for Google's libraries |
| **Private repositories** (GitHub Packages, Google Artifact Registry, JFrog Artifactory, Sonatype Nexus, AWS CodeArtifact) | internal company libraries |
| **JitPack** | builds from GitHub on demand. Convenient, but less control and reproducibility; avoid for important libraries |
| `mavenLocal()` | local testing only (`publishToMavenLocal`) |

Remember **repository content filtering** on the consumer side (Phase 8 file 08), so internal
group ids can only come from your private repository.

---

## 2. Publishing an Android library

```kotlin
// newdesign/build.gradle.kts
plugins {
    id("com.android.library")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.compose")
    `maven-publish`
    signing
}

android {
    namespace = "com.medicaprof.newdesign"
    compileSdk = 36
    defaultConfig {
        minSdk = 24
        consumerProguardFiles("consumer-rules.pro")   // R8 rules your consumers need
    }
    resourcePrefix = "nd_"                            // avoid resource name clashes in consumers
    publishing {
        singleVariant("release") { withSourcesJar(); withJavadocJar() }
    }
}

kotlin { explicitApi() }                              // section 4

publishing {
    publications {
        register<MavenPublication>("release") {
            groupId = "com.medicaprof"
            artifactId = "newdesign"
            version = libs.versions.newdesign.get()   // e.g. "1.6.0"
            afterEvaluate { from(components["release"]) }
            pom {
                name.set("MedicaProf New Design")
                description.set("Shared Compose design system for MedicaProf apps")
                licenses { license { name.set("Proprietary") } }
                scm { url.set("https://github.com/medicaprof/newdesign") }
            }
        }
    }
    repositories {
        maven("https://maven.pkg.github.com/medicaprof/newdesign") {
            name = "GitHubPackages"
            credentials { username = System.getenv("GITHUB_ACTOR"); password = System.getenv("GITHUB_TOKEN") }
        }
    }
}
signing { sign(publishing.publications["release"]) }   // keys from CI secrets
```

- The **vanniktech `gradle-maven-publish-plugin`** reduces this boilerplate, and it supports the
  Central Portal, KMP and Android in one configuration. Many libraries use it.
- **Gradle Module Metadata** (`.module` files) is published next to the POM. It carries variant
  information (Android/JVM/KMP targets, Kotlin attributes) that a POM can't express.
- **Publish from CI** on a version tag (`v1.6.0`), never from a laptop. Signing keys and tokens live
  in CI secrets.

### Library-specific Android concerns
- **`api` vs `implementation` dependencies:** use `api` only for types that appear in your public
  API (for example, if a public function returns an OkHttp type). Everything else is
  `implementation`, so you don't leak transitive dependencies into consumers.
- **minSdk:** a library's minSdk forces the consumers' minSdk. Keep it as low as is reasonable.
- **Consumer R8 rules** (`consumerProguardFiles`) for reflection or serialization in your library.
  Never ship rules that turn off optimization for everyone (`-dontoptimize`, broad `-keep class **`).
- **Resources:** use a `resourcePrefix`. Non-transitive R classes (the default in new projects)
  avoid accidental dependence on other libraries' resources.
- **Manifest:** keep permissions and components out of libraries unless they're essential.
  They merge into every consumer.
- **Compose libraries:** consumers must use a compatible Kotlin / Compose compiler setup. Document
  the minimum Compose BOM. Mark your UI model classes `@Immutable` / `@Stable` (or provide a
  stability configuration), so consumers' composables can skip (Phase 3 file 03).

---

## 3. Versioning

**Semantic Versioning (SemVer): `MAJOR.MINOR.PATCH`**
- **PATCH:** bug fixes, no API change.
- **MINOR:** new features, **backward compatible** (source **and** binary).
- **MAJOR:** breaking changes.

**Practices:**
- **Changelog** for each release (Keep a Changelog format). Conventional Commits can generate it
  (Phase 9 file 04).
- **Pre-releases:** `2.0.0-alpha01`, `-beta01`, `-rc01` (the AndroidX style) for testing breaking
  changes with consumers.
- **A BOM** (`java-platform` / a `platform` artifact) if you publish several artifacts that must
  match versions (`newdesign-core`, `newdesign-icons`, `newdesign-charts`).
- **Deprecation cycle** instead of sudden removals:

```kotlin
@Deprecated(
    message = "Use MedicaButton(onClick, style = ButtonStyle.Primary)",
    replaceWith = ReplaceWith("MedicaButton(onClick, style = ButtonStyle.Primary)"),
    level = DeprecationLevel.WARNING,   // next minor: ERROR; next major: HIDDEN / removed
)
@Composable
public fun PrimaryButton(onClick: () -> Unit, text: String) { /* delegate to the new API */ }
```

---

## 4. Source vs binary compatibility

- **Source compatible:** consumers' code still **compiles** against the new version.
- **Binary compatible:** consumers' **already compiled** code (or other libraries compiled against
  the old version) still **runs** with the new version, without recompiling.

**Binary compatibility matters because of transitive dependencies.**
- Example: the app uses library A, compiled against `newdesign 1.4`, and the app itself uses
  `newdesign 1.5`.
- Gradle picks **1.5** for both.
- If 1.5 removed or changed a method that A calls, the app **crashes at runtime** with
  `NoSuchMethodError`, even though everything compiled.
- The same thing happens with Material 3: a library built against M3 1.4 running with M3 1.5 can
  crash if a function signature changed between them.

### Changes that break binary compatibility in Kotlin
| Change | Why it breaks |
|---|---|
| Adding a parameter to a public function, **even with a default value** | the JVM signature changes. Old callers look for the old signature. Add a **new overload** instead, and keep the old one (deprecated, delegating), or use `@JvmOverloads` for Java callers |
| Adding a parameter to a **public `@Composable`** | same as above: the Compose compiler also adds hidden parameters, so composable signatures are especially fragile. Keep the old overload |
| Adding a property to a public **`data class`** | `copy()`, `componentN()` and the constructor signatures change. **Avoid data classes in public APIs** (use regular classes with `equals`/`hashCode`, or builders), or treat them as frozen |
| Changing a return type, or a parameter type (even `Int` → `Long`) | different JVM signature |
| Removing or renaming public declarations | obviously |
| Making a class `final` (removing `open`), or changing visibility | consumers' subclasses or calls break |
| Changing a **`public inline`** function's body | the old body is **already inlined** into consumers. Not a crash, but consumers keep the old behavior until they recompile. Inline bodies may only use public or `@PublishedApi internal` declarations |
| Adding a subclass to a public **sealed** class/interface, or a value to an enum | source-breaking for consumers' exhaustive `when` (and runtime surprises for old compiled code) |
| Changing a `const val` | the old value is inlined into consumers |
| Moving a top-level function to another file | the generated `FileNameKt` class changes. Use `@file:JvmName` to keep it stable |

### Tools that catch it
- **Explicit API mode** (`kotlin { explicitApi() }`): the compiler requires an explicit visibility
  modifier and return type on every public declaration. That prevents accidental public API.
- **Binary compatibility validator:** dumps the public API to a `.api` file committed in the
  repository. CI fails if the API changes without an updated dump, so every API change is visible
  in code review. It started as the `org.jetbrains.kotlinx.binary-compatibility-validator` plugin.
  That plugin is now in maintenance mode. The Kotlin Gradle Plugin has ABI validation built in
  (`abiValidation`), which is still experimental.

```bash
./gradlew apiDump    # after an intentional API change: updates newdesign/api/newdesign.api
./gradlew apiCheck   # in CI: fails on unreviewed API changes
```

- **Metalava** (used by AndroidX) is a heavier alternative with API compatibility checks between
  versions.

---

## 5. Developing a library with its consumers

- **Composite builds:** `includeBuild("../newdesign")` in the consumer's `settings.gradle.kts`.
  Gradle substitutes the published dependency with the local project, so you can change the library
  and see the effect in the app immediately, without publishing.
- **A sample / catalog app** inside the library repository, showing every component in light/dark
  and LTR/RTL. Run screenshot tests on it (Phase 6 file 05).
- **Test against the oldest and newest supported dependency versions** (for example the minimum and
  latest Compose BOM) in CI.
- **Documentation:** KDoc on all public APIs, generated with **Dokka**, plus a README with setup and
  examples, and a migration guide for each major version.
- **Ownership and support:** who reviews PRs, how consumers request features, the release
  cadence, and how long old major versions get fixes.

---

## 6. KMP libraries

- One Gradle project publishes many artifacts: a root artifact with Gradle Module Metadata, plus one
  per target (`-android`, `-jvm`, `-iosarm64`, `-iossimulatorarm64`, …).
- **Apple targets must be built on macOS.** Publish from a macOS CI runner (or split the jobs and
  publish carefully, so the metadata stays consistent).
- For iOS consumers who don't use Gradle, also publish an **XCFramework** through Swift Package
  Manager (KMMBridge can automate it).
- Binary compatibility tools support KLib ABI validation for Native targets (check your Kotlin version).

---

## Pitfalls

- Publishing from a developer's laptop with personal credentials.
- Leaking dependencies with `api` when `implementation` is enough.
- `data class`es and default parameters in the public API that later need to grow.
- Adding parameters to public composables without keeping the old overload.
- No API dump check, so breaking changes slip into minor versions.
- Consumer R8 rules that disable optimization for everyone.
- Resources without a prefix (clashes in consumers).
- Version mismatches between library dependencies and consumer dependencies (for example a design
  library built on one Material 3 version and used with another), with no compatibility testing.
- No changelog, no deprecation cycle, sudden removals.

---

## Interview questions

1. How do you publish an Android library to a private Maven repository?
2. What's the difference between source and binary compatibility? Give a real crash example.
3. Why is adding a parameter with a default value a binary-breaking change?
4. Why are data classes risky in a library's public API?
5. What does explicit API mode do? What does the binary compatibility validator do?
6. `api` vs `implementation` in a library: when do you use each?
7. How do you develop a library and an app together without publishing every change?
8. What's special about publishing a KMP library?

---

## Exercises

1. **Publish internally.** Publish a small design-system module to GitHub Packages (or a local
   Maven folder) from CI on a tag, with sources, a POM, and signing.
2. **Compatibility gate.** Add explicit API mode and the binary compatibility validator (or built-in
   ABI validation) to the library. Make an intentional breaking change, and watch `apiCheck` fail
   in CI.
3. **Safe evolution.** Add a new parameter to a public composable the binary-compatible way (a new
   overload, the old one deprecated and delegating). Write a test that calls both.
4. **Composite build.** Use `includeBuild` to develop the library and a consumer app together.
5. **Version matrix.** In CI, run the library's sample app tests against two Compose BOM versions
   (the minimum supported and the latest). Document the supported range in the README.
6. **Migration guide.** Write a changelog and a short migration guide for a pretend 2.0.0 with one
   removed API.

---

## Resources (with what you'll learn there)

### Official documentation
- **Android: Publish your library**: https://developer.android.com/build/publish-library
  - Configuring publication variants, sources and javadoc JARs, and uploading to repositories.
- **Android: Library module best practices / Create an Android library**: https://developer.android.com/studio/projects/android-library
  - Resources, manifest merging, consumer R8 rules, and AAR contents.
- **Gradle: Maven Publish plugin**: https://docs.gradle.org/current/userguide/publishing_maven.html
  - Publications, POM customization, repositories and signing.
- **Gradle Module Metadata**: https://docs.gradle.org/current/userguide/publishing_gradle_module_metadata.html
  - Why variant-aware metadata matters for Android and KMP libraries.
- **Gradle: Composite builds**: https://docs.gradle.org/current/userguide/composite_builds.html
  - Developing libraries and consumers together.
- **Sonatype Central Portal: Publishing**: https://central.sonatype.org/publish/publish-portal-guide/
  - Namespace verification, requirements (signatures, sources, javadoc), and the move from OSSRH.
- **vanniktech gradle-maven-publish-plugin**: https://vanniktech.github.io/gradle-maven-publish-plugin/
  - Simplified publishing to Maven Central and other repositories for Android, JVM and KMP.
- **Kotlin: Backward compatibility guidelines for library authors**: https://kotlinlang.org/docs/api-guidelines-backward-compatibility.html
  - The official list of binary-breaking changes and how to avoid them (default arguments, data
    classes, inline functions, `@PublishedApi`).
- **Kotlin: Library authors' guidelines (explicit API, minimizing API, predictability)**: https://kotlinlang.org/docs/api-guidelines-introduction.html
  - Designing readable, consistent and evolvable public APIs.
- **Binary compatibility validator**: https://github.com/Kotlin/binary-compatibility-validator
  - API dumps, `apiCheck`, and KLib validation.
- **Semantic Versioning 2.0.0**: https://semver.org/ and **Keep a Changelog**: https://keepachangelog.com/
  - Version meaning and changelog format.
- **Dokka**: https://kotlinlang.org/docs/dokka-introduction.html
  - Generating API documentation from KDoc.

### Articles and talks (search by exact title)
- **"Public API challenges in Kotlin"** (Jake Wharton, jakewharton.com)
  - Why data classes and default parameters are traps for library authors, with alternatives.
- **"Designing Compose APIs"** / **"API Guidelines for Jetpack Compose"** (AndroidX `compose-api-guidelines.md` on android.googlesource.com)
  - How Google designs composable APIs: parameter order, slots, modifiers, and evolution rules.
- **"Kotlin binary compatibility for library authors"** (talks at KotlinConf; search by title)
  - Real cases of `NoSuchMethodError` and how ABI validation prevents them.
- **"Effective Java" Item 51 "Design method signatures carefully" and the chapter on interfaces**
  - Classic advice on API design that still applies to Kotlin libraries.

---

## Checklist

- [ ] I can publish an Android/KMP library from CI with proper metadata and signing
- [ ] I use `implementation` by default, consumer R8 rules, and a resource prefix
- [ ] I version with SemVer, a changelog and a deprecation cycle
- [ ] I know which Kotlin and Compose changes break binary compatibility
- [ ] My library uses explicit API mode and an API dump check in CI
- [ ] I develop with composite builds and test against a range of dependency versions

## My notes

_Write your 5-line summary here after finishing the file._
