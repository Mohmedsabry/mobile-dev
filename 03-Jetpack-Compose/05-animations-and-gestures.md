# Animations and Gestures

> **Status:** ✅ Written in full · **Time:** ~5 hours · **Prerequisites:** files 01–04

## Why it matters

Polish separates good apps from great ones. Motion explains changes (where did that item go?),
and gestures make interactions feel natural. But animations must:
- run in the **layout/draw phases** (not recompose every frame),
- respect **Reduce Motion** (your accessibility feature),
- be **interruptible**,
- never block the main thread.

---

## 1. Choosing an animation API

```
Animating a value based on state?            → animate*AsState
Several values changing with one state?      → updateTransition
Showing / hiding content?                    → AnimatedVisibility
Swapping content based on state?             → AnimatedContent (or Crossfade)
Animating size changes of a container?       → Modifier.animateContentSize()
List item insert/remove/reorder?             → Modifier.animateItem() in lazy lists
Shared element between screens?              → SharedTransitionLayout + sharedElement()
Coroutine-driven / gesture-driven / custom?  → Animatable
Infinite (loading, pulse)?                   → rememberInfiniteTransition
```

---

## 2. Value animations

```kotlin
val alpha by animateFloatAsState(
    targetValue = if (visible) 1f else 0f,
    animationSpec = tween(durationMillis = 300, easing = FastOutSlowInEasing),
    label = "alpha",                  // shows up in Animation Preview / inspector
)
Box(Modifier.graphicsLayer { this.alpha = alpha })   // read in draw phase → no recomposition
```

Available for `Float`, `Dp`, `Color`, `Size`, `Offset`, `IntOffset`, `Int`, and any type with a
`TwoWayConverter` (`animateValueAsState`).

### Animation specs

| Spec | Behavior | Use |
|---|---|---|
| `spring(dampingRatio, stiffness)` | physics-based, **default**, handles interruptions smoothly (keeps velocity) | most UI motion |
| `tween(duration, delay, easing)` | fixed duration with an easing curve | fades, coordinated sequences |
| `keyframes { }` | values at specific times | complex choreography |
| `snap()` | jumps immediately | disabling animation (reduce motion!) |
| `infiniteRepeatable` / `repeatable` | loops | loaders, pulses |

Springs are preferred because they **preserve velocity when interrupted**. If the target changes
mid-animation, the motion continues naturally instead of restarting.

---

## 3. Transitions

```kotlin
enum class CardState { Collapsed, Expanded }

val transition = updateTransition(targetState = state, label = "card")
val height by transition.animateDp(label = "height") { if (it == CardState.Expanded) 240.dp else 80.dp }
val corner by transition.animateDp(label = "corner") { if (it == CardState.Expanded) 0.dp else 16.dp }
val color by transition.animateColor(label = "color") {
    if (it == CardState.Expanded) MaterialTheme.colorScheme.primaryContainer else MaterialTheme.colorScheme.surface
}
```

All values animate together, in sync. Use `transition.AnimatedVisibility` and
`transition.AnimatedContent` to coordinate child animations.

---

## 4. Content animations

```kotlin
AnimatedVisibility(
    visible = showBanner,
    enter = fadeIn() + expandVertically(),
    exit = fadeOut() + shrinkVertically(),
) { OfflineBanner() }

AnimatedContent(
    targetState = uiState,
    transitionSpec = { fadeIn(tween(200)) togetherWith fadeOut(tween(200)) },
    contentKey = { it::class },            // only animate when the TYPE of state changes
    label = "content",
) { state ->
    when (state) {
        is UiState.Loading -> Shimmer()
        is UiState.Loaded -> Content(state.data)
        is UiState.Error -> ErrorView(state.message)
    }
}
```

Use `contentKey` so data updates within the same state don't trigger a cross-fade.
`Modifier.animateContentSize()` animates size changes (expand/collapse text). Put it **before**
size-affecting modifiers that should animate.

---

## 5. `Animatable`: imperative, coroutine-based

```kotlin
val offsetX = remember { Animatable(0f) }

LaunchedEffect(shake) {
    if (shake) {
        offsetX.animateTo(
            targetValue = 0f,
            animationSpec = keyframes {
                durationMillis = 400
                -20f at 50; 20f at 100; -15f at 150; 15f at 200; 0f at 400
            },
        )
    }
}
Box(Modifier.offset { IntOffset(offsetX.value.roundToInt(), 0) })   // layout-phase read
```

`Animatable` features:
- `animateTo`, `snapTo` (instant), `animateDecay` (fling with velocity), `stop()`,
- `updateBounds(lower, upper)`,
- calling `animateTo` again **cancels** the running animation (mutually exclusive), keeping
  velocity,
- it's the building block for gesture-driven animations.

---

## 6. Gestures

### Levels of gesture APIs

| Level | API | Use |
|---|---|---|
| High | `clickable`, `combinedClickable` (long press, double tap), `toggleable`, `selectable` | buttons, rows: includes semantics + ripple |
| Mid | `draggable`, `scrollable`, `transformable`, `anchoredDraggable`, `swipeToDismiss` | 1D drag, custom scroll, pinch-zoom, snapping |
| Low | `pointerInput { detectTapGestures / detectDragGestures / awaitEachGesture { } }` | fully custom |

**Prefer high-level APIs.** They add accessibility semantics (role, click action) automatically.
With `pointerInput`, you must add semantics yourself (as you did in `AppStepSlider`'s `StepTrack`).

### `pointerInput` basics

```kotlin
Modifier.pointerInput(Unit) {            // key: restart the gesture detector when the key changes
    detectHorizontalDragGestures(
        onDragStart = { offset -> … },
        onHorizontalDrag = { change, dragAmount ->
            change.consume()             // stop parents (e.g. a pager) from also handling it
            onDrag(dragAmount)
        },
        onDragEnd = { … },
    )
}
```

- The **key** matters: if the lambda captures values that change, use them as keys or
  `rememberUpdatedState`. Otherwise you get the same stale-capture bug as with `LaunchedEffect`.
- **Consumption:** pointer events go from child to parent. Consume to claim the gesture.
- **Touch slop:** drags start after the finger moves ~8dp, to separate taps from drags.

### `anchoredDraggable`: snapping between positions

For swipe-to-reveal actions, bottom sheets, toggles and step sliders:

```kotlin
enum class Reveal { Closed, Open }
val density = LocalDensity.current
val state = remember {
    AnchoredDraggableState(initialValue = Reveal.Closed)
}
SideEffect {
    state.updateAnchors(DraggableAnchors {
        Reveal.Closed at 0f
        Reveal.Open at with(density) { -120.dp.toPx() }
    })
}
Box(
    Modifier
        .offset { IntOffset(state.requireOffset().roundToInt(), 0) }
        .anchoredDraggable(state, Orientation.Horizontal)
)
```

(The `AnchoredDraggableState` constructor and fling behavior parameters have changed across
Foundation versions. Check the current docs.)

### Nested scrolling

`Modifier.nestedScroll(connection)` lets parents react to children's scrolling. It's used for
collapsing toolbars (`TopAppBarScrollBehavior`) and pull-to-refresh. Implement
`NestedScrollConnection.onPreScroll`/`onPostScroll` to consume part of a scroll.

---

## 7. Shared element transitions and navigation animations

```kotlin
SharedTransitionLayout {
    NavHost(navController, startDestination = DoctorsRoute) {
        composable<DoctorsRoute> {
            DoctorsList(onClick = { navController.navigate(DoctorRoute(it.id)) },
                sharedScope = this@SharedTransitionLayout, animatedScope = this)
        }
        composable<DoctorRoute> { … }
    }
}

// inside the list item and the details screen:
with(sharedScope) {
    AsyncImage(model = doctor.photo, contentDescription = null,
        modifier = Modifier.sharedElement(
            rememberSharedContentState(key = "photo-${doctor.id}"),
            animatedVisibilityScope = animatedScope,
        ))
}
```

- `sharedElement`: the same content morphs (an image).
- `sharedBounds`: different content in the same bounds (a card becoming a screen).
- Navigation Compose supports `enterTransition`/`exitTransition`/`popEnterTransition` per
  destination.
- **Predictive back** (Android 14+): the back gesture previews the previous screen. Navigation
  Compose 2.8+ supports it with animated transitions (file 08).

---

## 8. Reduce motion and accessibility

Users with vestibular disorders can get sick from motion. Android's **Remove animations**
setting sets the animator duration scale to 0. Compose animations **don't automatically** follow
it in all cases (Compose reads `ANIMATOR_DURATION_SCALE` through `MotionDurationScale`, which
covers `animate*`/`Animatable` durations, but custom loops and springs may still move).

Your design system has `LocalReduceMotion` + `ProvideReduceMotion`. Use it consistently:

```kotlin
val reduceMotion = LocalReduceMotion.current
val spec: AnimationSpec<Float> = if (reduceMotion) snap() else spring()
val scale by animateFloatAsState(if (pressed) 0.95f else 1f, spec, label = "press")
```

Rules:
- replace movement with **fades** or instant changes,
- stop **infinite** animations (shimmer → static placeholder, marquee → wrap text, as you did in
  `DoctorCard`),
- never convey information **only** through motion.

---

## 9. Performance rules for animation

1. Read animated values in **layout or draw** lambdas: `offset { }`, `graphicsLayer { }`,
   `drawBehind { }`.
2. Animate `graphicsLayer` properties (alpha, scale, translation, rotation). They're done by
   RenderThread without re-layout.
3. Avoid animating layout size every frame for big subtrees. Prefer `scale` in `graphicsLayer`
   when the visual is the same.
4. Use `label`s and the **Animation Preview** in Android Studio to inspect timing.
5. Test animations with `composeTestRule.mainClock.autoAdvance = false` and
   `advanceTimeBy()` (Phase 6).

---

## Pitfalls

1. Reading animated values in composition (`alpha(animatedAlpha)` is OK-ish, `offset(x = value.dp)`
   isn't): recomposition every frame.
2. `tween` everywhere: interruptions restart the motion abruptly. Prefer springs.
3. `pointerInput(Unit)` capturing changing values (stale callbacks).
4. Custom gestures without semantics (TalkBack users can't use them).
5. Infinite animations ignoring reduce motion.
6. `AnimatedContent` without `contentKey`, cross-fading on every data change.
7. Not consuming pointer events → both a child and its parent pager react.

---

## Interview questions

1. How do you choose between `animate*AsState`, `updateTransition`, `AnimatedContent` and
   `Animatable`?
2. Why are springs the default? What happens on interruption with tween vs spring?
3. How do you animate without recomposing every frame?
4. What's the difference between `clickable` and `pointerInput { detectTapGestures }` regarding
   accessibility?
5. What's `anchoredDraggable` for?
6. How do pointer event consumption and nested scrolling work?
7. How do shared element transitions work in Compose?
8. How do you respect Reduce Motion?

---

## Exercises

1. **Step slider v2.** Rebuild `AppStepSlider`'s `StepTrack` with `anchoredDraggable` (one anchor
   per step). Compare code size, feel and semantics with your `pointerInput` version.
2. **Shared element.** Add a shared element transition for the doctor photo from the doctors list
   to doctor details in a scratch copy of the patient app.
3. **Shake on error.** Implement a shake animation on invalid form submit with `Animatable` +
   keyframes. Respect reduce motion (just change the border color).
4. **Animation audit.** List all infinite animations in both apps (shimmer, marquee, loaders) and
   make each respect `LocalReduceMotion`.
5. **Swipe to reveal.** Build a swipe-to-reveal "Cancel appointment" action with
   `anchoredDraggable`, and add a custom accessibility action for TalkBack users.

---

## Resources (with what you'll learn there)

### Official documentation
- **Animations in Compose (overview + choose an API)**: https://developer.android.com/develop/ui/compose/animation/introduction
  - The official decision diagram for picking an animation API, with examples of each.
- **Animation specs and customization**: https://developer.android.com/develop/ui/compose/animation/customize
  - spring/tween/keyframes/repeatable.
  - Easing curves and `TwoWayConverter` for custom types.
- **Value-based animations**: https://developer.android.com/develop/ui/compose/animation/value-based
  - `animate*AsState`, `updateTransition`, `rememberInfiniteTransition`, `Animatable`.
- **Shared element transitions**: https://developer.android.com/develop/ui/compose/animation/shared-elements
  - `SharedTransitionLayout`, `sharedElement` vs `sharedBounds`.
  - Integration with Navigation, and common issues.
- **Gestures and pointer input**: https://developer.android.com/develop/ui/compose/touch-input/pointer-input
  - The gesture API levels, `pointerInput`, consumption.
  - Drag, swipe, transform, and nested scrolling.
- **Drag, swipe, and fling (anchoredDraggable)**: https://developer.android.com/develop/ui/compose/touch-input/pointer-input/drag-composables
  - Dragging composables and using `anchoredDraggable`.
- **Quick guide to animations in Compose**: https://developer.android.com/develop/ui/compose/animation/quick-guide
  - Ready-made recipes, plus performance tips such as preferring `graphicsLayer`.
- **Material motion guidelines**: https://m3.material.io/styles/motion/overview
  - Durations, easing tokens, transition patterns (container transform, shared axis, fade
    through).

### Articles and talks (search by exact title)
- **"Animations in Jetpack Compose"**, Doris Liu, Android Dev Summit 2021 (Compose animation lead)
  - The design of the animation APIs, why springs are the default, and how interruption works.
- **"Shared element transitions in Jetpack Compose"**, Rebecca Franks, *Android Developers*
  (Medium)
  - Step-by-step shared elements with navigation, plus tips for images and text.
- **"Jetpack Compose gestures: pointer input deep dive"**, *ProAndroidDev* (Medium)
  - `awaitPointerEventScope`, event passes (Initial, Main, Final), consumption details.
- **"Designing safer web animation for motion sensitivity"**, A List Apart
  - Why reduce motion matters medically, and which animations are risky (parallax, zoom, spin).
  - Web-focused but universally applicable.

---

## Checklist

- [ ] I can choose the right animation API for any case
- [ ] I rebuilt the step slider with anchoredDraggable
- [ ] I implemented a shared element transition
- [ ] All my infinite animations respect reduce motion
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
