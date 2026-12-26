# Compose Multiplatform

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** file 01 (KMP), Phase 3 (Compose)

## Why it matters

**Compose Multiplatform (CMP)**, by JetBrains, brings the Compose UI toolkit you already know to
**iOS (stable since May 2025), desktop (JVM) and web (Wasm, beta)**. With KMP + CMP, one team can
ship one codebase across platforms, reusing your **design system skills** (like `newdesign`).
Knowing its strengths and trade-offs lets you make an informed choice between native UIs,
shared UI, Flutter, or React Native.

---

## 1. Architecture and what differs on iOS

```
Your @Composable code (commonMain)
   └── Compose runtime + foundation + material3 (multiplatform artifacts from JetBrains)
         ├── Android: delegates to Jetpack Compose (same artifacts underneath: org.jetbrains.compose → androidx.compose)
         ├── iOS:     Skia (via Skiko) renders into a Metal-backed UIView inside a UIViewController
         ├── Desktop: Skia rendering into a Swing/AWT window (JVM)
         └── Web:     Skia compiled to Wasm rendering into an HTML canvas (Kotlin/Wasm)
```

**On iOS, CMP doesn't use UIKit widgets.** It **draws its own pixels** with Skia (like Flutter).
Consequences:
- **Pixel-identical UI** across platforms, and your custom design system renders exactly the same.
- **Platform behaviors have to be reimplemented** by CMP. JetBrains has done a lot of this:
  - iOS-style scrolling physics and overscroll,
  - text selection and editing menus,
  - VoiceOver accessibility mapping,
  - native-feeling `TextField` input,
  - safe areas and keyboard insets,
  - swipe-back gestures via navigation integration.
  Always **test on real devices**.
- **Performance:**
  - generally smooth (Metal, 120 Hz ProMotion supported),
  - app size increases (Skia + runtime: several MB),
  - first-frame startup is a bit slower than pure SwiftUI,
  - Kotlin/Native compile times are longer than Android builds.

### Setup

```kotlin
// composeApp/build.gradle.kts
plugins {
    alias(libs.plugins.kotlinMultiplatform)
    alias(libs.plugins.androidApplication)
    alias(libs.plugins.composeMultiplatform)      // org.jetbrains.compose
    alias(libs.plugins.composeCompiler)           // org.jetbrains.kotlin.plugin.compose
}
kotlin {
    androidTarget()
    listOf(iosArm64(), iosSimulatorArm64()).forEach { it.binaries.framework { baseName = "ComposeApp"; isStatic = true } }
    jvm("desktop")
    @OptIn(ExperimentalWasmDsl::class) wasmJs { browser() }

    sourceSets {
        commonMain.dependencies {
            implementation(compose.runtime)
            implementation(compose.foundation)
            implementation(compose.material3)
            implementation(compose.components.resources)
            implementation(compose.components.uiToolingPreview)
            implementation(libs.androidx.lifecycle.viewmodel.compose)     // multiplatform
            implementation(libs.androidx.navigation.compose)              // multiplatform (JetBrains-published)
            implementation(libs.coil.compose)                             // Coil 3 multiplatform
            implementation(projects.shared)                               // KMP logic from file 01
        }
        val desktopMain by getting { dependencies { implementation(compose.desktop.currentOs) } }
    }
}
compose.desktop { application { mainClass = "dev.medicalab.MainKt" } }
```

```kotlin
// Entry points
// commonMain
@Composable fun App() { MedicaTheme { AppNavHost() } }

// androidMain
class MainActivity : ComponentActivity() { override fun onCreate(s: Bundle?) { super.onCreate(s); enableEdgeToEdge(); setContent { App() } } }

// iosMain
fun MainViewController(): UIViewController = ComposeUIViewController { App() }
// Swift: struct ComposeView: UIViewControllerRepresentable { func makeUIViewController(context:) -> UIViewController { MainViewControllerKt.MainViewController() } … }

// desktopMain
fun main() = application { Window(onCloseRequest = ::exitApplication, title = "MedicaLab") { App() } }
```

---

## 2. Resources (strings, images and fonts)

```
composeApp/src/commonMain/composeResources/
├── values/strings.xml              ← default (English)
├── values-ar/strings.xml           ← Arabic
├── values-fr/strings.xml           ← French
├── drawable/ic_doctor.xml          ← vector drawables (Android XML vector format) / PNG / SVG (desktop/web)
├── drawable-dark/…                 ← theme qualifiers
├── font/Cairo-Regular.ttf          ← fonts
└── files/terms.html                ← raw files
```

```xml
<!-- values/strings.xml -->
<resources>
    <string name="book_appointment">Book appointment</string>
    <string name="appointments_count">You have %1$d appointments</string>
    <plurals name="slots_left"><item quantity="one">%d slot left</item><item quantity="other">%d slots left</item></plurals>
</resources>
```

```kotlin
import medicalab.composeapp.generated.resources.*          // generated Res class (type-safe accessors)

@Composable
fun BookButton(onClick: () -> Unit) {
    Button(onClick) {
        Icon(painterResource(Res.drawable.ic_doctor), contentDescription = null)
        Text(stringResource(Res.string.book_appointment))
    }
}
val cairo = FontFamily(Font(Res.font.Cairo_Regular))
Text(pluralStringResource(Res.plurals.slots_left, count, count))
// Non-composable: suspend fun getString(Res.string.book_appointment)
```

- **Qualifiers:** language/region (`values-ar`, `values-ar-rEG`), theme (`-dark`), density
  (`-xxhdpi`).
- **RTL:** layouts mirror automatically with `LayoutDirection.Rtl` for Arabic (the same as Android
  Compose). Test with Arabic on iOS too.
- **Alternatives:** moko-resources (older, also generates native iOS resources for SwiftUI use),
  Lyricist (strings as Kotlin code).

---

## 3. Navigation and ViewModels

### ViewModels
The AndroidX `ViewModel`, `viewModelScope`, `SavedStateHandle` (partially), and
`viewModel { }` / `koinViewModel()` work in common code. On iOS, the ViewModel store is tied to
navigation back-stack entries or the root `ComposeUIViewController`.

```kotlin
@Composable
fun AppointmentsRoute(vm: AppointmentsViewModel = koinViewModel(), onOpen: (String) -> Unit) {
    val state by vm.state.collectAsStateWithLifecycle()     // lifecycle-aware on all platforms (lifecycle-runtime-compose KMP)
    AppointmentsScreen(state, onCancel = vm::cancel, onOpen = onOpen)
}
```

### Navigation
- **Navigation Compose (multiplatform)** with **type-safe routes** (`@Serializable` objects/classes),
  the same API as Phase 3, file 08. JetBrains publishes the multiplatform artifacts. **Navigation
  3** (the newer, back-stack-as-state library) is also arriving for multiplatform: check its
  status.

```kotlin
@Serializable object AppointmentsDest
@Serializable data class AppointmentDetailDest(val id: String)

@Composable
fun AppNavHost(nav: NavHostController = rememberNavController()) {
    NavHost(nav, startDestination = AppointmentsDest) {
        composable<AppointmentsDest> { AppointmentsRoute(onOpen = { nav.navigate(AppointmentDetailDest(it)) }) }
        composable<AppointmentDetailDest> { entry -> AppointmentDetailRoute(id = entry.toRoute<AppointmentDetailDest>().id, onBack = nav::navigateUp) }
    }
}
```

- **Alternatives:**
  - **Decompose** (lifecycle-aware components, platform-agnostic, can drive native UIs too),
  - **Voyager** (simple screen-based),
  - **Circuit** (Slack: presenter + UI, Compose-driven architecture).
- **iOS back gesture:** CMP supports the edge swipe-back with Navigation. Verify the behavior and
  animations feel native enough for your users.
- **Deep links:** handled per platform (intent filters on Android, universal links on iOS),
  forwarded to common navigation.

---

## 4. Interop with SwiftUI and UIKit

### Compose inside SwiftUI (the common pattern: a native shell with shared screens)

```swift
import SwiftUI
import ComposeApp

struct DoctorListScreen: UIViewControllerRepresentable {
    func makeUIViewController(context: Context) -> UIViewController { MainViewControllerKt.DoctorListViewController() }
    func updateUIViewController(_ vc: UIViewController, context: Context) {}
}

struct ContentView: View {
    var body: some View {
        TabView {
            DoctorListScreen().ignoresSafeArea(.keyboard).tabItem { Label("Doctors", systemImage: "stethoscope") }
            SettingsView().tabItem { Label("Settings", systemImage: "gear") }        // pure SwiftUI tab
        }
    }
}
```

### Native views inside Compose (maps, video, camera, ads)

```kotlin
// iosMain
@OptIn(ExperimentalForeignApi::class)
@Composable
actual fun ClinicMap(lat: Double, lng: Double, modifier: Modifier) {
    UIKitView(
        factory = { MKMapView().apply { setRegion(MKCoordinateRegionMakeWithDistance(CLLocationCoordinate2DMake(lat, lng), 1000.0, 1000.0), animated = false) } },
        modifier = modifier,
        update = { map -> /* update annotations */ },
    )
}
// androidMain: AndroidView { MapView(it) } or Maps Compose
// commonMain: expect @Composable fun ClinicMap(lat: Double, lng: Double, modifier: Modifier = Modifier)
```

- `UIKitView` / `UIKitViewController` embed UIKit. **Embedding SwiftUI:** wrap it in a
  `UIHostingController`, created on the Swift side and **passed into Kotlin via a factory
  interface** (Kotlin can't reference SwiftUI types directly).

```kotlin
// commonMain/iosMain: a factory the Swift side implements
interface NativeViewFactory { fun createRatingView(rating: Double, onChange: (Double) -> Unit): UIViewController }
// Swift: class IosNativeViewFactory: NativeViewFactory { func createRatingView(...) -> UIViewController { UIHostingController(rootView: RatingView(...)) } }
// Kotlin: UIKitViewController(factory = { factory.createRatingView(rating, onChange) }, modifier = …)
```

- **Interop costs:**
  - z-ordering and clipping limits (native views are layered over or under the Compose canvas),
  - gestures across boundaries,
  - accessibility tree merging,
  - performance in scrolling lists (avoid many interop views in a LazyColumn).

---

## 5. Performance and platform look-and-feel trade-offs

### Shared UI vs native UI
| Factor | Shared UI (CMP) | Native UI per platform (KMP logic only) |
|---|---|---|
| Development speed | **one UI codebase** | two UIs (more effort) |
| Consistency | identical across platforms (brand-first designs) | platform-native conventions |
| Platform feel | needs care (iOS users notice non-native controls, navigation, haptics, fonts) | **native by default** |
| New OS features (Liquid Glass, widgets, Live Activities, App Intents) | through interop, with a delay | immediate |
| Accessibility | good, improving (VoiceOver mapping by CMP) | best (native semantics) |
| App size | + several MB on iOS | minimal |
| Team | Kotlin team can ship iOS | requires iOS expertise |

**Strategies:**
- **Brand-driven design systems** (like MedicaProf's custom `newdesign` design, which is the same
  on both platforms) fit CMP well.
- **Adaptive components:** use platform-appropriate pieces where users expect them (date pickers,
  share sheets, alerts, navigation bars) via expect/actual composables or interop.
- **Hybrid:** native navigation shell + shared screens, or shared UI for content-heavy screens and
  native for platform-specific ones.

### Performance tips
- The same Compose rules apply (stability, `remember`, lazy lists, `derivedStateOf`: Phase 3,
  file 03).
- iOS specifics:
  - test release builds (debug Kotlin/Native is much slower),
  - watch the first composition time,
  - keep images sized (Coil),
  - avoid heavy work on the main thread (`Dispatchers.Default`).
- Desktop: window resizing, mouse and keyboard input, hover states, and scrollbars.

### Comparison with other cross-platform options
| | KMP + native UI | KMP + CMP | Flutter | React Native |
|---|---|---|---|---|
| Language | Kotlin (+ Swift UI) | Kotlin | Dart | TypeScript/JS |
| Rendering | native widgets | Skia (own drawing) | own engine (Impeller) | **native widgets** (new architecture: Fabric, JSI) |
| Incremental adoption in existing native apps | **excellent** | good | possible (add-to-app) | possible (brownfield) |
| Ecosystem maturity for shared UI | — | growing | very mature | very mature |
| Best for | native teams sharing logic | Kotlin teams wanting shared UI | new apps, greenfield teams | web/JS teams |

---

## 6. Sharing a design system across platforms

Port your design system (tokens + components) to `commonMain`:

```kotlin
// commonMain — tokens
@Immutable data class MedicaColors(val primary: Color, val fillMedium: Color, val textPrimary: Color, /* … */)
val LocalMedicaColors = staticCompositionLocalOf<MedicaColors> { error("No MedicaColors provided") }

object MedicaTheme {
    val colors: MedicaColors @Composable @ReadOnlyComposable get() = LocalMedicaColors.current
}

@Composable
fun MedicaTheme(darkTheme: Boolean = isSystemInDarkTheme(), content: @Composable () -> Unit) {
    val colors = if (darkTheme) DarkMedicaColors else LightMedicaColors
    CompositionLocalProvider(LocalMedicaColors provides colors) {
        MaterialTheme(colorScheme = colors.toColorScheme(), typography = medicaTypography(), content = content)
    }
}

// commonMain — component (same API as Android newdesign)
@Composable
fun MedicaPrimaryButton(text: String, onClick: () -> Unit, modifier: Modifier = Modifier, enabled: Boolean = true) {
    Button(onClick, modifier.heightIn(min = 48.dp), enabled, colors = ButtonDefaults.buttonColors(containerColor = MedicaTheme.colors.primary)) {
        Text(text, style = MaterialTheme.typography.labelLarge.copy(fontSize = 16.sp, fontWeight = FontWeight.SemiBold))
    }
}
```

- **What ports easily:**
  - tokens (colors, typography, spacing, shapes),
  - most components built on foundation/material3,
  - shimmer and loading states,
  - `UiStateWrapper`-style patterns.
- **What needs work:**
  - Android-only APIs (`Context`, `R` resources → `Res`, Android `Font` loading, `BackHandler`
    → the multiplatform `BackHandler`/`PredictiveBackHandler`),
  - `sdp`/`ssp`-style libraries (Android-only; you already removed these, good),
  - previews (CMP supports `@Preview` in common code in recent versions, with tooling in Android
    Studio/IntelliJ),
  - fonts (load via `Res.font`).
- **Distribute** as a multiplatform library (Maven with Gradle module metadata). Android apps keep
  using it unchanged, and iOS and desktop gain it.
- **Design tokens as data:** generate token Kotlin files from Figma variables or a JSON
  (Style Dictionary). A single source shared by design and code.
- **Accessibility:** keep semantics (`contentDescription`, roles, `heightIn(min = 48.dp)` touch
  targets), and test font scaling on iOS (Dynamic Type mapping to `fontScale`).

---

## Pitfalls

1. Assuming iOS users accept Android-looking UI (navigation, pickers, alerts, typography).
2. Using Android-only libraries or APIs in `commonMain` UI code.
3. Many interop views in scrolling lists.
4. Judging iOS performance from debug builds.
5. Forgetting RTL and Dynamic Type testing on iOS.
6. Not involving iOS engineers in UX decisions.
7. Large static frameworks without measuring app size impact.

---

## Interview questions

1. How does Compose Multiplatform render on iOS? What are the implications?
2. How do resources and localization work in CMP?
3. How do navigation and ViewModels work across platforms?
4. How do you embed native iOS views in Compose, and Compose in SwiftUI?
5. Shared UI vs native UI: how do you decide for a product?
6. CMP vs Flutter vs React Native: trade-offs?
7. What does it take to port an Android design system to CMP?

---

## Exercises

1. **Port three newdesign components** (e.g., the primary button, a card, and a shimmer/empty state)
   to `commonMain`, with tokens and `MedicaTheme`. Add previews and use them on Android, desktop
   and (if you have a Mac) iOS.
2. **One MedicaLab screen everywhere.** Build the "My appointments" screen (shared ViewModel from
   file 01) in CMP and run it on Android, desktop and the iOS simulator. Test Arabic RTL and large
   fonts.
3. **SwiftUI inside Compose.** Embed a SwiftUI view (e.g., a native rating control or a
   `ShareLink` sheet) inside a Compose screen via a factory interface and `UIKitViewController`.
4. **Decision memo.** Write a one-page memo: "Should MedicaProf's iOS app use CMP for UI or SwiftUI
   with shared KMP logic?" Use the trade-off table, and include risks and a pilot plan.

---

## Resources (with what you'll learn there)

### Official documentation
- **Compose Multiplatform docs**: https://www.jetbrains.com/help/kotlin-multiplatform-dev/compose-multiplatform.html
  - Setup, platform specifics (iOS, desktop, web), and lifecycle.
- **Compose Multiplatform: resources**: https://www.jetbrains.com/help/kotlin-multiplatform-dev/compose-multiplatform-resources.html
  - Resource directories, qualifiers, the generated `Res` class, plurals, and fonts.
- **Navigation in CMP**: https://www.jetbrains.com/help/kotlin-multiplatform-dev/compose-navigation.html and **ViewModel in CMP**: https://www.jetbrains.com/help/kotlin-multiplatform-dev/compose-viewmodel.html
  - Type-safe navigation and ViewModels in common code.
- **iOS integration (SwiftUI/UIKit interop)**: https://www.jetbrains.com/help/kotlin-multiplatform-dev/compose-swiftui-integration.html and https://www.jetbrains.com/help/kotlin-multiplatform-dev/compose-uikit-integration.html
  - `ComposeUIViewController`, `UIKitView`, and embedding SwiftUI via `UIHostingController`.
- **Compose Multiplatform GitHub + releases / "What's new"**: https://github.com/JetBrains/compose-multiplatform
  - Release notes (iOS stability, accessibility, performance), and samples.
- **Kotlin/Wasm**: https://kotlinlang.org/docs/wasm-overview.html
  - Web target status and browser support.

### Samples and libraries
- **JetBrains samples**: KotlinConf app (https://github.com/JetBrains/kotlinconf-app), and Compose Multiplatform examples in the repo
  - Production-grade CMP apps shipped to both stores.
- **Decompose**: https://arkivanov.github.io/Decompose/ · **Voyager**: https://voyager.adriel.cafe/ · **Circuit**: https://slackhq.github.io/circuit/
  - Alternative navigation and architecture libraries for multiplatform.
- **Coil 3**: https://coil-kt.github.io/coil/ · **Koin Compose Multiplatform**: https://insert-koin.io/docs/reference/koin-compose/compose/
  - Images and DI in CMP.

### Articles and talks (search by exact title)
- **"Compose Multiplatform for iOS Is Stable and Production-Ready"**, JetBrains blog (May 2025)
  - What reached stability, performance numbers, and remaining gaps.
- **"Compose Multiplatform 1.8 / 1.9 What's New"**, JetBrains blog
  - Recent features (VoiceOver improvements, iOS text input, previews in common code).
- **"Flutter vs React Native vs Kotlin Multiplatform"** / **"Choosing a cross-platform framework in 2025"**, engineering blogs and conference talks
  - Comparisons from teams that evaluated all three.
- **"Building a design system with Compose Multiplatform"**, talks at KotlinConf / droidcon
  - Porting tokens and components, and adaptive platform components.

---

## Checklist

- [ ] I understand how CMP renders on each platform
- [ ] I ported three design system components to commonMain
- [ ] A MedicaLab screen runs on Android, desktop and iOS
- [ ] I embedded native views both ways
- [ ] I can argue shared vs native UI for a product

## My notes

_Write your 5-line summary here after finishing the file._
