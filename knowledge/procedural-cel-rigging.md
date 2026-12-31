---
topic: procedural-cel-rigging
category: knowledge
tags: [knowledge, procedural-cel-rigging]
updated_at: 2026-12-31T07:33:17.759350+00:00
compacted_at: 2026-12-31T07:33:17.759350+00:00
compacted_bullets: 26
compacted_chars: 6703
confidence: 0.95
---

# Knowledge: Procedural-Cel-Rigging

## Rig Geometry & Shading

- Build cel-shaded 2D SVG limbs with concentric two-pass geometry and circular
  joint pivots (`auditPoseConnectivity`). Prefer sculpted cubic-Bézier paths
  (`renderSculptedLimbPath`) over tapered capsules (`renderTaperedCapsulePath`).
- Replace binary elbow/knee crease thresholds (`Math.abs(elbowDeg) > 14/18`,
  `kneeDeg > 16`) in `renderGraphicArm`, `renderCelArm`, and `renderCelLeg`
  with continuous opacity ramps (`elbowCreaseOp`/`kneeCreaseOp`) using the
  limb's actual `sleeveShadow`/`foreShadowFill` (no hardcoded dark hex).
- Eliminate wrist seams by terminating forearms flush at the wrist (tapered
  when bare) without protruding endcaps or closed wrist-stem polygons. Pair
  open-top Pass 1 hand contours (`stroke-linecap="butt"`, flush to forearm
  edges) with a stroke-free Pass 2 fill tucked into the wrist/cuff, curved
  cuff/hem closures, and side strokes on uncuffed sleeve hems. Couple hand size
  to wrist width (`wWrist`, `palmScale`); mirror `thumbDir` on front-view right
  arms.
- Layer held props via z-order (`propBackSvg` behind the wrist-to-hand
  silhouette, `propFrontSvg` in front) instead of detached finger patches
  (`gripFingersSvg`/`gripOverlay`), and lock held-prop gestures to avoid hand
  drift. For cylindrical props (e.g., pint glasses), pair `frontHand: 'fist'`
  with a taller glass wrapping the lower-middle; for saucers/teacups, shift the
  saucer above the cupped palm.
- Start barefoot foot paths with an ankle-pivot semicircle
  `(-rAnkle, 0) -> (rAnkle, 0)` for flush rotation; merge geometry into Pass 1
  (unified ink silhouette) and Pass 2 (stroke-free skin fill with sole shadow
  and toe contour).

## Faces, Hair & Expressions

- Use true single-eye side profiles, contralateral arm swing, and tucked
  jaw/tongue contours on side-facing sheets. Decouple `featureCx` from skull
  center in `renderGraphicFacePlanesV3` and `renderCelFaceShadingV3` so cheek
  shadow and rim strokes stay inside skull bounds in 3/4 views.
- Design distinct sculptural hair silhouettes (quiff, shaggy mop-top with
  cowlick, windswept spikes) across front, 3/4, and profile views with temple
  roots, sideburns, ears, and napes anchored to the skull; keep close-cropped
  caps aligned to the profile, and widen the 3/4 eye-bridge gap to avoid
  pinched upper eyelids at mid-shot.
- Counter-flip child `<text>` labels and badges (status, prop/bottle,
  timer/HUD) with `scale(${flipX}, 1)` when mirroring (`facing: 'left'`).
- Use closed-mouth expressions (e.g., `mood: 'grim'`) on V.O. beats. Branch on
  viseme before gesture overrides (e.g., `yowl_hiss`) so modifiers (fangs,
  wider aperture) compose across every viseme.

## Locomotion & Kinematics

- Drive stride phase from grounded signed displacement (`worldX`) matched to
  step-span geometry (`computeStepSpanPx`, `mongoStepSpanPx`). Keep sprint
  frequencies moderate (~1.45 Hz quadrupeds, ~2.50 Hz bipeds), use
  `angle: 'side'` for lateral traversal, and export per-frame telemetry
  (`worldX`, `facing`, `walkPhase`, `walkAmount`, `stepSpanPx`) to catch
  sliding, moonwalking, or snaps.
- Pass a numeric `stepSpanPx` (not an options object) to `computeStridePhase`;
  an object yields `NaN` in `walkPhase` and `rotate(NaN)` transforms.
- In `computeWalkCycleIK`, avoid stance-only pelvis drops and negative-tangent
  Hermite toe-offs. Use a flat-sole-aware C-infinity cosine pelvis envelope
  (`rearBiasFrac = 0.085`), zero-overshoot cubic S-curve swing, and
  zero-endpoint-slope lift bell (pelvis delta 1.48px -> 0.10-0.63px, knee snap
  15.2 deg -> 7.5-7.9 deg, 0.0000 px mid-stance sole error across `stepSpanPx`
  40..76).

## Camera, Staging & Compositing

- Use 2-point perspective staging rather than flat side-scroller horizons.
Anchor
  spell/projectile beams (e.g., *Avada Kedavra*) in world space at the wand tip,
  and order low-lying creatures (e.g., sine-wave snakes) behind foreground
  boots.
- Avoid mid-shot snapping, binary posture/gesture toggling, stepped pose-swaps,
  and discrete path-morphs; use continuous kinematics, smooth interpolation,
  camera cuts, or grounded base stances with secondary animation.
- Break static camera/insert holds >~8-12s with reaction or macro cuts. In
  Studio V2 DSL scenes, split long holds into sub-zones with alternating
  `idleGesture` values (e.g., `cast_wand`, `defiant_guard`) to stay below the
  10s static-gesture telemetry ceiling.
- Restrict camera shake to brief event-driven tremors (~0.9s on blasts). Render
  letterbox bars and HUD overlays in screen-locked coordinates without
  colliding with centered background elements.
- Pre-generated monolithic PNG sprites with 2.5D compositing suit painted
  vistas/parallax and tight dialogue close-ups (dx=0, dy=0 feathered
  lip-sync/blink patches), but look stiff and "motion comic"-like for
  locomotion and big body actions.

## SVG Props, Sets & Caching

- Parameterize shared SVG `<defs>` IDs (e.g., `${idPrefix}_vignette`,
  `${idPrefix}_hatch_light`) with a unique `idPrefix` per layer, instance, or
  helper call to prevent collisions. Avoid invalid gradient/line attributes
  such as `x2` on `<rect>`.
- Use `<defs>`/`<use>` instancing for repeated inline SVG (up to 57.7% smaller,
  45.7% fewer elements) compatible with headless `@resvg/resvg-js`.
- Remove unused unwrapped `renderGraphicDefs` calls inside prop
  `renderPreview()` helpers and cover `renderPreview()` with smoke tests.
- `visibleWorldIndexRange` returns `{ firstIndex, lastIndex }`; wrong field
  names silently leave world-space scenery blank. Use integer plate cache keys
  in `svg_worker.ts` for consistent background/plate caching.

## Validation & QA

- Audit sampled SVG frames for `NaN`/`undefined`, and validate pose connectivity
  via pixel flood-fill after `1px` erosion (`auditPoseConnectivity`) to catch
  gaps or `<3px` bridges.
- Automate lip-sync regression detection via rendered-SVG diff (closed vs wide
  visemes) for visible, non-cutaway, unmasked speaking characters.
- Target zero-`<clipPath>` rig tests at live rig output only;
  `renderCharacterModelSheet` uses `<clipPath>` for static calibration cards.
  Match `headFocusY` to each rig's true `headCy` so viseme/blink cards frame
  without clipping.
- Supplement automated checks with visual model-sheet audits (missing necks,
  backward-bending joints, swapped near/far arms in 3/4 view, sideways feet in
  front view) and rendered video motion-smoothness checks.
- Delegate visual/audio QA of rendered assets to a fresh read-only subagent
  (`research` on `flash`) given only rendered outputs and script/soundtrack
  specs to prevent authoring confirmation bias.
