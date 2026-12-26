# Dependency Injection with Hilt and Dagger

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 01–04

## Why it matters

Both your apps use Hilt. Most developers use it by copy-pasting `@Module` and `@Inject` until it
compiles. A senior understands:
- what Dagger generates,
- why scopes matter (and how the wrong scope leaks memory or shares state),
- how to replace dependencies in tests,
- when Hilt is the wrong tool (KMP, libraries).

---

## 1. DI concepts

**Dependency injection:** an object **receives** its dependencies instead of creating them.

```kotlin
// ❌ Creates its own dependencies: hidden, hard to test, impossible to swap
class AppointmentRepository {
    private val api = Retrofit.Builder().baseUrl(BuildConfig.API).build().create(AppointmentApi::class.java)
    private val dao = AppDatabase.getInstance(App.context).appointmentDao()
}

// ✅ Constructor injection: dependencies are explicit and replaceable
class AppointmentRepository(private val api: AppointmentApi, private val dao: AppointmentDao)
```

- **Inversion of control:** something else (the composition root / DI container) decides which
  implementations to use and builds the object graph.
- **Composition root:** the single place where the graph is assembled (`Application`, Hilt
  components).
- **Service locator vs DI:** with a locator, classes **ask** a global registry
  (`ServiceLocator.get<Api>()`). Dependencies are hidden, and missing bindings fail at runtime.
  With DI, classes **declare** dependencies in constructors, and Dagger fails at **compile time**.
  (Koin is technically closer to a service locator with a DSL, which is a big debate. See section
  6.)

**Manual DI is perfectly valid** for small apps: an `AppContainer` class holding singletons and
factories. Hilt automates exactly that, at scale.

---

## 2. Dagger fundamentals

Dagger is a **compile-time code generator** (annotation processing / KSP). It reads your
annotations and generates plain Java factory classes. There's no reflection at runtime.

| Concept | Annotation | Meaning |
|---|---|---|
| Injectable class | `@Inject constructor(...)` | Dagger knows how to build it |
| Module | `@Module` | a class/object with recipes for types Dagger can't construct (interfaces, third-party classes) |
| Provider method | `@Provides` | "to get X, run this function" |
| Binding | `@Binds` | "when someone asks for interface X, give implementation Y" (abstract, no code generated for a body → more efficient) |
| Component | `@Component` | the graph/container: exposes objects, owns scoped instances |
| Scope | `@Singleton`, custom `@ActivityScoped` | one instance **per component instance** |
| Qualifier | `@Named("io")`, custom `@IoDispatcher` | distinguishes two bindings of the same type |
| Subcomponent | `@Subcomponent` | child graph with a shorter lifetime that can see parent bindings |
| Multibinding | `@IntoSet`, `@IntoMap` | contribute many implementations into a `Set`/`Map` |
| Lazy / Provider | `Lazy<T>`, `Provider<T>` | create later / create a new instance each time |

```kotlin
@Module
@InstallIn(SingletonComponent::class)
abstract class RepositoryModule {
    @Binds @Singleton
    abstract fun bindAppointments(impl: AppointmentRepositoryImpl): AppointmentRepository
}

@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
    @Provides @Singleton
    fun okHttp(auth: AuthInterceptor): OkHttpClient = OkHttpClient.Builder().addInterceptor(auth).build()

    @Provides @Singleton
    fun retrofit(client: OkHttpClient, json: Json): Retrofit = Retrofit.Builder()
        .baseUrl(BuildConfig.API_URL).client(client)
        .addConverterFactory(json.asConverterFactory("application/json".toMediaType()))
        .build()

    @Provides
    fun appointmentApi(retrofit: Retrofit): AppointmentApi = retrofit.create()
}
```

Prefer **`@Binds`** for interface → implementation (less generated code). Use **`@Provides`**
for third-party types and builders.

### Qualifiers

```kotlin
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class IoDispatcher
@Qualifier @Retention(AnnotationRetention.BINARY) annotation class DefaultDispatcher

@Module @InstallIn(SingletonComponent::class)
object DispatchersModule {
    @Provides @IoDispatcher fun io(): CoroutineDispatcher = Dispatchers.IO
    @Provides @DefaultDispatcher fun default(): CoroutineDispatcher = Dispatchers.Default
}

class SyncRepository @Inject constructor(@IoDispatcher private val io: CoroutineDispatcher)
```

Injecting dispatchers lets tests replace them with `StandardTestDispatcher` (Phase 6).

### Multibindings

```kotlin
@Module @InstallIn(SingletonComponent::class)
abstract class InitializerModule {
    @Binds @IntoSet abstract fun crash(i: CrashReportingInitializer): AppInitializer
    @Binds @IntoSet abstract fun analytics(i: AnalyticsInitializer): AppInitializer
}

class App : Application() {
    @Inject lateinit var initializers: Set<@JvmSuppressWildcards AppInitializer>
    override fun onCreate() { super.onCreate(); initializers.forEach { it.init() } }
}
```

Feature modules can contribute to a set without the app module knowing about them. The same goes
for notification handlers or deep link handlers per feature.

---

## 3. Hilt: Dagger with Android conventions

Hilt predefines components tied to Android lifecycles, so you don't write them:

```
SingletonComponent           @Singleton           Application lifetime
 ├── ActivityRetainedComponent  @ActivityRetainedScoped  survives configuration changes
 │    ├── ViewModelComponent     @ViewModelScoped    one ViewModel's lifetime
 │    └── ActivityComponent      @ActivityScoped     Activity (recreated on rotation)
 │         ├── FragmentComponent  @FragmentScoped
 │         └── ViewComponent      @ViewScoped
 └── ServiceComponent           @ServiceScoped
```

- A child component can inject anything from its parents, never the reverse.
- **Unscoped** bindings create a new instance on every injection. That's the default, and often
  correct for cheap, stateless objects.
- **Scoped** means one instance per component instance: `@Singleton` gives one per app,
  `@ViewModelScoped` one per ViewModel (shared by everything injected into that ViewModel).

### Entry points into Hilt

```kotlin
@HiltAndroidApp class App : Application()
@AndroidEntryPoint class MainActivity : ComponentActivity()

@HiltViewModel
class ClinicsViewModel @Inject constructor(
    private val repo: ClinicRepository,
    private val savedStateHandle: SavedStateHandle,       // provided automatically by Hilt
) : ViewModel()

// Compose
@Composable fun ClinicsRoute(viewModel: ClinicsViewModel = hiltViewModel())
```

### Assisted injection (runtime parameters)

```kotlin
@HiltViewModel(assistedFactory = ChatViewModel.Factory::class)
class ChatViewModel @AssistedInject constructor(
    @Assisted val ticketId: TicketId,                    // runtime value
    private val repo: ChatRepository,                    // from the graph
) : ViewModel() {
    @AssistedFactory interface Factory { fun create(ticketId: TicketId): ChatViewModel }
}

val vm = hiltViewModel<ChatViewModel, ChatViewModel.Factory> { factory -> factory.create(ticketId) }
```

With Navigation's type-safe routes, `SavedStateHandle.toRoute<T>()` often removes the need for
assisted injection in ViewModels. Assisted injection is still useful for non-ViewModel classes
(a `PdfExporter(file)` needing both runtime data and graph dependencies).

### Entry points (for classes Hilt doesn't support)

```kotlin
@EntryPoint @InstallIn(SingletonComponent::class)
interface WidgetEntryPoint { fun appointmentRepository(): AppointmentRepository }

val repo = EntryPointAccessors.fromApplication<WidgetEntryPoint>(context).appointmentRepository()
```

Use it for Glance widgets, ContentProviders, and third-party callbacks. **WorkManager** has
dedicated support (`@HiltWorker` + `HiltWorkerFactory`).

---

## 4. Scoping mistakes and memory leaks

| Mistake | Consequence |
|---|---|
| `@Singleton` class holding an `Activity` context | leaks the Activity forever. Use `@ApplicationContext` |
| Scoping everything `@Singleton` "to be safe" | state shared across screens unexpectedly (a form state holder reused by two screens), memory never freed |
| Stateful class unscoped | each injection site gets a different instance. The "cache" isn't shared |
| Injecting `@ActivityScoped` into a ViewModel | not allowed (ViewModel outlives the Activity). Dagger catches it at compile time |
| Mutable state in a `@Singleton` that's user-specific | data leaks between users after logout! Clear on logout or scope to a user session |

**User session scope:** Hilt has no built-in "logged-in user" component. Options:
- a custom component (`@DefineComponent`) that you create on login and discard on logout,
- clearing singleton caches on logout,
- or keying caches by user ID.

For a medical app, **never** let one user's cached data survive into another user's session.

Rules of thumb:
- **Stateless → unscoped.**
- **Expensive to create or shared state → scope** it to the shortest lifetime that works.
- **Always use `@ApplicationContext`** in singletons.

---

## 5. Testing with Hilt

### Unit tests: no Hilt at all
Constructor injection means you just call constructors with fakes:

```kotlin
val vm = ClinicsViewModel(repo = FakeClinicRepository(), savedStateHandle = SavedStateHandle())
```

### Instrumented / Robolectric tests: replace modules

```kotlin
@Module
@TestInstallIn(components = [SingletonComponent::class], replaces = [RepositoryModule::class])
abstract class FakeRepositoryModule {
    @Binds @Singleton abstract fun bind(fake: FakeAppointmentRepository): AppointmentRepository
}

@HiltAndroidTest
class AppointmentsScreenTest {
    @get:Rule(order = 0) val hilt = HiltAndroidRule(this)
    @get:Rule(order = 1) val compose = createAndroidComposeRule<HiltTestActivity>()

    @Inject lateinit var fakeRepo: FakeAppointmentRepository

    @Before fun setUp() { hilt.inject() }

    @Test fun showsAppointments() {
        fakeRepo.emit(listOf(sampleAppointment))
        compose.setContent { AppointmentsRoute() }
        compose.onNodeWithText("Dr. Sara").assertIsDisplayed()
    }
}
```

- `@TestInstallIn` replaces a module in **all** tests. `@UninstallModules` + `@BindValue` replace
  it per test class.
- You need a custom test runner using `HiltTestApplication`.
- Keep modules **small and focused**, so tests can replace exactly one concern (network, DB, clock).

---

## 6. Alternatives

| Tool | How it works | Pros | Cons |
|---|---|---|---|
| **Manual DI** | hand-written container | no magic, no build cost | boilerplate at scale, manual scoping |
| **Dagger 2** (without Hilt) | compile-time codegen | full control (custom components) | lots of boilerplate on Android |
| **Hilt** | Dagger + Android components | standard, Jetpack integration (ViewModel, WorkManager, Navigation), compile-time safety | Android only (no KMP), annotation processing cost (KSP helps) |
| **Koin** | runtime DSL resolution | simple, KMP support, fast builds | errors at runtime (mitigated by `verify()` tests and the Koin compiler plugin / annotations), small runtime cost |
| **kotlin-inject** | compile-time (KSP), Kotlin-first | KMP support, compile-time safety | smaller ecosystem |
| **Metro** (2025, Zac Sweers) | compiler-plugin DI, Dagger-like semantics | fast, KMP, compile-time safety | young |

For KMP projects (Phase 14), Koin and kotlin-inject/Metro are the usual choices, since Hilt is
Android-only.

---

## 7. Build performance

- Migrate Dagger/Hilt to **KSP** (supported since Dagger 2.48). It's faster than kapt, and kapt is
  in maintenance mode.
- Avoid huge modules that touch every feature. Keep modules per feature.
- Hilt aggregates all modules in the app module (`@HiltAndroidApp`). Changing a binding triggers
  regeneration there. Modularization (file 06) limits the blast radius.

---

## Pitfalls

1. Activity context in singletons.
2. `@Singleton` on everything.
3. User-specific data in singletons that survive logout.
4. Field injection where constructor injection works (only Android framework classes need field
   injection).
5. Giant modules that tests can't replace partially.
6. Injecting dispatchers as `Dispatchers.IO` directly (untestable).
7. Using `EntryPoint`s everywhere as a service locator.
8. Still using kapt for Hilt.

---

## Interview questions

1. What's dependency injection? How does it differ from a service locator?
2. How does Dagger work at compile time? What does it generate?
3. `@Binds` vs `@Provides`?
4. Explain Hilt's component hierarchy and scopes.
5. When should a binding be scoped vs unscoped?
6. How can DI cause memory leaks?
7. How do you pass runtime parameters to an injected class?
8. How do you replace a dependency in an instrumented test?
9. What are multibindings used for?
10. Hilt vs Koin: trade-offs? What would you use for KMP?

---

## Exercises

1. **Component tree.** Draw the Hilt component tree of Pro with every module, binding and scope.
   Flag suspicious scopes (singletons with state, Activity context).
2. **Logout audit.** List every singleton holding user data. Verify that logout clears it (or
   design a user-session scope).
3. **Test replacement.** Replace a repository with a fake in an instrumented test using
   `@TestInstallIn`.
4. **Manual DI.** Implement a tiny app (two screens, one repository) with a hand-written
   `AppContainer`. Then compare it with Hilt's generated code (`build/generated/ksp`).
5. **KSP migration.** If Pro still uses kapt for Hilt, migrate it to KSP and measure clean and
   incremental build times.

---

## Resources (with what you'll learn there)

### Official documentation
- **Dependency injection in Android**: https://developer.android.com/training/dependency-injection
  - DI concepts, manual DI vs Hilt, why constructor injection matters.
- **Manual dependency injection**: https://developer.android.com/training/dependency-injection/manual
  - Building an `AppContainer` by hand. Shows exactly what Hilt automates.
- **Dependency injection with Hilt**: https://developer.android.com/training/dependency-injection/hilt-android
  - Setup, entry points, modules, components and scopes, with a table of component lifetimes.
- **Hilt and Jetpack integrations**: https://developer.android.com/training/dependency-injection/hilt-jetpack
  - `@HiltViewModel`, `@HiltWorker`, Navigation Compose integration.
- **Hilt testing guide**: https://developer.android.com/training/dependency-injection/hilt-testing
  - `@HiltAndroidTest`, `@TestInstallIn`, `@BindValue`, custom test runners.
- **Dagger documentation**: https://dagger.dev/dev-guide/
  - Core Dagger concepts: bindings, components, subcomponents, multibindings, assisted injection.
- **Hilt documentation (dagger.dev/hilt)**: https://dagger.dev/hilt/
  - Deeper Hilt topics: custom components (`@DefineComponent`), entry points, the Gradle plugin,
    and design decisions.
- **Dagger KSP**: https://dagger.dev/dev-guide/ksp
  - Migrating from kapt to KSP, and current limitations.
- **Koin**: https://insert-koin.io/docs/quickstart/kotlin
  - The Koin DSL, scopes, Android and KMP setup, `verify()` for graph checks.

### Articles and talks (search by exact title)
- **"Dependency Injection: a guide for Android"** and **"Hilt: the Android dependency injection
  library"**, Manuel Vivo, *Android Developers* (Medium)
  - Why Hilt was created, how its components map to Android lifecycles, migration from Dagger.
- **"Scoping in Android and Hilt"**, Manuel Vivo, *Android Developers* (Medium)
  - When scoping is needed, the costs of over-scoping, and how scope relates to the component
    hierarchy.
- **"Dagger 2 for Android beginners"** series, Hari Vignesh Jayapalan (Medium)
  - A gentle intro to Dagger's raw concepts. Useful to understand what Hilt hides.
- **"Inversion of Control Containers and the Dependency Injection pattern"**, Martin Fowler
  (martinfowler.com, 2004)
  - The foundational article defining DI vs service locator.
- **"Introducing Metro"**, Zac Sweers (zacsweers.dev)
  - The design of a modern compiler-plugin DI framework for Kotlin Multiplatform.

---

## Checklist

- [ ] I can explain Dagger codegen, bindings, scopes and qualifiers
- [ ] I drew Pro's Hilt graph and fixed suspicious scopes
- [ ] I verified logout clears user data in singletons
- [ ] I replaced a module in an instrumented test
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
