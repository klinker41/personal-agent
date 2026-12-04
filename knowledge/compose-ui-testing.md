---
topic: compose-ui-testing
category: knowledge
tags: [knowledge, compose-ui-testing]
updated_at: 2026-12-04T07:54:56.120873+00:00
compacted_at: 2026-12-04T07:54:56.120873+00:00
confidence: 0.95
---

# Compose UI Testing

## Preview Screenshot Testing

- **Gradle Tasks**: Record AGP Compose preview reference PNGs with
  `:app:updateDebugScreenshotTestDefaultTestSuite` and verify with
  `:app:testDebugScreenshotTestDefaultTestSuite`.
- **Visual Effects**: Screenshot previews render `GraphicsLayer` and chained
  `RenderEffect` blurs directly in reference images.
- **Coil Images**: Provide a `LocalAsyncImagePreviewHandler` returning
  `DataSource.MEMORY_CACHE` results to bypass crossfade animations for
  deterministic renders.

## Test Rules & Robolectric Rendering

- **v2 Compose Rule**: `androidx.compose.ui.test.junit4.createComposeRule` is
  deprecated in favor of
  `androidx.compose.ui.test.junit4.v2.createComposeRule`, which uses
  `StandardTestDispatcher` instead of `UnconfinedTestDispatcher`. Because
  coroutine tasks are queued rather than run immediately, tests relying on
  immediate execution may require explicit synchronization.
- **Animations & Custom Draw**: For indeterminate animations (e.g.,
  `CircularProgressIndicator`), set
  `composeTestRule.mainClock.autoAdvance = false` and flush frames manually
  (`waitForIdle()`, `advanceTimeByFrame()`, `waitForIdle()`) to avoid
  synchronization hangs. Explicitly pump draw frames when verifying custom draw
  or `GraphicsLayer` modifiers, and avoid calling `runOnIdle` inside
  composition.
- **ValueAnimator & Mid-Cycle Frames**: For `ValueAnimator`-driven Compose
  focus pulse effects, verify the highlight draw helper directly at peak and
  trough states rather than stepping frames via Robolectric looper or
  `Choreographer` advancement. When asserting mid-cycle animation frames in
  Robolectric Compose tests, account for Robolectric's capped
  `ShadowValueAnimator` cycle and pause `Choreographer` vsync advancement while
  sampling rendered frames.
- **Pixel Inspection**: Annotate tests with
  `@GraphicsMode(GraphicsMode.Mode.NATIVE)` so `Canvas(bitmap)` rasterizes
  pixels (legacy `ShadowCanvas` returns `0` for `Bitmap.getPixel()`).
- **Lazy Containers**: Compact default viewports keep off-screen `LazyRow` and
  `LazyVerticalGrid` items uncomposed; scroll explicitly before asserting on
  or interacting with off-screen items.
- **String Resources**: Resolve Android strings via
  `ApplicationProvider.getApplicationContext<Application>()` instead of
  `LocalContext` resource calls to satisfy Android Lint's
  `LocalContextGetResourceValueCall` check.

## D-Pad & Focus Testing

- **Touch & Input Mode**: Configure `InstrumentationRegistry` touch-mode state
  in an outer JUnit rule (with `try`/`finally` cleanup for isolation) before
  `ComponentActivity` launches. Enable non-touch focus behavior, D-pad
  traversal, initial focus, and focus rings via `InputMode.Keyboard` (including
  under a touch-mode rule). In Robolectric TV, keyboard, and D-pad focus tests
  with `junit4.v2.createComposeRule`, configure
  `createComposeRule(ComposeUiTestConfig(inputMode = InputMode.Keyboard))`;
  otherwise initial focus requests leave nodes unfocused (`Focused = 'false'`)
  after `waitForIdle()`. Setting `InputMode.Keyboard` on the rule eliminates
  per-test `LaunchedEffect` keyboard-mode overrides.
- **Overlay & Dialog Focus**: Activate trigger buttons and open/close overlays
  or dialogs via D-pad key events (e.g., `Key.DirectionCenter`) or semantics
  actions rather than touch `performClick()` so non-touch focus mode persists
  across open/dismiss cycles.
- **2D Directional Geometry**: Directional focus (e.g., `FocusDirection.Down`)
  resolves geometrically by visual bounds rather than list index; moving down
  from a horizontally offset hero button into a horizontal card row focuses the
  vertically aligned card rather than index `0`.

## Material 3 Slider Bounds

- **Focus Thumb Resizing**: To verify that resizing a `Slider` thumb on focus
  does not shift track bounds, test at a non-midpoint value (symmetric inset
  changes cancel out at 50%) and assert the thumb node's horizontal center
  remains invariant across focus states rather than checking outer `Slider`
  bounds.
- **Sibling Alignment**: When asserting horizontal layout bounds alignment
  between sibling composables and a Material 3 `Slider`, account for the
  thumb's touch-target overhang extending beyond the visual track bounds.
