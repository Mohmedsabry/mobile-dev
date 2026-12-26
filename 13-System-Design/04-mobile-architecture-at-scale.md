# Mobile Architecture at Scale: Server-Driven UI, BFF, API Gateways, Super Apps and Multi-App Platforms

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 01–03 of this phase, Phase 4 files 06, 09 and 10, Phase 9 file 03 (feature flags)

## Why it matters

A small app talks to one API and ships every two weeks. Large mobile products face harder problems:
- **Release speed:** app store review and slow user updates mean a mobile change can take weeks to
  reach everyone. Server-driven UI and remote configuration change behavior without a release.
- **API fit:** generic backend APIs force the app to make many calls and transform data. A **Backend
  for Frontend (BFF)** shapes APIs for each client.
- **Many teams and apps:** dozens of engineers in one app, or several apps (like MedicaProf's doctor
  app and the patient app) that should share design, code and infrastructure.

These are classic staff-level mobile topics, and common in mobile system design interviews at large
companies.

---

## 1. Server-driven UI (SDUI)

The server sends a **description of the screen** (components, layout, data and actions), and the app
renders it with native components.

```json
{
  "screen": "doctor_home",
  "version": 3,
  "sections": [
    { "type": "banner", "id": "promo_ramadan", "title": "Ramadan clinic hours", "action": { "type": "deeplink", "url": "medica://clinics/hours" } },
    { "type": "stats_row", "items": [ { "label": "Today", "value": "12" }, { "label": "This week", "value": "54" } ] },
    { "type": "appointment_list", "source": "/v1/appointments/today", "empty": { "type": "no_data", "title": "No appointments today" } },
    { "type": "unknown_future_component", "fallback": "hide" }
  ]
}
```

```kotlin
// The app: a registry of known components, rendered with the real design system
@Composable
fun SduiSection(section: SectionDto, onAction: (ActionDto) -> Unit) = when (section) {
    is SectionDto.Banner          -> PromoBanner(section.title, onClick = { onAction(section.action) })   // newdesign component
    is SectionDto.StatsRow        -> StatsRow(section.items)
    is SectionDto.AppointmentList -> AppointmentListSection(section.source, section.empty)
    is SectionDto.Unknown         -> Unit                       // older apps silently skip new components
}
```

**Benefits:** change layouts, order, content and experiments without a release; consistent behavior
across Android, iOS and web; faster A/B tests.

**Costs and rules:**
- **Versioning:** old app versions will receive new payloads. Every component needs a **fallback**
  (hide, or a generic version), and the server should know the client's version and capabilities
  (`X-App-Version`, a list of supported component types).
- **Not a web view:** components are native and come from your design system. SDUI decides *which*
  components and in *what order*, not pixel layout.
- **Testing:** contract tests between server schemas and client renderers; screenshot tests per
  component (Phase 6 file 05); preview tools for product people.
- **Performance and offline:** cache the last screen definition; render a skeleton/shimmer
  immediately.
- **Accessibility and RTL** must come from the components, not the payload.
- **Store rules:** changing UI and content is fine, but don't use server-driven code to add features
  that bypass review (no downloading executable code). Check the current Google Play and App Store
  policies.
- **Where it fits:** home screens, feeds, promotions, onboarding, checkout steps, settings. **Not
  everywhere:** complex interactive screens (a calendar, a video call) stay hand-written.

Known examples: Airbnb (Ghost Platform), Lyft, Spotify and DoorDash have published talks and blog
posts about their SDUI systems.

---

## 2. Remote configuration and feature flags at scale

The lightweight relative of SDUI (Phase 9 file 03, Phase 16 file 04):
- **Feature flags** with targeting (country, app version, user segment), kill switches, and staged
  rollouts.
- **Remote config** for values (timeouts, limits, copy, the order of items).
- **Governance at scale:** a flag owner and an expiry date for every flag; remove old flags (flag
  debt); audit logs; never put secrets in remote config.
- **Consistency:** evaluate flags on the server when the decision affects data (prices, permissions);
  use client-side flags for UI only.

---

## 3. Backend for Frontend (BFF)

```
Android app ──► Mobile BFF ──┐
iOS app     ──►              ├──► scheduling, billing, notifications, identity services
Web app     ──► Web BFF   ───┘
```

A **BFF** is a backend owned by (or close to) a client team that **aggregates and shapes** data for
that client.

- **One call per screen:** the doctor home needs profile + today's appointments + stats + banners. The
  BFF calls 4 services in parallel and returns one response sized for the phone.
- **Mobile-specific concerns:** smaller payloads, image URLs sized for the device, localized text,
  version-aware responses, and SDUI payloads.
- **Team ownership:** mobile engineers can change their BFF without waiting for every backend team.
  Kotlin on the server (Ktor) makes this natural, and shared KMP models help (Phase 14 file 07).
- **Risks:** business logic creeping into the BFF (keep it in domain services), duplication between
  BFFs, and one more hop of latency.
- **GraphQL** is an alternative: the client asks for exactly the fields it needs from one endpoint
  (Apollo Kotlin on Android). It solves over-fetching, but brings its own caching, security (query
  cost limits) and tooling costs.

---

## 4. API gateways and the edge

An **API gateway** sits in front of all services:
- **Routing** (`/v1/appointments` → scheduling), **TLS termination**, **authentication** (JWT
  validation), **rate limiting** and quotas, request size limits, CORS, **API keys** for partners.
- **Observability:** request logs, metrics, tracing headers (Phase 12 file 04).
- **Versioning:** route `/v1` and `/v2` to different implementations during migrations.
- **Mobile-specific:** App Check / Play Integrity token verification (Phase 8, Phase 16 file 01),
  forced-update responses for very old app versions, regional routing for data residency.
- **Products:** Kong, Envoy-based gateways, AWS API Gateway, Google Cloud API Gateway / Apigee, NGINX,
  Cloudflare.
- **Gateway vs BFF:** a gateway handles cross-cutting technical concerns for everyone. A BFF handles
  client-specific data shaping. Many systems use both (gateway → BFF → services).
- **Service mesh** (Istio, Linkerd) handles service-to-service concerns inside the cluster (mTLS,
  retries, traffic shifting). You'll rarely need it in a small system.

---

## 5. Many teams in one app

- **Feature teams own feature modules** (`api`/`impl`), with CODEOWNERS for review routing (Phase 15
  file 02).
- **A platform team** owns the core: design system, networking, analytics, navigation, build and CI,
  and release management.
- **Clear contracts between features:** navigation by routes/deep links, events through interfaces in
  `api` modules, no direct access to another feature's internals (enforced, Phase 4 file 10).
- **Release trains:** a fixed release schedule (for example weekly). Features that aren't ready ship
  **dark** behind flags instead of blocking the train.
- **Build performance** becomes a team-wide problem: remote build cache, modular builds, CI sharding
  (Phase 9 file 01).
- **Ownership of quality metrics:** each team owns crash rate, startup and ANRs for its features
  (Phase 16 file 05).

---

## 6. Super apps and plugin architectures

A **super app** hosts many **mini-apps** (payments, rides, food, health) in one shell (WeChat, Grab,
Gojek, Careem).
- **Native mini-apps:** modules registered in a plugin system at startup (microkernel style, Phase 4
  file 09), with a shared shell for auth, navigation, payments and the design system.
- **Web-based mini-apps:** web content in a container with a JavaScript bridge to native features.
  Faster to update, but the bridge must be strictly limited (Phase 8 file 06: WebView security).
- **Concerns:** startup time and app size grow with every mini-app (lazy loading, dynamic feature
  modules), isolation between mini-apps (permissions, data access), and governance of a shared shell
  used by many teams.

---

## 7. Multi-app platforms: the doctor app and the patient app

MedicaProf already has this situation: **Pro (doctors)** and the **patient app** share a design
(`newdesign`). At scale, think of it as a **platform**:

| Shared layer | How |
|---|---|
| **Design system** | one component library (Compose; tokens shared with iOS and web), versioned and published (Phase 9 file 05); visual regression tests; one owner |
| **Core libraries** | networking, auth, analytics, logging, feature flags: internal libraries with semantic versioning |
| **Domain and API models** | shared KMP modules or generated API clients from OpenAPI (Phase 14 files 05 and 07) |
| **Backend** | the same services; separate BFFs or API scopes per app (doctors and patients see different data and permissions) |
| **Build and release** | shared convention plugins and CI templates |

**Monorepo vs multi-repo:**
- **Monorepo** (both apps + shared libraries): atomic changes across apps, one version of shared code,
  simpler refactoring. Needs good build tooling and ownership rules.
- **Multi-repo** with published libraries: clear boundaries and independent release cycles, but
  version drift and slow cross-cutting changes. This is where **binary compatibility** problems
  appear, like the `newdesign` AAR built on one Material 3 version and the app running another (Phase
  9 file 05).
- Pick based on team structure. Document the decision in an ADR.

**Key rules for shared libraries:**
- Treat shared code as a **product** with an owner, a changelog and a support policy.
- Use **semantic versioning** and check binary compatibility in CI.
- Avoid leaking app-specific code into the shared layer. If only one app needs it, it stays in that
  app (as Pro's rule says: "if a component is missing, add it to Pro; don't edit `newdesign` from
  Pro").

---

## Pitfalls

- SDUI with no fallbacks for unknown components (crashes in old app versions).
- Making every screen server-driven, including complex interactive ones.
- Business logic drifting into BFFs and gateways.
- A GraphQL layer without query cost limits.
- Flag debt: hundreds of old flags nobody removes.
- Feature teams reaching into each other's internals.
- A shared design system with no owner, versioning or compatibility checks.
- Choosing a monorepo or multi-repo without considering team structure.

---

## Interview questions

1. What is server-driven UI? What are its benefits, costs and versioning challenges?
2. How would you design SDUI so old app versions never crash?
3. What is a BFF, and how is it different from an API gateway?
4. GraphQL vs a BFF for a mobile app: trade-offs?
5. How would you organize 50 mobile engineers working on one app?
6. How would you architect a super app with mini-apps from different teams?
7. Two apps (doctor and patient) share design and code. Monorepo or multi-repo, and why?

---

## Exercises

1. **SDUI prototype.** Make the Pro home screen server-driven with 4 component types (banner, stats
   row, appointment list, empty state) from `newdesign`, with a fallback for unknown types and a cached
   last response.
2. **BFF.** Add a `/mobile/v1/doctor-home` endpoint to the MedicaLab backend that aggregates 3 internal
   calls in parallel and returns one response. Measure the app's load time before and after.
3. **Gateway.** Put a gateway (Kong, NGINX or a cloud gateway) in front of the backend with JWT
   validation, rate limiting and a forced-update rule for old app versions.
4. **Platform ADR.** Write an ADR for sharing code between Pro and the patient app: design system
   versioning, binary compatibility checks, and monorepo vs multi-repo.
5. **Flag hygiene.** List all feature flags in Pro, add an owner and an expiry date to each, and
   remove the stale ones.

---

## Resources (with what you'll learn there)

### Articles and talks (search by exact title)
- **"A Deep Dive into Airbnb's Server-Driven UI System"** (Airbnb Tech Blog)
  - Ghost Platform: sections, actions, versioning and how they render natively on each platform.
- **"The Journey to Server Driven UI at Lyft Bikes and Scooters"** (Lyft Engineering) and DoorDash's **"Improving development velocity with generic, server-driven UI components"**
  - Real-world SDUI design choices and lessons.
- **"Pattern: Backends For Frontends"** (Sam Newman)
  - The original description of the BFF pattern, with when and when not to use it.
- **"Embracing the Differences: Inside the Netflix API Redesign"** (Netflix Tech Blog)
  - Client-adapted APIs at Netflix, the idea behind BFFs.
- **"Feature Toggles (aka Feature Flags)"** (Pete Hodgson, martinfowler.com)
  - Flag types, lifecycles and managing flag debt.
- **"Why Google Stores Billions of Lines of Code in a Single Repository"** (Communications of the ACM)
  - Monorepo benefits and the tooling they require.
- **Super app engineering talks** (Grab, Gojek, Careem engineering blogs; search "super app architecture")
  - Plugin architectures, startup time and team scaling in super apps.

### Documentation
- **Apollo Kotlin (GraphQL for Android/KMP)**: https://www.apollographql.com/docs/kotlin/
  - GraphQL clients, normalized caching and code generation.
- **Kong / Envoy / cloud API gateway documentation**: https://docs.konghq.com/ and https://www.envoyproxy.io/docs
  - Gateway features: routing, auth plugins, rate limiting.
- **Google Play policy: Device and network abuse** and **App Store Review Guidelines 2.5.2**
  - What remote updates are allowed (content and configuration) and what isn't (downloading
    executable code).

### Books
- **"Mobile System Design Interview"** (Manuel Barbero and Tjeerd in 't Veen, ByteByteGo) and **"Team Topologies"** (Skelton and Pais)
  - Mobile architecture at scale in interviews, and organizing teams around a platform.

---

## Checklist

- [ ] I can design server-driven UI with native components, versioning and fallbacks
- [ ] I manage feature flags and remote config with ownership and cleanup
- [ ] I can explain BFF vs API gateway vs GraphQL and choose between them
- [ ] I know how to organize many teams in one app (modules, platform team, release trains)
- [ ] I understand super app / plugin architectures and their risks
- [ ] I can design a multi-app platform with shared design system and libraries

## My notes

_Write your 5-line summary here after finishing the file._
