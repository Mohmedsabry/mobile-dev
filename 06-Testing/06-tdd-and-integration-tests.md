# TDD, Integration and End-to-End Tests

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 01–05

## Why it matters

Unit tests check pieces. **Integration tests** check that the pieces fit: the repository writes
what the DAO reads, the Retrofit service parses what the server sends, Hilt wires the right
implementations. **End-to-end tests** check that the user can complete critical journeys on a real
device.

**TDD** is a design technique that produces tested, decoupled code by construction. Used wisely,
it's one of the most effective senior habits.

---

## 1. Test-Driven Development

### Red → Green → Refactor

1. **Red:** write a small failing test for the next bit of behavior. It must fail for the right
   reason.
2. **Green:** write the **minimum** code to pass. Hard-coding is allowed at first.
3. **Refactor:** clean up the code and tests while green. Remove duplication and improve names.
4. Repeat in **small steps** (minutes, not hours).

### Example: TDD a cancellation policy

Rules (from product):
- free cancellation if more than 24h before,
- 50% fee if 2–24h before,
- no cancellation less than 2h before,
- doctors can always cancel,
- already-cancelled appointments can't be cancelled again.

```kotlin
// Step 1 — RED
@Test fun `more than 24 hours before is free`() {
    val policy = CancellationPolicy(clockAt("2026-12-19T10:00:00Z"))
    val result = policy.evaluate(anAppointment(start = "2026-12-20T11:00:00Z", fee = 400), by = Patient)
    assertThat(result).isEqualTo(Allowed(fee = Money(0)))
}
// Step 2 — GREEN: fun evaluate(…) = Allowed(Money(0))   (yes, really)
// Step 3 — next test forces real logic:
@Test fun `between 2 and 24 hours costs half`() { … expects Allowed(Money(200)) }
// GREEN: compute hours until start; if (hours > 24) free else half
@Test fun `less than 2 hours is not allowed`() { … expects NotAllowed(TooLate) }
@Test fun `exactly 24 hours is half price`() { … boundary! the spec must say which side }
@Test fun `exactly 2 hours is allowed`() { … boundary }
@Test fun `doctor can always cancel for free`() { … }
@Test fun `cancelled appointment cannot be cancelled again`() { … }
// REFACTOR: extract thresholds to constants, use Duration, sealed result type
```

```kotlin
class CancellationPolicy(private val clock: Clock) {
    fun evaluate(appointment: Appointment, by: Actor): CancellationResult {
        if (appointment.status == AppointmentStatus.Cancelled) return NotAllowed(AlreadyCancelled)
        if (by == Doctor) return Allowed(Money.Zero)
        val remaining = Duration.between(clock.instant(), appointment.start)
        return when {
            remaining > FreeWindow -> Allowed(Money.Zero)
            remaining >= MinNotice -> Allowed(appointment.fee * 0.5)
            else -> NotAllowed(TooLate)
        }
    }
    companion object { val FreeWindow: Duration = Duration.ofHours(24); val MinNotice: Duration = Duration.ofHours(2) }
}
```

TDD forced several useful things here:
- **asking about boundaries** ("exactly 24h?") before shipping,
- **injecting the clock**,
- a **sealed result** type that's easy to render in the UI.

### Inside-out vs outside-in

| | Inside-out (Chicago/classical) | Outside-in (London/mockist) |
|---|---|---|
| Start from | domain logic (policy, reducer) | the user-facing behavior (screen/ViewModel, acceptance test) |
| Collaborators | real objects or fakes | mocks for not-yet-written collaborators |
| Strength | robust tests, emergent design | drives the API from the consumer's needs |
| Risk | building pieces nobody needs | tests coupled to interactions (over-mocking) |

A practical blend: write **one acceptance-style test** for the feature (ViewModel + fake
repository), then **TDD the core logic inside-out**.

### When TDD helps
- Business rules and calculations (pricing, policies, validation, **dosage**).
- Bug fixes: **write a failing test that reproduces the bug first.** That proves the fix and
  prevents regressions.
- Parsers, mappers, reducers, state machines.
- Designing APIs, because the test is the first client.

### When it slows you down
- Exploratory UI work and spikes ("what does this design feel like?"). Prototype first, then
  test.
- Thin glue code over frameworks.
- When requirements are unknown. Spike, learn, then TDD the real implementation.

---

## 2. Integration tests for the data layer

### Repository + MockWebServer + in-memory Room

```kotlin
@RunWith(AndroidJUnit4::class)          // Robolectric: runs on the JVM
class AppointmentRepositoryIntegrationTest {
    private val server = MockWebServer()
    private lateinit var db: AppDatabase
    private lateinit var repo: AppointmentRepository

    @Before fun setUp() {
        server.start()
        db = Room.inMemoryDatabaseBuilder(ApplicationProvider.getApplicationContext(), AppDatabase::class.java)
            .allowMainThreadQueries().build()
        val api = Retrofit.Builder()
            .baseUrl(server.url("/"))
            .addConverterFactory(TestJson.asConverterFactory("application/json".toMediaType()))
            .build().create<AppointmentApi>()
        repo = AppointmentRepositoryImpl(api, db.appointmentDao(), io = UnconfinedTestDispatcher())
    }

    @After fun tearDown() { db.close(); server.shutdown() }

    @Test fun `refresh stores server data and observers receive it`() = runTest {
        server.enqueue(MockResponse().setBody(fixture("appointments_upcoming.json")))

        repo.observeUpcoming().test {
            assertThat(awaitItem()).isEmpty()
            repo.refresh()
            val items = awaitItem()
            assertThat(items.map { it.id.value }).containsExactly("a1", "a2").inOrder()
            assertThat(items.first().status).isEqualTo(AppointmentStatus.Booked)
        }
        assertThat(server.takeRequest().path).isEqualTo("/appointments/upcoming?limit=50")
    }

    @Test fun `refresh failure keeps cached data`() = runTest {
        db.appointmentDao().upsertAll(listOf(anAppointmentEntity(id = "cached")))
        server.enqueue(MockResponse().setResponseCode(503))

        val result = repo.refresh()

        assertThat(result.isFailure).isTrue()
        assertThat(repo.observeUpcoming().first().map { it.id.value }).containsExactly("cached")
    }
}
```

This tests the **real** Retrofit config, serialization, mapping, DAO SQL and Flow invalidation
together, and it still runs on the JVM in seconds.

### Other integration targets
- **The outbox + WorkManager** with `WorkManagerTestInitHelper` and `TestDriver`.
- **DataStore** with a temp file (`TemporaryFolder` rule).
- **Room migrations** (Phase 5, file 03) with `MigrationTestHelper`.
- **OkHttp interceptors + Authenticator** with MockWebServer (Phase 5, file 02).

---

## 3. Hilt integration tests and navigation

```kotlin
@HiltAndroidTest
@UninstallModules(NetworkModule::class)
class BookingFlowTest {
    @get:Rule(order = 0) val hilt = HiltAndroidRule(this)
    @get:Rule(order = 1) val compose = createAndroidComposeRule<MainActivity>()

    @BindValue @JvmField val api: BookingApi = FakeBookingApi(slots = listOf(aSlotDto("10:30")))

    @Test fun userCanBookFromDoctorProfile() {
        compose.onNodeWithText("Dr. Sara").performClick()                 // real NavHost
        compose.onNodeWithText("Book").performClick()
        compose.onNodeWithText("10:30").performClick()
        compose.onNodeWithText("Confirm").performClick()
        compose.waitUntilExactlyOneExists(hasText("Appointment booked"))
    }
}
```

- This tests real DI wiring, real navigation, real ViewModels and a real DB. Only the network
  boundary is faked.
- For **navigation in isolation**, use `TestNavHostController` (Phase 3, file 08).
- Keep these tests **few**. They're slower and broader, so cover critical journeys only.

---

## 4. End-to-end tests on devices

### Gradle Managed Devices (GMD)

Gradle creates, boots and tears down emulators for you, so it's reproducible locally and in CI:

```kotlin
android {
    testOptions {
        managedDevices {
            localDevices {
                create("pixel6api34") {
                    device = "Pixel 6"
                    apiLevel = 34
                    systemImageSource = "aosp-atd"      // Automated Test Device image: headless, faster
                }
            }
            groups { create("phones") { targetDevices.add(devices["pixel6api34"]) } }
        }
        execution = "ANDROIDX_TEST_ORCHESTRATOR"
        animationsDisabled = true
    }
}
```

```bash
./gradlew pixel6api34DebugAndroidTest
./gradlew phonesGroupDebugAndroidTest
./gradlew pixel6api34DebugAndroidTest -Pandroid.experimental.androidTest.numManagedDeviceShards=2   # sharding
```

- **ATD images** strip unneeded apps and services, which makes them faster and more stable for CI.
- In CI (GitHub Actions on Linux), enable KVM for hardware acceleration.

### Firebase Test Lab

Run tests on **real physical devices** in Google's data centers (and many API levels and
manufacturers):

```bash
gcloud firebase test android run --type instrumentation \
  --app app-debug.apk --test app-debug-androidTest.apk \
  --device model=oriole,version=33 --device model=a51,version=31 \
  --use-orchestrator --num-flaky-test-attempts=1
```

- Also has **Robo tests** (automatic crawling without writing tests) and game loop tests.
- The AGP plugin integrates FTL with GMD-style DSL (`firebaseTestLab { managedDevices { … } }`).
- Good for nightly runs on a device matrix, including Samsung and other OEMs whose behavior
  differs.

### What to cover with E2E
A handful of **critical journeys**, run nightly or before release:
1. Login (with a test account against staging).
2. Search doctor → book → see the appointment.
3. Cancel an appointment.
4. Open chat, send a message.
5. Payment (sandbox).

Beyond this, E2E tests' maintenance cost outweighs their value. Push coverage down the pyramid.

### Alternatives
- **Maestro:** YAML-based mobile UI flows, black-box, very fast to write. Popular for E2E smoke
  tests across Android and iOS.
- **Appium:** cross-platform WebDriver-based automation (QA teams).

---

## 5. Contract tests between app and backend

Your app and the backend can each pass their own tests and still be incompatible (a field renamed,
a type changed). **Contract tests** prevent that.

### Consumer-driven contracts (Pact)
1. The **app (consumer)** writes tests describing the requests it makes and the responses it
   expects. Pact generates a **contract file**.
2. The contract is published (Pact Broker or PactFlow).
3. The **backend (provider)** CI verifies that its real API satisfies every consumer contract. If
   a change breaks the app's expectations, the backend build fails **before deploy**.

### Lighter alternatives
- **Shared OpenAPI schema** as the source of truth. Generate clients (OpenAPI Generator) or
  validate app fixtures against the schema in CI.
- **JSON fixtures from real responses** in app tests (Phase 5, file 02), refreshed regularly. That
  catches app-side parsing issues, not backend changes.
- **API versioning + tolerant readers** (Phase 5, file 01) reduce the blast radius of changes.

For mobile, contracts matter even more because **old app versions stay in the wild**. The backend
must keep satisfying old contracts (versioned contract files per app version).

---

## 6. Test data and environments

| Environment | Purpose | Data |
|---|---|---|
| **Local fakes** | unit/integration tests | builders, fixtures |
| **Mock server** (MockWebServer, WireMock, a Prism mock from OpenAPI) | UI development, demos, deterministic E2E | scripted |
| **Staging** | E2E against the real backend | dedicated **test accounts**, seeded data, reset scripts |
| **Production** | never for automated tests (except synthetic monitoring with special accounts) | — |

- **Build flavors** (`dev`, `staging`, `prod`) with different base URLs (Phase 9).
- **Test accounts:** stable credentials in CI secrets, with data reset via backend admin APIs
  before each run, so tests don't depend on the previous run.
- **Never use real patient data** in tests, fixtures or screenshots. Generate synthetic data. This
  is also a legal requirement (GDPR, HIPAA-like regulations, Egypt's data protection law).
- **Time-dependent data:** create appointments relative to "now" in seed scripts, or the E2E tests
  break the day the seeded dates pass.

---

## Pitfalls

1. TDD dogma on exploratory UI work. Pragmatism matters.
2. Skipping the "refactor" step, so TDD produces messy code.
3. Integration tests that hit real servers (flaky, slow, data-dependent).
4. Too many E2E tests: slow, flaky pipelines that people ignore.
5. E2E tests depending on each other's data.
6. Real patient data in fixtures or staging.
7. No contract between app and backend: breaking changes discovered by users.
8. Emulators without KVM in CI (painfully slow).

---

## Interview questions

1. Explain red-green-refactor. Why write the minimum code to pass?
2. Inside-out vs outside-in TDD?
3. When does TDD help, and when does it slow you down?
4. How do you test a repository end to end on the JVM?
5. What are Gradle Managed Devices and ATD images?
6. What would you cover with E2E tests, and what not?
7. What are consumer-driven contract tests? Why do they matter for mobile?
8. How do you manage test data and environments?

---

## Exercises

1. **TDD kata.** TDD the cancellation policy above from scratch, committing after every
   red/green/refactor step. Review the commit history.
2. **Repository integration test.** Test one real Pro repository against MockWebServer + in-memory
   Room (success, failure keeps cache, mapping of unknown enum values).
3. **Bug-first.** Take the next bug you fix in either app: write the failing test first, then fix.
4. **GMD in CI.** Configure a Gradle Managed Device with an ATD image and run instrumented tests in
   GitHub Actions with KVM.
5. **Contract spike.** Write one Pact consumer test for the appointments endpoint (or validate
   fixtures against an OpenAPI schema).
6. **Maestro smoke test.** Write a Maestro flow for login → home on the patient app. Compare the
   effort with Compose instrumented tests.

---

## Resources (with what you'll learn there)

### Official documentation and tools
- **Fundamentals of testing Android apps**: https://developer.android.com/training/testing/fundamentals
  - What to test, types of tests, and test doubles. (The old "Testing basics" codelab now redirects here.)
- **Gradle Managed Devices**: https://developer.android.com/studio/test/gradle-managed-devices
  - Configuration, ATD images, device groups, sharding, and Firebase Test Lab integration.
- **Firebase Test Lab**: https://firebase.google.com/docs/test-lab
  - Running instrumentation and Robo tests, device selection, results, and flakiness detection.
- **Hilt testing**: https://developer.android.com/training/dependency-injection/hilt-testing
  - `@UninstallModules`, `@BindValue`, and test application setup.
- **MockWebServer**: https://github.com/lysine-dev/okhttp/tree/main/mockwebserver
  - Scripted responses, request recording, and dispatchers for dynamic responses.
- **WorkManager testing**: https://developer.android.com/develop/background-work/background-tasks/testing/persistent/integration-testing
  - `WorkManagerTestInitHelper`, `TestDriver`, and testing constraints and delays.
- **Pact**: https://docs.pact.io/
  - Consumer-driven contract testing concepts, the JVM consumer DSL, broker workflows, and
    "can-i-deploy".
- **Maestro**: https://maestro.mobile.dev/
  - YAML flows, selectors, CI integration, and Maestro Studio.
- **OpenAPI Generator**: https://openapi-generator.tech/
  - Generating Kotlin clients and models from OpenAPI specs.

### Books and articles (search by exact title)
- **Test-Driven Development: By Example** (Kent Beck)
  - The original TDD book: the money example, red-green-refactor, and TDD patterns. Short and
    essential.
- **Growing Object-Oriented Software, Guided by Tests** (Freeman & Pryce)
  - Outside-in TDD with acceptance tests and mocks for roles. The London school's bible.
- **"TDD is dead. Long live testing."** (DHH) and the follow-up **"Is TDD Dead?"** hangouts (Kent
  Beck, Martin Fowler, DHH)
  - The famous debate on TDD's costs and test-induced design damage. Know both sides.
- **"The Three Rules of TDD"**, Robert C. Martin (butunclebob.com)
  - The strict micro-cycle rules.
- **"Canon TDD"**, Kent Beck (tidyfirst.substack.com, 2023)
  - Beck's own clarification of what TDD is (a test list, one test at a time), correcting common
    misconceptions.
- **"Consumer-Driven Contracts: A Service Evolution Pattern"**, Ian Robinson (martinfowler.com)
  - The foundational article for contract testing.
- **"Integrated Tests Are A Scam"**, J.B. Rainsberger (talk/blog)
  - Why relying on broad integrated tests explodes in cost, and how contract and collaboration
    tests replace them.

---

## Checklist

- [ ] I TDD'd a business rule with clean commit history
- [ ] I wrote repository integration tests on the JVM
- [ ] I run instrumented tests on Gradle Managed Devices in CI
- [ ] I understand contract testing and test data management
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
