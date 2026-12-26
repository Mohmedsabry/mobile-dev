# Unit Testing and Test Doubles

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** file 01

## Why it matters

Unit tests are the bulk of your test suite. Their quality decides whether the suite is:
- a **safety net** (it catches regressions and survives refactors),
- or a **straitjacket** (it breaks on every change and catches nothing).

The biggest factor is how you use **test doubles**. Over-mocking is the most common testing
mistake in Android codebases.

---

## 1. Frameworks

### JUnit 4 vs JUnit 5 (Jupiter)
- **JUnit 4** is the Android default (`androidx.test`, Robolectric and instrumented tests require
  it). It uses rules (`@get:Rule`).
- **JUnit 5** (for local tests) adds nested tests, `@DisplayName`, better parameterized tests, and
  extensions instead of rules. Android instrumented tests need the third-party
  `android-junit5` plugin.
- Many Android teams stay on JUnit 4 everywhere for consistency (Robolectric and Compose test
  rules are JUnit 4). JUnit 6 was released in 2025 as the Jupiter successor. Check its Android
  support before adopting.

### Assertion libraries

```kotlin
// JUnit built-in
assertEquals(expected, actual)

// Google Truth: fluent, great failure messages
assertThat(doctors).containsExactly(sara, omar).inOrder()
assertThat(state.error).isNull()

// AssertK: Kotlin-first Truth-like API (KMP)
assertThat(doctors).containsExactly(sara, omar)
assertThat(result).isInstanceOf<Outcome.Failure<*>>()

// Kotest assertions: infix style
doctors shouldContainExactly listOf(sara, omar)
result.shouldBeInstanceOf<Outcome.Failure<*>>()
```

Pick one per codebase. Good failure messages save debugging time.

---

## 2. Test doubles

Gerard Meszaros' terms (*xUnit Test Patterns*):

| Double | What it is | Example |
|---|---|---|
| **Dummy** | passed but never used | a `Context` that's required by a constructor but unused in this path |
| **Stub** | returns canned answers | `api.doctors()` always returns `listOf(sara)` |
| **Spy** | records calls (often wraps a real object) | counts how many times `analytics.log` was called |
| **Mock** | pre-programmed with **expectations**, verified | `verify { api.book(any()) }` |
| **Fake** | a **working**, simplified implementation | in-memory repository, in-memory Room, `FakeClock` |

### Why fakes are preferred for repositories

```kotlin
class FakeAppointmentRepository : AppointmentRepository {
    private val appointments = MutableStateFlow<List<Appointment>>(emptyList())
    var failNextRefresh: Throwable? = null
    val cancelled = mutableListOf<AppointmentId>()

    fun setAppointments(list: List<Appointment>) { appointments.value = list }

    override fun observeUpcoming(): Flow<List<Appointment>> = appointments

    override suspend fun refresh(): Result<Unit> =
        failNextRefresh?.let { e -> failNextRefresh = null; Result.failure(e) } ?: Result.success(Unit)

    override suspend fun cancel(id: AppointmentId) {
        cancelled += id
        appointments.update { list -> list.map { if (it.id == id) it.copy(status = AppointmentStatus.Cancelled) else it } }
    }
}
```

Fakes:
- **behave realistically**: cancelling actually changes the observed list, like the real thing,
- **test state, not interactions**: you assert the resulting UI state, not "was `cancel` called",
- **are reusable** across hundreds of tests, so the setup boilerplate disappears,
- **survive refactors**: the ViewModel can change *how* it uses the repository without breaking
  tests,
- **give compile errors when interfaces change** (mock setups often fail at runtime instead).

Put fakes in a shared place (`:core:testing` module or `testFixtures` source set) so every module
reuses them. Google's Now in Android uses **zero mocking libraries**.

**Contract tests for fakes:** run the same test suite against the fake and the real implementation
(an abstract test class with two subclasses), so the fake doesn't drift from reality.

---

## 3. MockK in depth (when mocks are right)

Mocks are appropriate for:
- **boundaries you don't own** (third-party SDKs, analytics),
- **verifying important interactions** ("payment was charged exactly once"),
- **legacy code** where writing a fake is too costly right now.

```kotlin
val analytics = mockk<Analytics>(relaxed = true)          // relaxed: unstubbed calls return defaults
val api = mockk<PaymentApi>()

coEvery { api.charge(any(), any()) } returns ChargeResult.Success("tx_1")      // suspend stub
every { featureFlags.isEnabled("wallet") } returns true
coEvery { api.charge(match { it.amount > 0 }, any()) } throws IOException()

val slot = slot<ChargeRequest>()
coEvery { api.charge(capture(slot), any()) } returns ChargeResult.Success("tx_2")
// … act …
assertThat(slot.captured.idempotencyKey).isNotEmpty()

coVerify(exactly = 1) { api.charge(any(), any()) }
verify { analytics.log(Event.PaymentSucceeded) }
confirmVerified(api)                                      // no other calls happened
```

Other MockK features:
- `mockkObject(Singleton)` and `mockkStatic("pkg.FileKt")` mock objects and top-level functions.
  These are **smells**: use them in legacy code only, and remember `unmockkAll()`.
- `spyk(realObject)`: partial mocks (also a smell).
- `every { … } answers { firstArg<String>().uppercase() }`: dynamic answers.

### Over-mocking smells
- Mocking **data classes** or value objects. Just create them.
- Mocking **the class under test's collaborators so thoroughly** that the test restates the
  implementation line by line.
- `verify` calls for every interaction, including queries (verify **commands** with side effects,
  not queries).
- Tests that break when you rename a private method or reorder calls.
- Relaxed mocks hiding missing behavior (the test passes because everything returns
  defaults/empty).
- "Mock returns mock returns mock" chains. That's a design smell (Law of Demeter).

---

## 4. Test structure

### Arrange-Act-Assert (or Given-When-Then)

```kotlin
@Test
fun `cancelling an appointment within 24 hours charges a 50 percent fee`() {
    // Arrange (Given)
    val now = Instant.parse("2026-12-19T10:00:00Z")
    val appointment = anAppointment(start = now.plus(5, ChronoUnit.HOURS), fee = Money(400))
    val policy = CancellationPolicy(Clock.fixed(now, ZoneOffset.UTC))

    // Act (When)
    val result = policy.evaluate(appointment)

    // Assert (Then)
    assertThat(result).isEqualTo(CancellationResult.Allowed(fee = Money(200)))
}
```

- **One behavior per test** (it can have several asserts about that behavior).
- **Names read as specifications.** Backtick names in Kotlin are allowed in JVM tests (not in
  instrumented test method names on older Android versions). Pattern:
  `` `when <condition>, then <outcome>` `` or `` `<unit> <does> <outcome> when <condition>` ``.
- **No logic in tests** (no ifs or loops computing expected values). Expected values should be
  literal and obvious.
- **DAMP over DRY in tests:** descriptive and meaningful phrases. Some repetition is fine if it
  keeps each test readable on its own. Hide irrelevant details in builders.

### Parameterized tests

```kotlin
// JUnit 4 with the TestParameterInjector library (Google)
@RunWith(TestParameterInjector::class)
class PhoneValidatorTest {
    @Test fun `valid egyptian mobiles`(@TestParameter("01012345678", "01112345678", "01212345678", "01512345678") phone: String) {
        assertThat(PhoneValidator.isValid(phone)).isTrue()
    }
    @Test fun `invalid numbers`(@TestParameter("0101234567", "01312345678", "+201012345678x", "", "0201234567") phone: String) {
        assertThat(PhoneValidator.isValid(phone)).isFalse()
    }
}

// JUnit 5
@ParameterizedTest
@CsvSource("2000-01-01, 2026-12-19, 26", "2000-12-20, 2026-12-19, 25", "2024-02-29, 2025-02-28, 0")
fun `age calculation`(dob: LocalDate, today: LocalDate, expected: Int) { … }
```

Use them for validators, parsers, formatters and boundary values.

---

## 5. Testing ViewModels with fakes and Turbine

```kotlin
class AppointmentsViewModelTest {
    @get:Rule val mainDispatcherRule = MainDispatcherRule()      // file 03

    private val repo = FakeAppointmentRepository()

    @Test fun `shows appointments from repository`() = runTest {
        repo.setAppointments(listOf(anAppointment(id = "a1", doctorName = "Sara")))
        val vm = AppointmentsViewModel(repo)

        vm.state.test {
            val loaded = awaitItem()                           // StandardTestDispatcher: may need skipItems for Loading
            assertThat(loaded.items.map { it.doctorName }).containsExactly("Dr. Sara")
        }
    }

    @Test fun `refresh failure shows error message but keeps items`() = runTest {
        repo.setAppointments(listOf(anAppointment()))
        repo.failNextRefresh = IOException()
        val vm = AppointmentsViewModel(repo)

        vm.onRefresh()
        advanceUntilIdle()

        assertThat(vm.state.value.items).hasSize(1)
        assertThat(vm.state.value.message).isEqualTo(UiText.Res(R.string.error_no_connection))
    }

    @Test fun `cancel updates status`() = runTest {
        repo.setAppointments(listOf(anAppointment(id = "a1")))
        val vm = AppointmentsViewModel(repo)

        vm.onCancel(AppointmentId("a1"))
        advanceUntilIdle()

        assertThat(repo.cancelled).containsExactly(AppointmentId("a1"))
        assertThat(vm.state.value.items.single().status).isEqualTo(StatusUi.Cancelled)
    }
}
```

**Turbine** (`app.cash.turbine`):
- `flow.test { awaitItem(); awaitComplete(); awaitError(); expectNoEvents(); cancelAndIgnoreRemainingEvents() }`,
- it fails if unexpected items remain unconsumed,
- `turbineScope { val a = flowA.testIn(backgroundScope) }` tests several flows at once.

---

## 6. Test fixtures and builders

Tests drown in setup when domain objects have 15 fields. Use **builder functions with defaults**:

```kotlin
// testFixtures source set (java-test-fixtures plugin; Android support since AGP 8.x)
fun anAppointment(
    id: String = "appt-1",
    doctorName: String = "Sara Ali",
    start: Instant = Instant.parse("2026-12-20T08:00:00Z"),
    status: AppointmentStatus = AppointmentStatus.Booked,
    fee: Money = Money(300),
) = Appointment(AppointmentId(id), aDoctor(name = doctorName), start, status, fee)

fun aDoctor(id: String = "doc-1", name: String = "Sara Ali", specialty: String = "Cardiology") =
    Doctor(DoctorId(id), name, specialty, rating = 4.8, fee = Money(300))
```

- Each test **overrides only what matters to it**, which makes the test's intent obvious:
  `anAppointment(status = Cancelled)`.
- Share fixtures with `testFixtures` (`android { testFixtures { enable = true } }`) or a
  `:core:testing` module.
- **Object mothers** (`Appointments.cancelledYesterday()`) for common named scenarios.
- For JSON fixtures: `src/test/resources/fixtures/appointments_page1.json`, loaded with
  `javaClass.getResource(…)`.

---

## Pitfalls

1. Mocking everything, including value objects.
2. Verifying queries and implementation steps instead of outcomes.
3. Relaxed mocks hiding bugs.
4. Logic in tests (loops and conditionals computing expectations).
5. Test names like `test1`, `testCancel`.
6. Giant setup duplicated in every test (use builders).
7. Fakes that drift from real behavior (add contract tests).
8. `mockkStatic`/`mockkObject` without cleanup, leaking between tests.
9. Shared mutable fixtures between tests.

---

## Interview questions

1. Explain dummy, stub, spy, mock and fake.
2. Why prefer fakes over mocks for repositories?
3. When are mocks the right tool?
4. What are signs of over-mocking?
5. How do you structure a unit test? What makes a good test name?
6. What's the difference between state-based and interaction-based testing?
7. How do you test a ViewModel that exposes StateFlow?
8. How do you keep test setup readable for complex domain objects?

---

## Exercises

1. **Mock → fake.** Rewrite one mock-heavy test in Pro or the patient app using a fake repository.
   Compare readability and refactor resistance.
2. **Fixtures.** Create a `testFixtures` source set (or `:core:testing`) with builders for
   `Doctor`, `Appointment` and `Patient`.
3. **Parameterized tests.** Write ten parameterized tests for a date-of-birth validator
   (future dates, leap years, age limits, malformed input, Arabic-Indic digits).
4. **Contract test.** Write an abstract `AppointmentRepositoryContract` test run against the fake
   and the real repository (with MockWebServer + in-memory Room).
5. **ViewModel suite.** Write a full test suite (loading, content, empty, error, refresh, action)
   for one ViewModel with fakes and Turbine.

---

## Resources (with what you'll learn there)

### Official documentation
- **Build local unit tests**: https://developer.android.com/training/testing/local-tests
  - Setting up `src/test`, dependencies, and running tests from Studio and Gradle.
- **Use test doubles in Android**: https://developer.android.com/training/testing/fundamentals/test-doubles
  - Google's definitions of fakes, mocks and stubs, and why they recommend fakes.
- **Google Truth**: https://truth.dev/
  - Fluent assertions, subjects for collections, optionals and exceptions, and custom subjects.
- **AssertK**: https://github.com/willowtreeapps/assertk
  - The Kotlin-first assertion API, multiplatform support.
- **MockK**: https://mockk.io/
  - Mocking, stubbing (`every`/`coEvery`), verification, capturing, relaxed mocks, and object and
    static mocks.
- **Turbine**: https://github.com/cashapp/turbine
  - Testing Flows: `test {}`, `awaitItem`, `testIn`, and timeouts.
- **TestParameterInjector**: https://github.com/google/TestParameterInjector
  - Parameterized tests for JUnit 4 with field and method parameters.
- **Android test fixtures**: https://developer.android.com/build/gradle-tips#test-fixtures (and the Gradle `java-test-fixtures` docs)
  - Sharing test helpers between modules.

### Articles and books (search by exact title)
- **"Mocks Aren't Stubs"**, Martin Fowler (martinfowler.com/articles/mocksArentStubs.html)
  - State vs behavior verification, classical vs mockist TDD. The foundational article.
- **"Test Doubles: Fakes, Mocks and Stubs"**, Google Testing Blog ("Testing on the Toilet"
  series)
  - Short, practical guidance on choosing doubles, plus "Don't overuse mocks".
- **"Testing on the Toilet: Test Behavior, Not Implementation"**, Google Testing Blog
  - Why tests coupled to implementation are fragile, with examples.
- **"Write Clean and Readable Tests"** / **"DAMP, not DRY"**, Google Testing Blog
  - Why some duplication in tests improves readability.
- **"Fakes vs mocks in Android testing"**, *Android Developers* (Medium) and Now in Android docs
  - Real-world rationale for a no-mocks policy.
- **Unit Testing: Principles, Practices, and Patterns** (Vladimir Khorikov), chapters 4–5 and 8
  - The four pillars of good tests, when mocks are legitimate (unmanaged dependencies), and
    test-induced design damage.
- **xUnit Test Patterns** (Gerard Meszaros)
  - The origin of the test double vocabulary, plus fixture and assertion patterns. Reference
    material.

---

## Checklist

- [ ] I can define and choose test doubles correctly
- [ ] I replaced mock-heavy tests with fakes
- [ ] I built shared fixtures/builders
- [ ] I wrote parameterized and ViewModel test suites
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
