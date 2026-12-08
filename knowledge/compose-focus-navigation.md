---
topic: compose-focus-navigation
category: knowledge
tags: [knowledge, compose-focus-navigation]
updated_at: 2026-12-08T07:03:31.022651+00:00
compacted_at: 2026-12-07T07:38:23.954011+00:00
compacted_bullets: 42
confidence: 0.95
---

# Knowledge: Compose Focus & Navigation

## Focus & Click Indication, Scaling & Clipping

- **Custom `LocalIndication` placement**: Provide custom `LocalIndication`
  (e.g., D-pad/TV focus rings) inside `MaterialTheme`'s content lambda, not
  wrapping `MaterialTheme` (which unconditionally overrides it with ripple).
  When pairing a custom focus ring modifier (e.g., `focusOutline`) with
  `Modifier.clickable`, pass an explicit `ripple()` `indication` so Compose's
  default indication does not draw a duplicate ring.
- **Gate focus and press visuals by input mode**: Gate focus/press visuals (TV
  scale, border, halo, sheen, press effects) on
  `LocalIsTelevision || LocalInputModeManager.current.inputMode !=
InputMode.Touch`
  instead of focus state alone, showing highlights for TV and keyboard
  navigation while preventing programmatic pane focus from showing TV highlights
  on touchscreens.
- **Draw-phase vs. scale-up focus visuals**: Prefer draw-phase overlays (border
  halo, gradient sheen) over layout-layer scaling to avoid vertical
  `BringIntoView` scroll bounce during horizontal row traversal, and hoist
  static `Shape` instances outside draw modifiers to prevent per-frame
  allocations. When using scale-up `FocusIndication`, use `TraversableNode` to
  prevent nested focusables from compounding scale transforms.
- **TV/D-pad press feedback**:
  - Pair a fast press-in (~75 ms) with a brief minimum hold (~110 ms) and
    non-bouncing release so rapid remote clicks register visually before
    navigation or playback transitions.
  - On scale-lifted focused items, avoid scaling below `1.0f` resting size;
    retain ~50% of the focus lift on press (with monotonic interpolation toward
    `1.0f` if focus is lost mid-press) paired with boosted surface sheen, solid
    border alpha, and stronger outer glow.
  - Cover `LocalIndication` and custom focus nodes uniformly: track
    `PressInteraction` (`Press` / `Release` / `Cancel`) in `IndicationNode`
    implementations, and attach passive `KeyInputModifierNode` +
    `PointerInputModifierNode` listeners on custom focus nodes—guarding against
    stale/cancelled `KeyUp` events and suppressing effects in `InputMode.Touch`.
- **Focus animation invalidation & pacing**:
  - In a custom `DrawModifierNode` (e.g., `FocusScaleIndicationNode`) that
    lazily creates animated focus state, call `invalidateDraw()` after starting
    the animation when `isFocused` changes during `onAttach` so the draw pass
    subscribes on first focus.
  - Throttle or pace focus outline pulse animations; unpaced pulses cause
    continuous 60 fps redraws while idle.
- **Prevent clipping on buttons, lists, and text**:
  - On TV (where touch-target padding is unneeded), provide
    `LocalMinimumInteractiveComponentSize provides Dp.Unspecified` so Material
    3's `MinimumInteractiveModifierNode` does not expand `36.dp`/`40.dp`
    `IconButton`s to `48.dp` and clip focus highlights against `TopAppBar`'s
    `clipToBounds()`.
  - For pill-grouped or badge-cutout buttons with scaled focus rings
    (`focusOutline`), apply pill shapes via `.background(color, shape)` instead
    of `.clip(shape)` on the parent row, and place focus, scale, and clickable
    modifiers on the same node before
    `.graphicsLayer { compositingStrategy = CompositingStrategy.Offscreen }`.
  - When scaling focused items in a `LazyColumn` (e.g., TV sidebar or alphabet
    rail), move edge spacing into `contentPadding` (and adjust card spacing and
    clip ordering) so scaled outlines are not clipped at top, bottom, or side
    edges.
  - Avoid unnecessary `.clip(CircleShape)` layers on compact focusable text
    items, as clipping can truncate glyphs under larger system font scales.

## Focusability, Traversal & Restoration

- **Preserve `Focusability.SystemDefined`**: Never set
  `.focusProperties { canFocus = true }`; it overrides
  `Focusability.SystemDefined` (which keeps controls non-focusable in
  `InputMode.Touch`) and lets buttons capture focus on touchscreens when
  containers like `NavigableListDetailPaneScaffold` request pane focus. Only
  set `canFocus = false` when disabling focusability.
- **Avoid nested focusables inside clickable containers**: Nesting a focusable
  overlay control (e.g., a dismiss `IconButton`) inside a clickable outer `Box`
  hides the child from Compose 2D D-pad focus search. Use a non-clickable root
  `Box` with sibling focus targets wired via explicit `focusProperties`
  (`end`/`start`), and place the overlay button at a higher `zIndex` (e.g.,
  `zIndex(2f)`) so it stays visible above a focused sibling's `zIndex(1f)`
  scale/lift.
- **Keep touch-only overlays out of TV D-pad traversal**:
  - Gate touch-oriented floating overlays (e.g., scroll-to-top
    `FloatingActionButton`s inside `AnimatedVisibility`) on `!isTelevision` so
    they stay out of composition and never hijack `LazyColumn` D-pad focus on
    Android TV.
  - Apply `focusProperties { canFocus = false }` to clickable labels or toggles
    directly above a video player seekbar (e.g., remaining-time toggle) so touch
    taps work without intercepting TV D-pad up-navigation between the seekbar
    and center playback controls.
- **Modifier ordering & lint**:
  - Place an initial `focusRequester()` immediately before `focusRestorer()` on
    rows, and chain `.focusGroup()` after `.focusRestorer()` on navigation
    drawer containers to scope restoration properly.
  - Compose Lint's `ModifierFactoryExtensionFunction` rule requires custom
    modifier factory helpers (e.g., first-item focus modifiers inside
    `LazyRow`/`CardRow`) to be `Modifier` extension functions.
- **Initial and fallback focus timing**:
  - Guard initial `FocusRequester.requestFocus()` calls inside scrollable
    headers (e.g., a TV hero carousel) with a `rememberSaveable` boolean flag
    so scrolling back to the top and recomposing does not re-capture focus.
  - When coordinating a parent fallback `FocusRequester` with a child item's
    single-frame deferred focus retry on screen return, await two frames
    (`withFrameNanos {}` twice) before invoking the parent fallback so child
    focus restoration settles first.

## Scroll & BringIntoView on TV

- **Keep top hero banners anchored at `(0, 0)`**: Default `LazyColumn`
  bring-into-view and Compose TV's `PivotBringIntoViewSpec` (30% viewport
  pivot) can partially scroll down when focusing buttons in a top hero banner.
  Explicitly scroll the `LazyColumn` to `(0, 0)` on hero focus and attach a
  `BringIntoViewModifierNode` to the hero container pinning child
  `BringIntoView` rects to `(0, 0)`.
- **Smooth TV focus reset on `LazyColumn` with `PivotBringIntoViewSpec`**: Do
  not snap via `scrollToItem((targetIndex - 1).coerceAtLeast(0), 0)` before
  focusing a target row—it overshoots above the resting pivot line, causing
  `PivotBringIntoViewSpec` to animate back downward. Instead:
  - Record the settled `(firstVisibleItemIndex, firstVisibleItemScrollOffset)`
    once initial focus settles and scrolling stops.
  - No-op if item 0 of the target row is already focused and visible.
  - If the target row is still composed/visible, skip `scrollToItem` and
    request focus directly for one monotonic `PivotBringIntoViewSpec`
    animation.
  - If off-screen, clear focus first (preventing disposed lower rows from
    fighting focus) and `animateScrollToItem` to the recorded settled position
    before focusing item 0.
- **Guard TV-only focus-scroll effects**: Gate focus-scroll bridge
  `snapshotFlow` collectors on `isTelevision` so non-TV form factors (phones,
  tablets, foldables) avoid unnecessary collector overhead.
- **Robolectric TV scroll tests**: Configure scroll containers with a
  `BringIntoViewSpec` matching `PivotBringIntoViewSpec` to reproduce Compose
  TV's 30% pivot behavior.

## Modals, Key Events & Media Controls

- **TV modal overlays & dialogs**:
  - Modal overlays require an unfocusable scrim backdrop, focus trapping inside
    the panel, explicit initial focus assignment, `Back`/`Escape` dismissal,
    and focus restoration to the triggering control on close.
  - To focus the first item in a Compose `Dialog` grid on TV, create the
    initial `FocusRequester` inside the `Dialog` content scope (gated on
    `items.isNotEmpty()` for async lists) and attach
    `Modifier.focusRequester(...)` to index `0` via `LazyVerticalGrid`'s
    `itemsIndexed`.
- **Prevent held long-press keys from clicking dialog buttons**: Opening a
  dialog from `combinedClickable(onLongClick = ...)` while a D-pad or keyboard
  activation key (`DirectionCenter`, `Enter`, `NumPadEnter`, `Spacebar`) is
  still held causes `AbstractClickableNode` on the newly focused dialog button
  to accept repeated `KeyDown` (`repeatCount > 0`) and immediately fire
  `onClick` on `KeyUp`. Attach `Modifier.onPreviewKeyEvent` to the dialog to
  consume repeated activation `KeyDown` events, track fresh `KeyDown`
  (`repeatCount == 0`) per key, and consume unmatched `KeyUp` events.
- **Auto-hiding video player HUD**: Track `isHoldRepeat` on consumed
  `DPAD_LEFT`/`DPAD_RIGHT` key-down events so holding to seek from a hidden HUD
  continues seeking across key repeats rather than switching mid-hold to focus
  traversal. Pass `Ctrl`, `Left Alt`, and `Meta` modifier chords through to
  `super.dispatchKeyEvent` before custom remote handling.
- **Material 3 `Slider` on TV/keyboard**:
  - For custom D-pad Left/Right scrubbing, consume both `KeyDown` and `KeyUp`
    for `DirectionLeft` and `DirectionRight` so Material 3's internal `Slider`
    `KeyUp` handler does not trigger unintended step jumps.
  - When animating a `Slider` thumb's visual size on focus, place the indicator
    inside a fixed-size thumb container matching its maximum focused dimension
    so resizing does not shift track bounds.

- When requesting initial TV focus on a pre-selected item in a
LazyColumn/LazyRow, initialize
rememberLazyListState(initialFirstVisibleItemIndex = ...) so the target item is
composed on frame 1 and avoids focus request races.
- For solid white or high-contrast controls on Android TV, render an exterior
focus outline with an outset margin rather than an interior sheen so focus state
remains clearly distinguishable.
