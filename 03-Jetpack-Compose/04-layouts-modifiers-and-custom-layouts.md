# Layouts, Modifiers and Custom Layouts

> **Status:** ✅ Written in full · **Time:** ~6 hours · **Prerequisites:** files 01–03

## Why it matters

Real designs (like your Figma screens) need layouts that `Row`/`Column` can't express directly:
- a label and value that stack when they don't fit (your `DetailsCard`),
- a slider thumb positioned by a fraction,
- a header that collapses,
- chips that wrap,
- layouts that adapt to foldables.

If you know the measure/layout protocol, you can build all of these correctly and efficiently,
and debug "why is this 0 dp tall / clipped / overflowing" in minutes.

---

## 1. The layout model: constraints down, sizes up, placement

Compose layout is a **single pass** over the tree:

```
Parent:  "Here are your Constraints (minW..maxW, minH..maxH)"
   ▼
Child:   measures its own children, picks a size WITHIN the constraints
   ▲
Child:   "I am 120 × 48"
Parent:  decides where to place each child (x, y), then reports its own size
```

`Constraints` = `minWidth, maxWidth, minHeight, maxHeight` (in px). `maxWidth` may be
`Constraints.Infinity` (inside a horizontal scroll).

**Rules:**
- A child **must** return a size within the constraints (Compose coerces it otherwise).
- Each child can be measured **only once per layout pass**. Measuring twice throws. That's why
  Compose is fast (Views measured multiple times, which was exponential in nested weights).
- If you need information before measuring (for example the widest child's natural width), use
  **intrinsic measurements**.

### Bounded vs unbounded

```kotlin
Column(Modifier.verticalScroll(rememberScrollState())) {
    LazyColumn { … }   // 💥 crash: maxHeight is Infinity inside a vertical scroll
}
```

`fillMaxHeight()` inside an unbounded parent does nothing (there's no max to fill).

---

## 2. Modifiers: order matters

A modifier chain is applied **from left to right (outer to inner)**. Each modifier wraps the next.

```kotlin
Box(
    Modifier
        .padding(16.dp)          // outer: space OUTSIDE the background
        .background(Color.Red)   // red area excludes that 16dp
        .clickable { }           // ripple + touch area = red area
        .padding(8.dp)           // inner: space INSIDE the red area
)
```

Swap `.clickable` and `.padding(16.dp)` and the touch area changes. Common order rules:
- **size/padding before background/border** to control what's painted,
- **clip before background** for rounded shapes: `.clip(shape).background(color)` (or use
  `background(color, shape)`),
- **clickable after clip** so the ripple respects the shape,
- **`semantics` and `testTag`** anywhere, but consistently.

### Size modifiers

| Modifier | Effect on constraints |
|---|---|
| `size(48.dp)` | min = max = 48 (but coerced into the parent's constraints) |
| `requiredSize(48.dp)` | forces 48 even if the parent says less (overflows, centered) |
| `width(…)`, `height(…)` | fixes one dimension |
| `heightIn(min = 52.dp)` | lower bound only: **grows with content**. The fix for large-text layouts |
| `widthIn(max = 280.dp)` | upper bound |
| `fillMaxWidth(fraction)` | min = max = maxWidth × fraction |
| `wrapContentSize(align, unbounded)` | lets the content be its natural size (and optionally overflow) |
| `defaultMinSize` | min size only if the incoming min is 0 |
| `aspectRatio(16f/9f)` | derives one dimension from the other |
| `weight(1f)` (RowScope/ColumnScope) | shares the remaining space proportionally |

### `weight` details (your recent bugs)

In a `Row`, children **without** weight are measured **first** with the remaining width. Weighted
children then share what's left. So:
- an unweighted `Text` with a long title takes everything, and weighted siblings get zero width
  (vertical letters!),
- `weight(1f, fill = false)` lets a child be *up to* its share but smaller if its content is
  smaller.

---

## 3. Intrinsic measurements

They let a parent ask a child "how big would you be?" **before** measuring:

```kotlin
Row(Modifier.height(IntrinsicSize.Min)) {          // row as tall as the tallest child's min height
    Text("Left", Modifier.weight(1f))
    VerticalDivider(Modifier.fillMaxHeight())       // divider matches the row height
    Text("Right side with\ntwo lines", Modifier.weight(1f))
}
```

`IntrinsicSize.Min`/`Max` call `minIntrinsicHeight`/`maxIntrinsicHeight` on children. They're
convenient but **more expensive** (an extra pass through the subtree), and lazy lists don't support
them. Use them sparingly in lists.

---

## 4. Custom layouts with `Layout`

When no combination of Row/Column/Box fits, write a `Layout`:

```kotlin
/** Label and value on one line; value stacks below the label when they don't fit. */
@Composable
fun LabelValue(label: @Composable () -> Unit, value: @Composable () -> Unit, modifier: Modifier = Modifier,
               gap: Dp = 8.dp) {
    Layout(contents = listOf(label, value), modifier = modifier) { (labelM, valueM), constraints ->
        val gapPx = gap.roundToPx()
        val loose = constraints.copy(minWidth = 0, minHeight = 0)
        // Ask how wide they'd like to be on one line (intrinsics, no measuring yet)
        val labelW = labelM.first().maxIntrinsicWidth(constraints.maxHeight)
        val valueW = valueM.first().maxIntrinsicWidth(constraints.maxHeight)
        val fits = labelW + gapPx + valueW <= constraints.maxWidth

        if (fits) {
            val l = labelM.first().measure(loose)
            val v = valueM.first().measure(loose.copy(maxWidth = constraints.maxWidth - l.width - gapPx))
            val h = maxOf(l.height, v.height)
            layout(constraints.maxWidth, h) {
                l.placeRelative(0, 0)
                v.placeRelative(constraints.maxWidth - v.width, 0)   // end-aligned; mirrors in RTL
            }
        } else {
            val l = labelM.first().measure(loose)
            val v = valueM.first().measure(loose)
            layout(constraints.maxWidth, l.height + v.height) {
                l.placeRelative(0, 0)
                v.placeRelative(0, l.height)
            }
        }
    }
}
```

That's the `DetailsCard` row from your accessibility work, rewritten as a custom layout instead of
`BoxWithConstraints` + `TextMeasurer`. It's cheaper (no subcomposition), and it works for any
content, not just text.

### Key APIs
- `measurable.measure(constraints)`: returns a `Placeable` (width, height).
- `layout(width, height) { placeable.place(x, y) }`: reports the size and places the children.
- **`placeRelative`** mirrors in RTL. **`place`** doesn't. Use `placeRelative` by default.
- `Modifier.layout { measurable, constraints -> … }` gives a single-child custom layout as a
  modifier.
- `MeasurePolicy` can also implement intrinsics for your layout (override `minIntrinsicWidth` etc.)
  so parents using `IntrinsicSize` work.

### `SubcomposeLayout` and `BoxWithConstraints`

They **compose content during layout**, so content can depend on measured sizes or constraints.
Powerful, but each use costs extra composition work and prevents some optimizations. Use them
when the **content itself** differs by size (show 2 columns vs 1). Avoid them for things a custom
`Layout` can do.

### Lookahead

`LookaheadScope` computes a target layout ahead of time, used by shared element transitions and
`animateBounds`. It's an advanced topic. Know that it exists.

---

## 5. Custom modifiers with `Modifier.Node`

The old `composed { }` API is **discouraged** because it composes per use and isn't skippable. The
modern way is `Modifier.Node`:

```kotlin
// 1. The factory function users call
fun Modifier.shimmer(color: Color): Modifier = this then ShimmerElement(color)

// 2. Element: immutable, compared with equals; creates/updates the node
private data class ShimmerElement(val color: Color) : ModifierNodeElement<ShimmerNode>() {
    override fun create() = ShimmerNode(color)
    override fun update(node: ShimmerNode) { node.color = color }
}

// 3. Node: long-lived, holds state, implements behaviors (draw, layout, pointer, semantics…)
private class ShimmerNode(var color: Color) : Modifier.Node(), DrawModifierNode {
    private val progress = Animatable(0f)

    override fun onAttach() {
        coroutineScope.launch {                         // node has its own scope
            progress.animateTo(1f, infiniteRepeatable(tween(1_200), RepeatMode.Restart))
        }
    }

    override fun ContentDrawScope.draw() {
        drawContent()
        val x = size.width * progress.value
        drawRect(Brush.linearGradient(listOf(Color.Transparent, color, Color.Transparent),
            start = Offset(x - 200f, 0f), end = Offset(x, size.height)))
    }
}
```

Node interfaces:
- `LayoutModifierNode` (measure/place)
- `DrawModifierNode`
- `PointerInputModifierNode`
- `SemanticsModifierNode`
- `GlobalPositionAwareModifierNode`
- `CompositionLocalConsumerModifierNode` (read locals)
- `ObserverModifierNode`, `DelegatingNode` (compose several nodes)

Nodes are **reused** across recompositions (only `update` runs). That's why they're much
cheaper than `composed`.

---

## 6. Adaptive layouts

- **Window size classes:** `currentWindowAdaptiveInfo().windowSizeClass` (Compact < 600dp,
  Medium 600–840dp, Expanded > 840dp width). Base layout decisions on the **window**, not the
  device.
- **Canonical layouts:** list-detail (`ListDetailPaneScaffold`), supporting pane, feed. The
  Material 3 adaptive library implements them.
- **NavigationSuiteScaffold** switches between a bottom bar, a navigation rail and a drawer by size
  class.
- **Foldables:** `WindowInfoTracker` reports fold position and posture (tabletop/book). Avoid
  putting content across the hinge.
- **Insets:** use `WindowInsets` (`systemBars`, `ime`, `displayCutout`) with
  `Modifier.windowInsetsPadding` or Scaffold's `contentWindowInsets`. Since **Android 15
  (targetSdk 35), edge-to-edge is enforced**, so your app must handle insets correctly.

---

## 7. Text layout essentials

- `Text` measures with `TextLayoutResult` (line count, overflow, glyph positions):
  `onTextLayout = { result -> hasOverflow = result.hasVisualOverflow }`.
- `TextMeasurer` (`rememberTextMeasurer()`) measures text outside composition, for Canvas
  drawing or fit decisions.
- `maxLines`, `overflow = TextOverflow.Ellipsis`, `softWrap`.
- `LineBreak.Heading`/`Paragraph`, `Hyphens.Auto`: better line breaking for long words. Useful for
  French and German.
- `autoSize` (`TextAutoSize.StepBased`, Compose 1.8+): shrinks text to fit. Use it rarely, because
  it fights the user's font-size preference.
- Fonts: downloadable Google Fonts, `FontFamily` with weights, variable fonts.

---

## Pitfalls

1. Modifier order mistakes (padding vs background vs clickable).
2. Unweighted text in a Row starving weighted siblings.
3. Fixed `height()` around text. Use `heightIn(min =)`.
4. Nested same-direction scrollables.
5. `IntrinsicSize` inside big lists.
6. `BoxWithConstraints`/`SubcomposeLayout` where a `Layout` would do.
7. `composed { }` modifiers in new code.
8. `place` instead of `placeRelative` (broken RTL).
9. Ignoring insets with Android 15's enforced edge-to-edge.
10. Using screen size instead of window size classes.

---

## Interview questions

1. Explain Compose's layout protocol. Why can a child be measured only once?
2. Why does modifier order matter? Give an example with padding and background.
3. How does `weight` work in a Row? What happens to unweighted siblings?
4. What are intrinsic measurements, and what do they cost?
5. When would you write a custom `Layout`? Walk through measure and place.
6. `place` vs `placeRelative`?
7. Why is `Modifier.Node` preferred over `composed {}`?
8. When is `SubcomposeLayout` justified?
9. How do you build adaptive layouts? What are window size classes?
10. What changed with edge-to-edge in Android 15?

---

## Exercises

1. **Rewrite `DetailsCard`'s row** with the custom `Layout` above. Compare recomposition and
   performance with the `BoxWithConstraints` version, and test it at font scale 2.0 in EN and AR.
2. **Flow chips.** Use `FlowRow` (foundation) for language chips, then write your own simple flow
   layout with `Layout` to understand it.
3. **Modifier.Node.** Implement the shimmer modifier and replace a `composed` or `ShimmerBlock`
   implementation in a scratch copy. Measure allocation with the memory profiler.
4. **Adaptive list-detail.** Build doctors list + doctor details with `ListDetailPaneScaffold`.
   Test on a tablet emulator and a foldable emulator.
5. **Insets audit.** Target SDK 35 in a branch of the patient app and fix every screen whose content
   goes under the system bars or keyboard.

---

## Resources (with what you'll learn there)

### Official documentation
- **Compose layout basics**: https://developer.android.com/develop/ui/compose/layouts/basics
  - Standard layouts, the single-pass measurement model, constraints, and how slot APIs work.
- **Custom layouts**: https://developer.android.com/develop/ui/compose/layouts/custom
  - `Layout` and `Modifier.layout` with step-by-step examples.
  - Placing children, custom alignment lines.
- **Intrinsic measurements**: https://developer.android.com/develop/ui/compose/layouts/intrinsic-measurements
  - `IntrinsicSize.Min/Max` with the divider example.
  - Implementing intrinsics in custom layouts.
- **Constraints and modifier order**: https://developer.android.com/develop/ui/compose/layouts/constraints-modifiers
  - Excellent diagrams of how each size modifier changes constraints, and why order matters.
- **Create custom modifiers (Modifier.Node)**: https://developer.android.com/develop/ui/compose/custom-modifiers
  - The three parts (factory, element, node).
  - Node interfaces, coroutines in nodes, and why `composed` is discouraged.
- **Adaptive layouts / window size classes**: https://developer.android.com/develop/ui/compose/layouts/adaptive
  - Size classes, canonical layouts, the Material 3 adaptive scaffolds and navigation suite.
- **Edge-to-edge in Compose**: https://developer.android.com/develop/ui/compose/layouts/insets
  - WindowInsets types, padding modifiers, IME handling.
  - The Android 15 enforcement.
- **Flow layouts**: https://developer.android.com/develop/ui/compose/layouts/flow
  - `FlowRow`/`FlowColumn` configuration and item weights.

### Articles and talks (search by exact title)
- **"Deep dive into Jetpack Compose layouts"**, Google I/O 2022 (Jakub Kozak/Romain Guy era Compose
  team)
  - Constraints, measurement and placement visually explained.
  - Building a custom layout live.
- **"Compose Modifiers deep dive"**, Leland Richardson, Android Dev Summit 2022
  - Why `Modifier.Node` exists, performance numbers vs `composed`, and how modifier chains are
    stored.
- **"Custom layouts, measuring policies, and BoxWithConstraints in Jetpack Compose"**, Jorge
  Castillo (jorgecastillo.dev)
  - Clear examples of `Layout`, intrinsics and when subcomposition is needed.
- **"Jetpack Compose: Layouts and Modifiers"** series, *ProAndroidDev* (Medium)
  - Many practical custom layout examples (staggered grids, circular layouts).
- **"Insets: Compose edition"**, Chris Banes (chrisbanes.me)
  - How `WindowInsets` work in Compose, consumption, nested scaffolds.

---

## Checklist

- [ ] I can explain constraints and single-pass measurement
- [ ] I wrote a custom Layout with intrinsics and RTL-correct placement
- [ ] I wrote a Modifier.Node modifier
- [ ] I built an adaptive list-detail screen
- [ ] I answered all interview questions without notes

## My notes

_Write your 5-line summary here after finishing the file._
