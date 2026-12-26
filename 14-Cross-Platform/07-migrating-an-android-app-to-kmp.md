# Migrating an Existing Android App to KMP (and Other Targets)

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01, 02, 05 and 06, Phase 4 files 04 (clean architecture) and 06 (modularization), Phase 15 file 03 (technical writing)

## Why it matters

Most teams don't start KMP from scratch. They have an **existing Android app** (like MedicaProf /
Pro) and an iOS app (or a plan for one), and they want to share code **without stopping feature
work**. The technical part is learnable (files 01, 05, 06). The hard parts are:
- choosing **what** to share first,
- making Android code "KMP-ready" step by step,
- integrating with an iOS team that didn't ask for Kotlin,
- and proving that it was worth it.

This is a classic senior/staff task: a multi-month technical initiative across teams (Phase 15 file
06). This file gives you a playbook, plus a short tour of the other KMP targets (desktop, web,
server, Swift export).

---

## 1. Decide what to share (and what not to)

| Layer | Share? | Notes |
|---|---|---|
| Models, validation, business rules (booking rules, pricing, **phone number validation**, permissions) | **yes, first** | pure Kotlin, high value, easy to test; behavior differences between apps disappear |
| Networking (API client, DTOs, auth refresh) | **yes** | one place for API changes and error mapping |
| Data and caching (database, repositories, sync) | **yes, second** | Room KMP makes this easier for Room apps |
| ViewModels / presentation logic | **often** | with shared ViewModels and SKIE; depends on the iOS team's preference |
| UI | **optional** | Compose Multiplatform for shared screens (file 02), or native SwiftUI on iOS |
| Platform features (camera, BLE, Health Connect/HealthKit, payments SDKs, push) | **no** (interfaces only) | `expect`/`actual` or interfaces with native implementations |

**Approaches:**
- **Shared logic, native UI:** the safest start, and the iOS team keeps SwiftUI.
- **Shared logic + shared UI (CMP)** for some or all screens: more sharing, more change for the iOS
  side. It works well for internal tools, forms and settings screens.
- **Strangler approach:** share one feature at a time, inside the existing apps. Never "rewrite
  everything in KMP".

---

## 2. Step 0: assess the Android codebase

Make an inventory of what blocks sharing in the candidate modules:

| Android-only dependency | KMP replacement | Effort |
|---|---|---|
| `java.time`, `java.util.Date` | kotlinx-datetime / `kotlin.time` | medium (lots of call sites) |
| Retrofit + OkHttp | Ktor client (or keep Retrofit behind an interface on Android at first) | medium |
| Gson / Moshi | kotlinx-serialization | medium (DTO annotations, custom adapters) |
| Room | **Room KMP** | low to medium (suspend/Flow DAOs, builder per platform) |
| SharedPreferences / DataStore | DataStore KMP | low |
| Hilt / Dagger in domain/data code | constructor injection in shared code; Koin/kotlin-inject/Metro, or Hilt only at the Android edge | medium |
| Timber | Kermit / Napier | low |
| LiveData, RxJava | `Flow` / coroutines | medium to high |
| `Context`, `Resources`, `R.string` in domain/data | interfaces; strings in UI layers or Compose Multiplatform resources | medium |
| `java.util.UUID`, `BigDecimal`, regex flags, `String.format` | `kotlin.uuid.Uuid`, a decimal library or integer minor units, Kotlin regex, platform formatters | low to medium |

Tools: search imports (`grep -r "import android\.\|import java\." core/ feature/*/domain`) and
dependency graphs. Turn the list into a **migration backlog** with estimates (Phase 15 file 05).

---

## 3. The step-by-step playbook

**Phase A: get KMP-ready while still Android-only** (no iOS yet, no risk to users)
1. **Clean architecture boundaries** (Phase 4 file 04): domain and data modules shouldn't know about
   Android UI. Move `Context` usage behind interfaces.
2. **Replace Android-only libraries** in candidate modules one by one (the table above), with normal
   tests and releases. Each step ships to Android users and is valuable even without KMP
   (kotlinx-serialization and Ktor are good choices on Android too).
3. **Convert modules to the KMP plugin with only the Android target.** Move code from `src/main` to
   `src/commonMain` (and `androidMain` for leftovers). The app works exactly as before, but the
   compiler now **enforces** that `commonMain` is platform-free.

**Phase B: add iOS for one feature** (a pilot)

4. Add iOS targets and an **umbrella framework module** (file 06). Integrate it into the iOS app
   (SPM/XCFramework or direct integration) behind a feature flag.
5. **Pick a pilot feature** with clear value and low risk. For MedicaProf, good candidates are:
   - **phone number validation and error mapping** (the same rules and error messages on both apps:
     exactly the kind of logic that drifts between platforms),
   - the **booking rules / slot availability** calculations,
   - the **API client + auth refresh**.
6. The iOS team calls the shared code through a **Swift-friendly API** (SKIE, sealed results, no raw
   generics, file 05). Their UI stays native.
7. **Measure** (section 6) and hold a retro with both teams.

**Phase C: expand**

8. Share the data layer (repositories, Room KMP, sync) feature by feature.
9. Optionally share ViewModels, and later some screens with Compose Multiplatform.
10. Remove the duplicated iOS implementations as each shared feature becomes stable.

---

## 4. Working with the iOS team (the deciding factor)

KMP projects usually fail for **people** reasons, not technical ones.

- **Involve iOS engineers from day one.** They review the shared API from the Swift side and decide
  how it looks in Swift. They should **co-own** the shared code, not just consume it.
- **Address their real concerns:**
  - "Debugging Kotlin is painful" → set up the IDE and Xcode tooling (file 06), and teach them.
  - "Builds will be slow" → measure and optimize, and provide prebuilt frameworks for iOS-only work
    (SPM package releases).
  - "Our hiring and career growth" → Kotlin skills are a plus. The UI stays SwiftUI (unless you all
    agree on CMP).
  - "Who fixes iOS bugs in shared code?" → shared ownership, an on-call rotation, and iOS tests in CI.
- **Repository strategy:**
  - **Monorepo** (Android, iOS and shared together): atomic changes, simplest for small teams.
  - **Separate shared repository** published as an SPM package / XCFramework with versions: clearer
    boundaries, but slower iteration and version coordination.
  - Many teams start with a monorepo.
- **API review in PRs:** every change to the public shared API shows the generated Swift API diff.
- **Write it down:** a one-page RFC or ADR (Phase 13 file 03) with goals, non-goals, the pilot,
  success metrics and exit criteria ("if after 3 months the pilot fails metrics X and Y, we stop").

---

## 5. Risks and how to handle them

| Risk | Mitigation |
|---|---|
| Build times hurt iOS developers | prebuilt frameworks, build optimizations, caching (file 06) |
| iOS crashes from Kotlin exceptions | sealed results, `@Throws`, CrashKiOS (file 05) |
| App size | measure the release framework; usually a few MB |
| A library you need isn't multiplatform | keep that part platform-specific behind an interface |
| Kotlin and Xcode upgrades break things | pin versions, upgrade on a schedule, CI on both platforms |
| Team turnover / knowledge silo | pair Android and iOS engineers; docs; shared on-call |
| "Lowest common denominator" UX | share logic, keep native UI where platform feel matters |

---

## 6. Measuring success

- **Share ratio:** % of logic lines in shared modules (data and domain), per feature. Don't chase
  100%.
- **Delivery:** time from "feature ready on Android" to "ready on iOS" (it should shrink a lot), and
  cycle time (Phase 15 file 05, DORA).
- **Quality:** bugs that appear on only one platform (they should drop), crash-free rate on iOS
  (it must not drop).
- **Developer experience:** build times, and a short survey of both teams every quarter.
- **Cost:** CI minutes (macOS), time spent on tooling.

Real companies have reported results with KMP (JetBrains collects case studies from companies such as
Netflix, McDonald's, Cash App, Philips and Google Workspace). Read them for patterns, but measure
your own.

---

## 7. Beyond Android and iOS: other targets

### Server (JVM): share models and validation with your Ktor backend
- Add a `jvm()` target and use the **same DTOs and validation rules** in the Ktor server (Phase 11
  file 02). For example, phone validation and booking rules run identically in the app (fast
  feedback) and on the server (the source of truth).
- Keep server-only dependencies out of the shared modules. Share only models, serialization and pure
  rules.

### Desktop (Compose for Desktop)
- Compose Multiplatform runs on **Windows, macOS and Linux** (the JVM target). It's a good fit for a
  **clinic reception desktop app** (check-in, queue management) reusing the shared data layer and
  even screens.
- Packaging: native installers (MSI, DMG, DEB) with the Compose Gradle plugin. Plan for auto-updates
  and code signing on each OS.

### Web (Kotlin/Wasm and Kotlin/JS)
- **Compose Multiplatform for Web** runs on **Kotlin/Wasm** (WebAssembly) in modern browsers. It was
  in beta and maturing quickly, so check its status. It suits internal tools and dashboards (for
  example a clinic admin panel) that reuse shared logic.
- **Kotlin/JS** can export shared logic to a TypeScript/React web app (`@JsExport`), for teams with
  an existing web frontend.
- Trade-offs: bundle size, SEO (Compose web renders to a canvas), accessibility and browser support.
  For public, content-heavy websites, a normal web stack is usually better.

### Swift export (newer)
- Kotlin/Native traditionally exports to Swift **through Objective-C headers**, which loses some
  Kotlin features (generics, sealed classes, default arguments). That's why SKIE exists.
- **Swift export** generates Swift APIs directly from Kotlin. It reached **Beta in
  Kotlin 2.5** (December 2026). It may reduce the need for SKIE in the future.

---

## Pitfalls

- A big-bang rewrite instead of feature-by-feature migration.
- Starting with UI sharing before the logic is shared and trusted.
- Ignoring the iOS team's input and ownership.
- Converting modules to KMP while they still depend on `java.time`, Gson or `Context` (it won't
  compile, and teams give up).
- A pilot feature that's too risky (payments) or too trivial to prove anything.
- No success metrics or exit criteria.
- Sharing server-only code with mobile, or mobile-only code with the server.
- Choosing Compose for Web for a public, SEO-sensitive website.

---

## Interview questions

1. How would you introduce KMP into an existing Android + iOS product?
2. What should be shared first, and what should stay native?
3. What makes Android code not KMP-ready, and how do you fix it gradually?
4. How do you get the iOS team on board?
5. Monorepo vs a separate shared repository: trade-offs?
6. How do you measure whether a KMP migration is working?
7. What can you share between a mobile app and a Ktor backend?
8. When would you use Compose for Desktop or Kotlin/Wasm?

---

## Exercises

1. **Assessment.** Run the import search on MedicaProf / Pro's core and domain modules. Fill in the
   table in section 2 with real counts and estimates.
2. **Android-only KMP module.** Convert one pure module (models + validation) to the KMP plugin with
   only the Android target. Move the code to `commonMain`, and fix everything the compiler rejects.
3. **Pilot.** Share the phone number validation rules and error mapping, with `commonTest` tests
   covering every error case (EN/AR/FR messages resolved in the UI layer). Call them from a small
   SwiftUI screen.
4. **RFC.** Write a 2-page KMP adoption RFC for MedicaProf: goals, non-goals, the pilot, repository
   strategy, team ownership, metrics, risks and exit criteria. Get feedback from an iOS developer.
5. **Server sharing.** Add a `jvm()` target and use the same validation in your Ktor server's
   request validation. Write one test that proves the app and server reject the same invalid input.
6. **Desktop (optional).** Build a tiny Compose Desktop "reception queue" window that reuses the
   shared repository.

---

## Resources (with what you'll learn there)

### Official documentation
- **Make your Android application work on iOS (tutorial)**: https://kotlinlang.org/docs/multiplatform/multiplatform-integrate-in-existing-app.html
  - JetBrains' step-by-step migration of an existing Android app's logic to KMP and an iOS app.
- **Kotlin Multiplatform: Introduce KMP to your team / adoption guide**: https://kotlinlang.org/docs/multiplatform/multiplatform-introduce-your-team.html
  - Arguments, concerns and steps for introducing KMP to teams.
- **Android: Kotlin Multiplatform overview and migration guidance**: https://developer.android.com/kotlin/multiplatform
  - Google's guidance, the Jetpack libraries with KMP support, and migration tips.
- **Kotlin Multiplatform case studies**: https://kotlinlang.org/case-studies/?type=multiplatform
  - How companies adopted KMP, what they shared, and what they learned.
- **Compose Multiplatform: desktop and web**: https://www.jetbrains.com/compose-multiplatform/ and https://kotlinlang.org/docs/wasm-overview.html
  - Desktop packaging, the Kotlin/Wasm target and its current status.
- **Kotlin/JS: Export to JavaScript (@JsExport)**: https://kotlinlang.org/docs/js-to-kotlin-interop.html
  - Sharing logic with TypeScript web apps.
- **Swift export**: https://kotlinlang.org/docs/native-swift-export.html
  - The direct Kotlin → Swift export and its current limits.

### Articles and talks (search by exact title)
- **"How to convince your iOS team to use Kotlin Multiplatform"** (Touchlab blog and talks)
  - Practical advice on iOS concerns, ownership and tooling.
- **"Kotlin Multiplatform at Netflix"** / **"Cash App and Kotlin Multiplatform"** (company engineering blogs and KotlinConf talks)
  - Real adoption stories, including what didn't work.
- **"Google Docs on iOS with Kotlin Multiplatform"** (Google Workspace / Android Developers announcements)
  - Google's own large-scale use of KMP on iOS.
- **"The Strangler Fig Application"** (Martin Fowler)
  - The incremental replacement pattern behind feature-by-feature migration.
- **"Kotlin Multiplatform by Tutorials"** (Kodeco, book)
  - A full guide from setup to shared data layers and testing.

---

## Checklist

- [ ] I can decide what to share and choose shared-logic vs shared-UI approaches
- [ ] I can assess an Android codebase for KMP readiness and plan the migration backlog
- [ ] I know the Android-only-KMP-module step and the pilot strategy
- [ ] I can lead the iOS collaboration: ownership, API review, repository strategy, RFC
- [ ] I measure success with clear metrics and exit criteria
- [ ] I know when server, desktop, web and Swift export targets make sense

## My notes

_Write your 5-line summary here after finishing the file._
