# Supply Chain and Build Security

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** file 01 (OWASP M2), Phase 9 files 01 (Gradle), 02 (CI/CD) and 04 (Git)

## Why it matters

Your app isn't only your code. A typical Android app has **hundreds of dependencies**: libraries,
Gradle plugins, SDKs with native code. Plus the Gradle wrapper, CI actions, build machines and
signing keys. If any of them is compromised, the attacker's code ships to every user, **signed
with your key**.

This has happened many times:
- Malicious or data-harvesting SDKs were found inside many Play apps. Researchers reported cases
  like the **"Goldoson"** library and the **"SpinOk"** SDK in 2023.
- Open-source packages were hijacked or backdoored, such as `event-stream` on npm and the **xz
  utils** backdoor in 2024.
- "Dependency confusion" attacks tricked build systems into pulling a public package instead of an
  internal one.
- Stolen signing keys and CI secrets allowed malicious updates.

OWASP lists **"Inadequate Supply Chain Security"** as **M2** in the Mobile Top 10. For a medical
app, a malicious analytics SDK leaking patient data is a breach that you're responsible for.

---

## 1. Know what you ship: inventory and SBOM

- **Dependency tree:** `./gradlew :app:dependencies --configuration releaseRuntimeClasspath`. Look
  for transitive surprises.
- **SBOM (Software Bill of Materials):** a machine-readable list of every component and version.
  Generate it in CI with the **CycloneDX Gradle plugin** (`./gradlew cyclonedxBom`). Store it with
  each release, so you can answer "are we affected by CVE-X?" in minutes.
- **Native libraries:** list every `.so` and which dependency brings it (Phase 18 file 07).
- **Permissions and components added by libraries:** check the merged manifest. Remove what you
  don't need:

```xml
<uses-permission android:name="android.permission.READ_PHONE_STATE" tools:node="remove"/>
```

- **Google Play SDK Index:** a public index of popular SDKs with their versions, data-safety info,
  and **warnings** (outdated, insecure, or policy-violating versions). Play Console and Android
  Studio Lint show warnings when your app uses a flagged SDK version.

---

## 2. Choosing and reviewing dependencies

**Before adding a library or SDK, ask:**
1. Is it **maintained**? (recent releases, issues answered, more than one maintainer)
2. Who publishes it? Is it the official group id? (Watch for **typosquatting**: `com.squareup.okhttp3`
   vs a look-alike.)
3. What **permissions, data collection and network calls** does it add? Does its Data safety
   information match your privacy policy?
4. Does it bring **native code** (16 KB alignment, memory safety)?
5. Its **license** (GPL in an app can be a legal problem)?
6. Can we do this with the platform or an existing dependency instead?

**Medical-app rule:** analytics, ads, attribution and "growth" SDKs must be reviewed by security and
privacy before they're added (data flows, PHI risk, consent). Many SDKs collect much more than you
think, and you're responsible for it under the law and the Data safety form.

---

## 3. Verify what Gradle downloads

### Dependency verification (checksums and signatures)

```bash
./gradlew --write-verification-metadata sha256,pgp help
# creates gradle/verification-metadata.xml with checksums (and PGP keys) for every artifact
```

- From then on, Gradle **fails the build** if a downloaded artifact doesn't match the recorded
  checksum. That catches tampered artifacts and compromised mirrors.
- When updating a dependency, regenerate the metadata and **review the diff** in the PR (new
  artifacts, new keys).
- It adds some maintenance work. Renovate can update the file, and it's worth it for an app that
  handles health data.

### Repository content filtering (stops dependency confusion)

```kotlin
// settings.gradle.kts
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google {
            content { includeGroupByRegex("androidx.*"); includeGroupByRegex("com\\.google.*"); includeGroup("com.android.tools") }
        }
        mavenCentral()
        exclusiveContent {                               // internal artifacts ONLY from your private repo
            forRepository { maven("https://maven.internal.medicaprof.com") }
            filter { includeGroupByRegex("com\\.medicaprof.*") }
        }
    }
}
```

- `exclusiveContent` makes sure `com.medicaprof.*` can **never** be resolved from a public
  repository, even if someone publishes a package with that name there.
- Avoid adding random repositories (`jitpack.io`, personal Maven repos) for a single library. If
  you must, restrict them to that group with `content { }`.

### Versions and locking
- **Version catalogs** (`libs.versions.toml`) in one place, updated by **Renovate** or **Dependabot**
  with small PRs and CI checks.
- Don't use dynamic versions (`1.+`, `latest.release`). Use **dependency locking**
  (`dependencyLocking { lockAllConfigurations() }`) if you need fully reproducible resolution.
- **Gradle wrapper:** commit `gradle-wrapper.properties` with `distributionSha256Sum`, and validate
  the wrapper JAR in CI (the `gradle/actions/wrapper-validation` action). A tampered wrapper JAR runs
  code on every developer machine and CI runner.

---

## 4. Vulnerability scanning

- **OSV-Scanner**, **OWASP Dependency-Check**, Snyk, or GitHub Dependabot alerts check your
  dependencies (or SBOM) against known CVEs.
- Run them in CI on every PR and nightly (new CVEs appear for old versions).
- **Triage:** a CVE in a server-only part of a library may not affect the app. Record the decision
  ("not exploitable because…") with a review date.
- **Patch SLAs:** for example, critical and reachable: fix in 7 days; high: 30 days.

---

## 5. Gradle plugins and build logic are code too

- Gradle plugins and build scripts run **with full access** to the developer's machine and CI
  secrets. Review new plugins as strictly as libraries.
- Prefer well-known plugins. Pin their versions. Keep build logic in **convention plugins** (Phase 9
  file 01) that are reviewed like app code.
- **CODEOWNERS** for `build.gradle.kts`, `settings.gradle.kts`, `gradle/`, `libs.versions.toml`,
  CI workflows and signing config: changes need a senior reviewer.

---

## 6. CI/CD security

**GitHub Actions example practices:**

```yaml
permissions:
  contents: read            # least privilege by default for GITHUB_TOKEN

jobs:
  release:
    runs-on: ubuntu-latest
    environment: production  # requires approval; secrets scoped to this environment
    permissions:
      contents: read
      id-token: write        # OIDC for cloud auth (no long-lived keys)
    steps:
      - uses: actions/checkout@<full-commit-sha>        # pin third-party actions by SHA, not by tag
      - uses: gradle/actions/wrapper-validation@<sha>
      - uses: google-github-actions/auth@<sha>
        with:
          workload_identity_provider: ${{ vars.WIF_PROVIDER }}
          service_account: play-publisher@medica.iam.gserviceaccount.com
      - run: ./gradlew bundleRelease publishReleaseBundle
```

- **Pin actions by commit SHA.** Tags can be moved to malicious code (this happened with a popular
  action in 2025).
- **Least-privilege tokens**, and secrets available only to protected branches or environments with
  required reviewers.
- **OIDC / Workload Identity Federation** instead of long-lived JSON keys for cloud and Play
  publishing service accounts, where supported.
- **Don't run untrusted code with secrets:** be careful with `pull_request_target` and workflows
  triggered by forks. PRs from forks must not get release secrets.
- **Secret scanning and push protection** on the repository (Phase 9 file 04).
- **Self-hosted runners:** never for public repositories. Use ephemeral runners.
- **Branch protection:** required reviews and checks on `main` and release branches.

---

## 7. Signing keys

- **Play App Signing** (required for new apps): Google holds the **app signing key**. You sign uploads
  with an **upload key**. If the upload key is lost or stolen, Google can **reset** it. That's much
  safer than holding the only signing key yourself.
- **Protect the upload key:**
  - store it in a secret manager or a CI secret, never in git,
  - restrict who can access it,
  - keep an encrypted offline backup.
- **APK Signature Scheme v3** supports **key rotation** (proof-of-rotation). Play App Signing can
  also upgrade the app signing key for new installs. Plan it before an emergency.
- **Code transparency for app bundles** (bundletool): you can add a code transparency file signed
  with **your own** key, so users and auditors can verify that the code Google distributes matches
  what you built.
- **Monitor:** watch for unexpected releases in Play Console (enable alerts), and restrict Play
  Console roles (least privilege, 2-step verification for all users).

---

## 8. Build integrity: provenance and reproducibility

- **SLSA** (Supply-chain Levels for Software Artifacts) is a framework of levels: builds on a hosted
  platform, signed **provenance** (who built what, from which commit), and hardened builds.
- **Build provenance attestations** (for example GitHub artifact attestations, or Sigstore) for
  your AAB/APK and server images: proof that the artifact came from your CI and a specific commit.
- **Reproducible builds:** the same commit produces the same output. Android builds aren't fully
  reproducible by default, but deterministic settings (fixed timestamps, no machine-specific data)
  help with verification and caching.
- **Server images** (Phase 12): minimal base images, image scanning (Trivy, Grype), image signing
  (cosign), and pinned base image digests.

---

## 9. When a dependency is compromised: the playbook

1. **Identify** exposure from the SBOMs: which app versions include the bad version?
2. **Contain:**
   - remove or pin the dependency,
   - turn off the affected feature with a remote flag (Phase 16 file 04),
   - block affected versions on the server if they leak data.
3. **Rotate** anything the compromised code could reach: API keys, tokens (force re-login), CI
   secrets.
4. **Ship a fixed release** and force-update affected versions (Phase 17 file 06).
5. **Assess data exposure** and notify if required (file 09, incident response).
6. **Postmortem:** how did it get in, and which control would have stopped it?

---

## Pitfalls

- Adding SDKs without a privacy and security review.
- No SBOM, so "are we affected?" takes days.
- Random extra Maven repositories without content filtering; internal group ids resolvable from
  public repositories.
- Dynamic dependency versions.
- Unvalidated Gradle wrapper JARs.
- CI actions pinned by tag; broad `GITHUB_TOKEN` permissions; release secrets available to fork PRs.
- Long-lived cloud JSON keys in CI secrets.
- The upload key in the repository, or on one developer's laptop only.
- Ignoring Play SDK Index warnings.

---

## Interview questions

1. What is a software supply chain attack? Give two real examples.
2. How does Gradle dependency verification work?
3. What is dependency confusion, and how does `exclusiveContent` prevent it?
4. What is an SBOM, and why is it useful during an incident?
5. How do you evaluate a new third-party SDK for a medical app?
6. How do you secure a GitHub Actions release pipeline?
7. What does Play App Signing protect against? What happens if your upload key leaks?
8. What is SLSA provenance?

---

## Exercises

1. **Inventory.** Generate a CycloneDX SBOM for Pro. List the top 10 SDKs by risk (data access,
   native code, network), with their maintainers and last release dates.
2. **Verification.** Enable Gradle dependency verification, and add repository content filtering
   with `exclusiveContent` for your internal groups.
3. **Scanning.** Add OSV-Scanner (or Dependency-Check) to CI with a triage file for accepted
   findings.
4. **CI hardening.** Pin all actions by SHA, set `permissions: contents: read` at the top level,
   add wrapper validation, and move release secrets to a protected environment.
5. **Signing review.** Document where the upload key lives, who can access it, how it's backed up,
   and the reset procedure. Turn on 2-step verification for all Play Console users.
6. **SDK review template.** Write a one-page template for reviewing new SDKs (the 6 questions in
   section 2, plus the Data safety impact), and use it for the next SDK request.

---

## Resources (with what you'll learn there)

### Official documentation
- **Gradle: Verifying dependencies**: https://docs.gradle.org/current/userguide/dependency_verification.html
  - Checksums, PGP signatures, bootstrapping and updating `verification-metadata.xml`.
- **Gradle: Declaring repositories / repository content filtering**: https://docs.gradle.org/current/userguide/declaring_repositories.html
  - `content { }` and `exclusiveContent` to control where artifacts come from.
- **Gradle: Dependency locking**: https://docs.gradle.org/current/userguide/dependency_locking.html
  - Reproducible dependency resolution.
- **Gradle wrapper validation**: https://github.com/gradle/actions/blob/main/docs/wrapper-validation.md
  - Detecting tampered wrapper JARs in CI.
- **Google Play SDK Index**: https://play.google.com/sdks
  - SDK versions, data-safety information and outdated/insecure version labels.
- **Use Play App Signing**: https://support.google.com/googleplay/android-developer/answer/9842756
  - App signing vs upload keys, resetting a lost upload key, and key upgrades.
- **APK Signature Scheme v3 (key rotation)**: https://source.android.com/docs/security/features/apksigning/v3
  - How key rotation with proof-of-rotation works.
- **Code transparency for app bundles**: https://developer.android.com/guide/app-bundle/code-transparency
  - Signing the code you build so its integrity can be verified after Play distribution.
- **GitHub: Security hardening for GitHub Actions**: https://docs.github.com/en/actions/security-for-github-actions/security-guides/security-hardening-for-github-actions
  - Pinning actions, token permissions, secrets, fork PRs and OIDC.
- **SLSA framework**: https://slsa.dev/
  - Levels, provenance, and threats across the build pipeline.
- **CycloneDX Gradle plugin**: https://github.com/CycloneDX/cyclonedx-gradle-plugin and **OSV-Scanner**: https://google.github.io/osv-scanner/
  - Generating SBOMs and scanning them for known vulnerabilities.

### Articles and research (search by exact title)
- **"Goldoson: Privacy-invasive and Clicker Android Adware found in popular apps"** (McAfee Labs, 2023)
  - A real case of a third-party library collecting data in many Play apps without the developers'
    full knowledge.
- **"SpinOk: spyware module in Android apps"** (Dr.Web research, 2023)
  - An SDK found to collect files and clipboard data across apps with hundreds of millions of installs.
- **"Dependency Confusion: How I Hacked Into Apple, Microsoft and Dozens of Other Companies"** (Alex Birsan)
  - The original dependency confusion research.
- **"The xz utils backdoor (CVE-2024-3094)"** (analyses from Openwall, Red Hat, and others)
  - How a long-term social-engineering attack backdoored a core open-source library.
- **"OWASP Mobile Top 10 2024: M2 Inadequate Supply Chain Security"**: https://owasp.org/www-project-mobile-top-10/
  - The mobile-specific supply chain risks and prevention.
- **"Securing your GitHub Actions workflows"** (GitHub Security Lab blog series "Keeping your GitHub Actions and workflows secure")
  - Real attacks on CI workflows (pwn requests, script injection) and how to avoid them.

---

## Checklist

- [ ] I have an SBOM per release and an inventory of SDKs and native libraries
- [ ] New SDKs go through a security and privacy review
- [ ] Gradle verifies dependencies and filters repositories; the wrapper is validated
- [ ] CVE scanning runs in CI with triage and SLAs
- [ ] My CI uses pinned actions, least privilege, protected environments and OIDC
- [ ] The upload key is protected, backed up, and Play App Signing is on

## My notes

_Write your 5-line summary here after finishing the file._
