# CI/CD Pipelines for Android

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** file 01, Phase 6 (testing)

## Why it matters

CI (Continuous Integration) runs checks on every change, so problems are caught **minutes** after
they're introduced instead of weeks later in QA. CD (Continuous Delivery/Deployment) makes
releasing **boring and repeatable**: one tag push → signed AAB → Play internal track.

Without CI:
- "works on my machine" bugs,
- forgotten tests,
- broken main branches,
- stressful manual releases.

A senior is expected to set this up and keep it fast.

---

## 1. GitHub Actions basics for Android

```yaml
# .github/workflows/ci.yml
name: CI
on:
  pull_request:
  push:
    branches: [main]

concurrency:                                # cancel outdated runs of the same PR
  group: ci-${{ github.ref }}
  cancel-in-progress: true

jobs:
  checks:
    runs-on: ubuntu-latest
    timeout-minutes: 30
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - uses: gradle/actions/setup-gradle@v4        # Gradle caching (deps, wrapper, build cache), build scan links
        with:
          cache-read-only: ${{ github.ref != 'refs/heads/main' }}   # only main writes the cache
      - name: Static analysis
        run: ./gradlew lintDebug detekt ktlintCheck --continue
      - name: Unit + Robolectric tests
        run: ./gradlew testDebugUnitTest
      - name: Screenshot tests
        run: ./gradlew verifyPaparazziDebug
      - name: Build
        run: ./gradlew assembleDebug bundleRelease -x lintVitalRelease
      - name: Upload reports on failure
        if: failure()
        uses: actions/upload-artifact@v4
        with:
          name: reports
          path: |
            **/build/reports/
            **/build/paparazzi/failures/
      - name: Upload APK
        uses: actions/upload-artifact@v4
        with: { name: app-debug, path: app/build/outputs/apk/debug/*.apk }
```

Key concepts:
- **Workflows** (YAML in `.github/workflows`) are triggered by **events** (`pull_request`, `push`,
  `workflow_dispatch`, `schedule`, `release`). **Jobs** run on **runners**. **Steps** run
  commands or **actions**.
- **Caching:** `gradle/actions/setup-gradle` caches `~/.gradle` (dependencies, wrapper, and
  configuration-cache data when enabled). It can save 50%+ of CI time.
- **Matrix builds:** run jobs across combinations (API levels, modules, flavors).

```yaml
strategy:
  fail-fast: false
  matrix:
    api-level: [26, 30, 34]
```

- **Secrets:** `${{ secrets.KEYSTORE_BASE64 }}`. They're masked in logs, and not available to PRs
  from forks (by design).
- **Environments** (`environment: production`) add protection rules: required reviewers before a
  deploy job runs, and environment-specific secrets.
- **Path filters** (`on.pull_request.paths`) skip workflows when only docs changed.
- **Reusable workflows** (`workflow_call`) and **composite actions** share setup across repos (for
  example newdesign and both apps).

### Emulators in CI

```yaml
  instrumented:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Enable KVM                          # hardware acceleration on Linux runners
        run: |
          echo 'KERNEL=="kvm", GROUP="kvm", MODE="0666", OPTIONS+="static_node=kvm"' | sudo tee /etc/udev/rules.d/99-kvm4all.rules
          sudo udevadm control --reload-rules && sudo udevadm trigger --name-match=kvm
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - uses: gradle/actions/setup-gradle@v4
      - name: Instrumented tests on Gradle Managed Device
        run: ./gradlew pixel6api34DebugAndroidTest -Pandroid.testoptions.manageddevices.emulator.gpu=swiftshader_indirect
```

Alternatives:
- `reactivecircus/android-emulator-runner` (a popular action that boots an emulator),
- Firebase Test Lab (real devices),
- **run instrumented tests nightly** instead of per PR if they're slow.

---

## 2. Pipeline stages

A good pipeline is **fast for PRs** (under 10–15 minutes) and **thorough nightly or before
release**.

| Stage | Tool | When | Why |
|---|---|---|---|
| Formatting | **ktlint** / Spotless (or ktfmt) | PR | no style debates in review |
| Static analysis | **Android Lint**, **Detekt** (+ compose rules) | PR | bugs, smells, API misuse, accessibility, security |
| Unit + Robolectric tests | JUnit | PR | logic and UI behavior |
| Screenshot tests | Paparazzi/Roborazzi | PR | visual regressions |
| Build | `assembleDebug`, `bundleRelease` | PR | it compiles; R8 works (release!) |
| Dependency/ABI checks | dependency-analysis, **binary-compatibility-validator** (`apiCheck`) for newdesign | PR | unexpected API breaks |
| Coverage | Kover (+ diff coverage comment) | PR | untested changes visible |
| Security | gitleaks, OSV-Scanner / Dependabot alerts, MobSF (nightly) | PR/nightly | secrets, vulnerable deps |
| Instrumented/E2E | GMD / Firebase Test Lab / Maestro | nightly + release | device behavior |
| Benchmarks | Macrobenchmark + baseline profile generation | release branch / weekly | performance regressions |
| Deploy | Gradle Play Publisher / fastlane | tag / manual | repeatable releases |

**Branch protection on `main`:**
- required status checks,
- required reviews (CODEOWNERS for newdesign),
- linear history or squash merges,
- no direct pushes.

---

## 3. Lint and Detekt with custom rules

### Android Lint
- `lint.xml` / `lint { }` block: severity overrides, `warningsAsErrors`, `abortOnError`.
- A **baseline** (`lint-baseline.xml`) for legacy issues, so new code is held to the standard
  while old issues are fixed gradually.
- Checks: accessibility (`ContentDescription`), security (`TrustAllX509TrustManager`, exported
  components), performance, i18n (`HardcodedText`, `MissingTranslation`), and **Compose lint
  checks** (ship with Compose: `ModifierParameter`, `UnrememberedMutableState`).

### Detekt
- Kotlin static analysis: complexity, naming, potential bugs, style. Add the
  **compose-rules** plugin (mrmans0n/compose-rules) for Compose-specific rules (modifier order,
  naming, `remember` misuse, `ViewModel` forwarding).
- **A custom rule enforcing your CLAUDE.md design rule:** no raw `Color(0x…)` outside theme files.

```kotlin
class NoRawColorOutsideTheme(config: Config) : Rule(config) {
    override val issue = Issue(javaClass.simpleName, Severity.Style,
        "Use MaterialTheme/MedicaTheme/ProTheme colors instead of raw Color(0x...)", Debt.FIVE_MINS)

    override fun visitCallExpression(expression: KtCallExpression) {
        super.visitCallExpression(expression)
        val isColorCall = expression.calleeExpression?.text == "Color"
        val hasHexArg = expression.valueArguments.firstOrNull()?.text?.startsWith("0x") == true
        val inThemeFile = expression.containingKtFile.virtualFilePath.contains("/ui/theme/")
        if (isColorCall && hasHexArg && !inThemeFile) {
            report(CodeSmell(issue, Entity.from(expression), "Raw color literal outside theme: ${expression.text}"))
        }
    }
}
// Packaged in a `detekt-rules` module with a RuleSetProvider; added via detektPlugins(project(":detekt-rules"))
```

(The Detekt 2.x API differs slightly from 1.x. Follow the docs for your version.) Similar custom
rules could enforce:
- no `sdp`/`ssp` usage,
- `UiStateWrapper` usage,
- no `Log.d` in main code (Phase 8).

---

## 4. Signing in CI safely and Play App Signing

### Play App Signing (use it)
- Google holds the **app signing key** (in their HSMs) and signs the APKs delivered to users.
- You sign uploads with an **upload key**. If the upload key leaks or is lost, Google can reset it.
  If an app signing key is lost without Play App Signing, you can **never update the app again**.
- Required for AABs (all new apps).

### Upload key in CI

```yaml
      - name: Decode keystore
        run: echo "${{ secrets.UPLOAD_KEYSTORE_BASE64 }}" | base64 -d > $RUNNER_TEMP/upload.jks
      - name: Build signed bundle
        env:
          SIGNING_STORE_FILE: ${{ runner.temp }}/upload.jks
          SIGNING_STORE_PASSWORD: ${{ secrets.UPLOAD_STORE_PASSWORD }}
          SIGNING_KEY_ALIAS: ${{ secrets.UPLOAD_KEY_ALIAS }}
          SIGNING_KEY_PASSWORD: ${{ secrets.UPLOAD_KEY_PASSWORD }}
        run: ./gradlew bundleProdRelease
```

```kotlin
android {
    signingConfigs {
        create("upload") {
            storeFile = System.getenv("SIGNING_STORE_FILE")?.let(::file)
            storePassword = System.getenv("SIGNING_STORE_PASSWORD")
            keyAlias = System.getenv("SIGNING_KEY_ALIAS")
            keyPassword = System.getenv("SIGNING_KEY_PASSWORD")
        }
    }
    buildTypes { release { signingConfig = signingConfigs.getByName("upload") } }
}
```

- Store secrets in a protected **environment** (`production`) that requires approval.
- Never echo secrets, and delete the decoded keystore at the end (ephemeral runners help).
- Keep an **offline backup** of the upload keystore and passwords in a password manager or vault.

---

## 5. Automated releases

### Gradle Play Publisher (GPP)

```kotlin
plugins { id("com.github.triplet.play") version "<latest>" }
play {
    serviceAccountCredentials.set(file(System.getenv("PLAY_SERVICE_ACCOUNT_JSON") ?: "none.json"))
    track.set("internal")
    defaultToAppBundles.set(true)
    releaseStatus.set(ReleaseStatus.COMPLETED)
}
// ./gradlew publishProdReleaseBundle      → uploads AAB + release notes (src/main/play/release-notes/en-US/default.txt)
// ./gradlew promoteArtifact --from-track internal --promote-track beta
```

### fastlane (Ruby; cross-platform, popular with iOS teams too)

```ruby
lane :internal do
  gradle(task: "bundle", flavor: "prod", build_type: "Release")
  upload_to_play_store(track: "internal", aab: lane_context[SharedValues::GRADLE_AAB_OUTPUT_PATH])
end
```

### Release workflow on tag push

```yaml
# .github/workflows/release.yml
on:
  push:
    tags: ["v*.*.*"]
jobs:
  release:
    runs-on: ubuntu-latest
    environment: production                       # requires approval
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with: { distribution: temurin, java-version: 17 }
      - uses: gradle/actions/setup-gradle@v4
      - run: echo "${{ secrets.UPLOAD_KEYSTORE_BASE64 }}" | base64 -d > $RUNNER_TEMP/upload.jks
      - run: echo '${{ secrets.PLAY_SERVICE_ACCOUNT_JSON }}' > $RUNNER_TEMP/play.json
      - name: Publish to internal track
        env:
          SIGNING_STORE_FILE: ${{ runner.temp }}/upload.jks
          SIGNING_STORE_PASSWORD: ${{ secrets.UPLOAD_STORE_PASSWORD }}
          SIGNING_KEY_ALIAS: ${{ secrets.UPLOAD_KEY_ALIAS }}
          SIGNING_KEY_PASSWORD: ${{ secrets.UPLOAD_KEY_PASSWORD }}
          PLAY_SERVICE_ACCOUNT_JSON: ${{ runner.temp }}/play.json
          VERSION_NAME: ${{ github.ref_name }}
        run: ./gradlew publishProdReleaseBundle
      - name: Upload mapping file as artifact
        uses: actions/upload-artifact@v4
        with: { name: mapping, path: app/build/outputs/mapping/prodRelease/mapping.txt }
```

### Play tracks
**Internal** (up to 100 testers, available in minutes) → **Closed** (alpha/beta groups) →
**Open** (public beta) → **Production** (with **staged rollout** percentages, file 03).

Note that newer personal developer accounts must run a **closed test with at least 12 testers for
14 days** before production access (a Play policy since late 2023, which may change).

### Versioning in CI
- `versionCode` must increase monotonically. Derive it from the CI run number, from git
  (`git rev-list --count HEAD`), or from semantic versions (`major*10000 + minor*100 + patch`).
- `versionName` comes from the git tag (`v3.2.1`).

---

## 6. Branching strategies

| Strategy | How | Pros | Cons | Fits |
|---|---|---|---|---|
| **Trunk-based development** | short-lived branches (< 1–2 days) merged to `main` often. Incomplete features hidden behind **feature flags** | small PRs, fewer conflicts, always-releasable main | needs feature flags and good CI | most modern mobile teams |
| **GitHub flow** | feature branches → PR → main. Release from main | simple | similar to trunk-based, with longer branches | small teams |
| **Git flow** | `develop`, `feature/*`, `release/*`, `hotfix/*`, `main` | explicit release stabilization | long-lived branches, merge hell, slow | legacy, rarely recommended now |
| **Release trains** | cut a release branch on a fixed schedule (for example every 2 weeks). Whatever is merged ships | predictable cadence, stabilization period | needs flags for unfinished work | larger mobile teams (Uber, Spotify-style) |

Mobile-specific reality: you can't instantly roll back a release (users must update), so
**stabilization**, **staged rollouts**, **feature flags** and **hotfix branches** from release tags
matter more than on the web.

Your repos currently use feature branches (`feature/accessibility`) + PRs to `main`, which is close
to GitHub flow. Adding release tags and flags would move you toward trunk-based development with
release trains.

---

## 7. Dependency updates: Renovate / Dependabot

```yaml
# .github/dependabot.yml
version: 2
updates:
  - package-ecosystem: gradle
    directory: "/"
    schedule: { interval: weekly }
    groups:
      compose: { patterns: ["androidx.compose*"] }
      kotlin: { patterns: ["org.jetbrains.kotlin*", "com.google.devtools.ksp*"] }
    open-pull-requests-limit: 10
  - package-ecosystem: github-actions
    directory: "/"
    schedule: { interval: monthly }
```

- **Renovate** is more configurable: version catalog support, grouping, automerge for patch
  updates with passing CI, a dependency dashboard issue, and scheduling.
- **Grouping** related updates (Kotlin + KSP + Compose compiler) avoids incompatible
  half-upgrades.
- **Automerge** only for low-risk updates with good test coverage.
- Keep dependencies fresh **continuously**. Upgrading 40 libraries after two years is a project of
  its own. Play also requires a recent **targetSdk** each year (for example, API 35 required for
  updates since August 2025, and newer levels in later years).

---

## Pitfalls

1. Slow PR pipelines (30+ min) that people bypass.
2. No Gradle caching in CI.
3. Flaky tests blocking merges (quarantine them, Phase 6).
4. Keystores or passwords in the repo or logs.
5. No Play App Signing (risk of losing the signing key forever).
6. Manual, undocumented release steps.
7. Long-lived branches and merge hell.
8. Dependabot PR floods without grouping, ignored for months.
9. Release builds (R8) never built in CI until release day.

---

## Interview questions

1. What should run on every PR vs nightly vs before release?
2. How do you speed up Android CI?
3. How do you run instrumented tests in CI?
4. How do you handle signing keys in CI? What is Play App Signing?
5. How would you automate a release to the Play internal track?
6. Trunk-based development vs git flow? Why do feature flags matter?
7. How do you keep dependencies up to date safely?
8. How would you enforce a team rule (like no raw colors) automatically?

---

## Exercises

1. **MedicaLab pipeline.** Build a GitHub Actions pipeline for MedicaLab: ktlint, Lint, Detekt,
   unit tests, screenshot tests, assemble, and artifact upload. Get PR time under 10 minutes.
2. **Custom Detekt rule.** Implement a Detekt rule banning `Color(0x…)` outside `ui/theme`, with
   tests. Run it on Pro.
3. **Release automation.** Automate an internal-track release on tag push (GPP or fastlane) with
   secrets in a protected environment.
4. **Dependabot/Renovate.** Configure grouped weekly updates for both apps and newdesign.
5. **newdesign CI.** Add `apiCheck` + Paparazzi verification + publishing to GitHub Packages on
   tag for newdesign.

---

## Resources (with what you'll learn there)

### Official documentation
- **GitHub Actions documentation**: https://docs.github.com/en/actions
  - Workflows, events, jobs, matrices, caching, secrets, environments, and reusable workflows.
- **setup-gradle action**: https://github.com/gradle/actions/blob/main/docs/setup-gradle.md
  - Gradle caching in GitHub Actions, build scan integration, and dependency graph submission.
- **Android: Continuous integration**: https://developer.android.com/training/testing/continuous-integration
  - Recommended CI setup, test types per stage, and emulator options.
- **Gradle Managed Devices in CI**: https://developer.android.com/studio/test/gradle-managed-devices
  - Running GMDs headless, ATD images, and sharding.
- **Play App Signing**: https://support.google.com/googleplay/android-developer/answer/9842756
  - App signing vs upload keys, key upgrades, and resetting a lost upload key.
- **Sign your app**: https://developer.android.com/studio/publish/app-signing
  - Keystores, signing configs, and Play App Signing setup.
- **Google Play Developer API (publishing)**: https://developers.google.com/android-publisher
  - Edits, tracks, and staged rollouts via API (what GPP and fastlane use).
- **Gradle Play Publisher**: https://github.com/Triple-T/gradle-play-publisher
  - Setup, service accounts, tracks, release notes, and promoting artifacts.
- **fastlane for Android**: https://docs.fastlane.tools/getting-started/android/setup/
  - Lanes, supply (Play uploads), and screenshots.
- **Detekt**: https://detekt.dev/
  - Configuration, baselines, and writing custom rules (the extensions guide).
- **Compose Rules (for Detekt/ktlint)**: https://mrmans0n.github.io/compose-rules/
  - Compose-specific static analysis rules and their rationale.
- **Android Lint**: https://developer.android.com/studio/write/lint
  - Configuration, baselines, and writing custom lint checks.
- **Dependabot**: https://docs.github.com/en/code-security/dependabot and **Renovate**: https://docs.renovatebot.com/
  - Configuration, grouping, schedules, and automerge.
- **Target API level requirements**: https://developer.android.com/google/play/requirements/target-sdk
  - The yearly targetSdk deadlines for new apps and updates.

### Articles and books (search by exact title)
- **"Trunk Based Development"**: https://trunkbaseddevelopment.com/
  - The definitive site on trunk-based development, release branches, and feature flags.
- **"A successful Git branching model" (git flow)**, Vincent Driessen, with his 2020 note
  recommending simpler workflows for continuously delivered software
  - The original git flow, and its author's own caveat.
- **"How Uber/Spotify/Airbnb ship mobile releases"**, engineering blog posts on release trains
  - Real release train processes, stabilization, and on-call for mobile.
- **Accelerate** (Forsgren, Humble, Kim)
  - The research linking CI/CD practices (trunk-based development, small batches, automation) to
    software delivery performance. DORA metrics.
- **"Android CI with GitHub Actions: a complete guide"**, *ProAndroidDev* (Medium)
  - End-to-end setups with caching, emulators and Play publishing.

---

## Checklist

- [ ] I built a fast PR pipeline with caching
- [ ] I wrote a custom Detekt rule for a team convention
- [ ] Releases to the internal track are automated and secrets are safe
- [ ] I can compare branching strategies for mobile
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
