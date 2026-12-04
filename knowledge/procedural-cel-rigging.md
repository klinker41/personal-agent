---
topic: procedural-cel-rigging
category: knowledge
tags: [knowledge, procedural-cel-rigging]
updated_at: 2026-12-04T07:57:02.832358+00:00
compacted_at: 2026-12-04T07:57:02.832358+00:00
confidence: 0.95
---

# Knowledge: Procedural-Cel-Rigging

## Rig Geometry & Expressions

- Build cel-shaded 2D SVG limbs with concentric two-pass geometry and circular
  joint pivots to prevent detached segments and pinched joints. Replace
  straight tapered capsules (`renderTaperedCapsulePath`) with sculpted
  cubic-Bézier paths (`renderSculptedLimbPath`)—retaining circular pivots for
  `auditPoseConnectivity`—and pair with 2-point perspective staging rather
  than flat side-scroller horizons to avoid a blocky 2D puppet look regardless
  of palette or outline weight.
- Eliminate detached-hand wrist seams by terminating forearms flush at the
  wrist (anatomically tapered when bare) rather than using protruding
  semicircular endcaps that poke past cuffs or bulge around wrists. Avoid
  closed standalone wrist-stem polygons (which draw a hard horizontal ink
  cut-line); instead pair open-top Pass 1 hand contours
  (`stroke-linecap="butt"`, flush to forearm edges) with a stroke-free Pass 2
  interior fill tucked into the wrist or cuff, curved cuff/hem closures, and
  explicit side strokes on uncuffed sleeve hems.
- Couple hand dimensions to forearm wrist width (`wWrist`, `palmScale`) and
  mirror thumb orientation (`thumbDir`) for front-view right arms to keep
  hands anatomically seamless across poses.
- For seamless barefoot legs in two-pass SVG rigs, start the foot path with an
  ankle-pivot semicircle `(-rAnkle, 0) -> (rAnkle, 0)` so ankle rotation stays
  flush with the shin across every stance angle, and merge barefoot geometry
  into both Pass 1 (unified outer ink silhouette across thigh, shin, and foot)
  and Pass 2 (stroke-free skin fill with sole shadow and toe contour) to
  eliminate horizontal ankle seam lines.
- Use true single-eye side profiles, contralateral arm swing, and tucked
  jaw/tongue contours on side-facing character sheets to pass visual anatomy
  audits.
- Explicitly assign a closed-mouth expression (e.g., `mood: 'grim'`) on
  voice-over (V.O.) dialogue beats so characters do not show open mouths when
  not speaking aloud.

## Locomotion, Pose & Camera Staging

- Prevent moonwalking, sliding, treadmilling, and stride aliasing on
  fixed-perspective backgrounds by driving stride phase from grounded signed
  horizontal displacement (`worldX`) matched to computed or stage-specific
  step-span geometry (`computeStepSpanPx`, `mongoStepSpanPx`) instead of
  cycling walks in place, while keeping sprint cycle frequencies moderate
  (~1.45 Hz for quadrupeds, ~2.50 Hz for bipeds). Use full side-profile
  (`angle: 'side'`) rigs rather than `three_quarter` rigs for lateral
  traversal, and export per-frame locomotion telemetry (`worldX`, `facing`,
  `walkPhase`, `walkAmount`, `stepSpanPx`) to programmatically detect backward
  motion, rigid sliding, phase snaps, and walk-in-place.
- Pass a numeric `stepSpanPx` (not an options object) to `computeStridePhase`;
  passing an object yields `NaN` in `walkPhase` and invalid SVG transforms
  such as `rotate(NaN)` that detach rigged parts (e.g., character heads).
- Avoid mid-shot snapping for both actor positions and poses: smoothly
  interpolate position changes or align them strictly with camera cuts, and
  avoid binary toggling between distinct posture/gesture states (e.g., pounce
  vs. roar) on stationary rigs, which causes abrupt limb/paw snapping; instead
  use a firmly grounded base stance with localized secondary animations (e.g.,
  snapping jaws) or smooth interpolation curves.
- Break up static camera or insert holds longer than ~8–12 seconds with
  reaction or macro cuts. Avoid continuous camera wobble during action scenes,
  as it degrades locomotion readability; restrict camera shake to brief
  event-driven impact tremors (e.g., ~0.9s on blasts).
- Render letterbox bars and HUD overlays in screen-locked coordinates rather
  than world space to prevent camera transforms from causing world-space
  letterbox bleed, and verify HUD overlays do not collide with centered
  background elements.

## SVG Props & Sets

- Parameterize shared SVG `<defs>` IDs (gradients, vignettes, and hatch
  patterns, e.g., `${idPrefix}_vignette` and `${idPrefix}_hatch_light`) with
  a unique `idPrefix` prop per layer, instance, or helper call in reusable
  prop and set renderers to prevent SVG ID collisions across composed scenes.
- Avoid leaving unused unwrapped `renderGraphicDefs` calls inside prop
  `renderPreview()` helpers, and cover `renderPreview()` functions with
  automated smoke tests.

## Validation & QA

- Audit sampled SVG frames for `NaN` and `undefined` strings, and validate
  rendered poses via pixel flood-fill after `1px` erosion
  (`auditPoseConnectivity`) to catch multi-component gaps or `<3px` bridges.
  Because single-component silhouette checks cannot catch anatomical or
  perspective defects—such as missing necks (head touching torso),
  backward-bending elbows/knees, swapped near/far arms in 3/4 view, or
  sideways feet in front view—visual model-sheet auditing is still required.
- Delegate visual and audio QA of rendered animation assets to a fresh
  read-only subagent (`research` on `flash`) provided only with rendered
  outputs and script/soundtrack specs to mitigate authoring confirmation bias
  compared to self-reviewing in the authoring turn.
