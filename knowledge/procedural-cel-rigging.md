---
topic: procedural-cel-rigging
category: knowledge
tags: [knowledge, procedural-cel-rigging]
updated_at: 2026-12-02T07:52:34.049034+00:00
compacted_at: 2026-12-02T07:52:34.049034+00:00
confidence: 0.95
---

# Knowledge: Procedural-Cel-Rigging

## Limb, Hand & Foot Geometry

- Render cel-shaded 2D SVG limbs with concentric two-pass geometry and circular
  joint pivots to prevent detached segments and pinched joints. Replace
  straight tapered-capsule tubes (`renderTaperedCapsulePath`) with sculpted
  cubic-Bézier paths (`renderSculptedLimbPath`)—retaining circular pivots for
  `auditPoseConnectivity` compatibility—and pair with 2-point perspective
  staging rather than flat side-scroller horizons to avoid a blocky 2D puppet
  look regardless of palette or outline weight.
- Eliminate detached-hand wrist seams by terminating forearms flush at the
  wrist (anatomically tapered when bare) instead of protruding semicircular
  endcaps that poke past cuffs or bulge around wrists. Avoid closed standalone
  wrist-stem polygons, which draw a hard horizontal ink cut-line; instead, pair
  open-top Pass 1 hand contours (`stroke-linecap="butt"`, aligned flush to
  forearm edges) with a stroke-free Pass 2 interior fill tucked into the wrist
  or cuff, curved cuff/hem closures, and explicit side strokes on uncuffed
  sleeve hems.
- Couple hand dimensions to forearm wrist width (`wWrist`, `palmScale`) and
  mirror thumb orientation (`thumbDir`) for front-view right arms so hands
  remain anatomically seamless across poses.
- For seamless barefoot legs in two-pass SVG rigs, start the foot path with an
  ankle-pivot semicircle `(-rAnkle, 0) -> (rAnkle, 0)` so ankle rotation stays
  flush with the shin across every stance angle, and merge barefoot geometry
  into both Pass 1 (unified outer ink silhouette across thigh, shin, and foot)
  and Pass 2 (stroke-free skin fill with sole shadow and toe contour) to
  eliminate horizontal ankle seam lines.

## Locomotion & Camera Staging

- Prevent moonwalking, sliding, and treadmilling on fixed-perspective
  backgrounds by driving stride phase from grounded signed horizontal
  displacement (`worldX`) relative to computed step span (`computeStepSpanPx`)
  instead of cycling walks in place. Use full side-profile (`angle: 'side'`)
  rigs rather than `three_quarter` rigs for lateral traversal, and export
  per-frame locomotion telemetry (`worldX`, `facing`, `walkPhase`,
  `walkAmount`, `stepSpanPx`) to programmatically detect backward motion,
  rigid sliding, phase snaps, and walk-in-place.
- Pass a numeric `stepSpanPx` (not an options object) to `computeStridePhase`;
  passing an object yields `NaN` in `walkPhase` and invalid SVG transforms such
  as `rotate(NaN)` that detach rigged parts (e.g., character heads). Audit
  sampled SVG frames for `NaN` and `undefined` strings.
- Never snap actor positions mid-shot; either smoothly interpolate position
  changes or align them strictly with camera cuts. Avoid static camera or
  insert holds longer than ~8–12 seconds by breaking them up with reaction or
  macro cuts.
- Render letterbox bars and HUD overlays in screen-locked coordinates rather
  than world space to prevent camera transforms from causing world-space
  letterbox bleed, and verify HUD overlays do not collide with centered
  background elements.

## Validation & QA

- Validate rendered poses via pixel flood-fill after `1px` erosion
  (`auditPoseConnectivity`) to catch multi-component gaps or `<3px` bridges.
  Because single-component silhouette checks cannot catch anatomical or
  perspective defects—such as missing necks (head touching torso),
  backward-bending elbows/knees, swapped near/far arms in 3/4 view, or sideways
  feet in front view—visual model-sheet auditing is still required.
- Delegate visual and audio QA of rendered animation assets to a fresh
  read-only subagent (`research` on `flash`) provided only with rendered
  outputs and script/soundtrack specs to mitigate authoring confirmation bias
  compared to self-reviewing in the authoring turn.
- Avoid leaving unused unwrapped `renderGraphicDefs` calls inside prop
  `renderPreview()` helpers, and cover `renderPreview()` functions with
  automated smoke tests.
