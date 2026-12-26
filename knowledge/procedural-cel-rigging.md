---
topic: procedural-cel-rigging
category: knowledge
tags: [knowledge, procedural-cel-rigging]
updated_at: 2026-12-26T07:01:37.474521+00:00
compacted_at: 2026-12-11T07:33:43.043977+00:00
compacted_bullets: 16
confidence: 0.95
---

# Knowledge: Procedural-Cel-Rigging

## Rig Geometry & Expressions

- Build cel-shaded 2D SVG limbs with concentric two-pass geometry and circular
  joint pivots to prevent detached segments and pinched joints. Use sculpted
  cubic-Bézier paths (`renderSculptedLimbPath`) instead of straight tapered
  capsules (`renderTaperedCapsulePath`)—retaining circular pivots for
  `auditPoseConnectivity`—and pair with 2-point perspective staging rather
  than flat side-scroller horizons to avoid a blocky 2D puppet look.
- Eliminate wrist seams by terminating forearms flush at the wrist (tapered
  when bare) instead of protruding semicircular endcaps or closed standalone
  wrist-stem polygons (which draw a hard horizontal ink cut-line). Pair
  open-top Pass 1 hand contours (`stroke-linecap="butt"`, flush to forearm
  edges) with a stroke-free Pass 2 interior fill tucked into the wrist or
  cuff, curved cuff/hem closures, and explicit side strokes on uncuffed sleeve
  hems. Couple hand sizing to forearm wrist width (`wWrist`, `palmScale`) and
  mirror `thumbDir` on front-view right arms.
- For seamless barefoot legs, start the foot path with an ankle-pivot
  semicircle `(-rAnkle, 0) -> (rAnkle, 0)` so ankle rotation stays flush
  across stance angles, and merge barefoot geometry into both Pass 1 (unified
  thigh/shin/foot ink silhouette) and Pass 2 (stroke-free skin fill with sole
  shadow and toe contour).
- Use true single-eye side profiles, contralateral arm swing, and tucked
  jaw/tongue contours on side-facing character sheets to pass visual anatomy
  audits.
- Assign a closed-mouth expression (e.g., `mood: 'grim'`) on voice-over
  (V.O.) dialogue beats so characters do not show open mouths when not
  speaking aloud.

## Locomotion, Pose & Camera Staging

- Drive stride phase from grounded signed horizontal displacement (`worldX`)
  matched to computed or stage-specific step-span geometry
  (`computeStepSpanPx`, `mongoStepSpanPx`) instead of cycling walks in place,
  preventing moonwalking, sliding, treadmilling, and stride aliasing. Keep
  sprint cycle frequencies moderate (~1.45 Hz quadrupeds, ~2.50 Hz bipeds),
  use full side-profile (`angle: 'side'`) rigs rather than `three_quarter`
  rigs for lateral traversal, and export per-frame locomotion telemetry
  (`worldX`, `facing`, `walkPhase`, `walkAmount`, `stepSpanPx`) to detect
  backward motion, rigid sliding, phase snaps, and walk-in-place.
- Pass a numeric `stepSpanPx` (not an options object) to `computeStridePhase`;
  passing an object yields `NaN` in `walkPhase` and invalid SVG transforms
  (`rotate(NaN)`) that detach rigged parts (e.g., heads).
- Avoid mid-shot snapping, binary posture/gesture toggling on stationary rigs
  (e.g., pounce vs. roar), stepped cel pose-swaps, and discrete path-morph
  transitions, which cause abrupt limb snapping or visible jumping in 4K
  playback. Prefer continuous procedural kinematics, smooth interpolation
  curves, camera-cut alignment, or a grounded base stance with localized
  secondary animation (e.g., snapping jaws).
- Break up static camera or insert holds longer than ~8–12 seconds with
  reaction or macro cuts. Avoid continuous camera wobble during action scenes
  (which degrades locomotion readability); restrict shake to brief
  event-driven impact tremors (e.g., ~0.9s on blasts).
- Render letterbox bars and HUD overlays in screen-locked coordinates rather
  than world space to prevent camera-transform bleed, and verify HUD overlays
  do not collide with centered background elements.

## SVG Props, Sets & Instancing

- Parameterize shared SVG `<defs>` IDs (e.g., `${idPrefix}_vignette`,
  `${idPrefix}_hatch_light`) with a unique `idPrefix` per layer, instance, or
  helper call in reusable prop and set renderers to prevent ID collisions
  across composed scenes.
- Replace repeated inline SVG geometry with `<defs>`/`<use>` instancing to
  shrink per-frame payloads (observed up to 57.7% smaller payloads and 45.7%
  fewer elements in complex scenes) while remaining compatible with headless
  `@resvg/resvg-js` rendering.
- Remove unused unwrapped `renderGraphicDefs` calls inside prop
  `renderPreview()` helpers, and cover `renderPreview()` functions with
  automated smoke tests.

## Validation & QA

- Audit sampled SVG frames for `NaN` and `undefined` strings, and validate
  rendered poses via pixel flood-fill after `1px` erosion
  (`auditPoseConnectivity`) to catch multi-component gaps or `<3px` bridges.
- Supplement automated checks with visual model-sheet audits (connectivity
  checks miss anatomical/perspective defects such as missing necks,
  backward-bending elbows/knees, swapped near/far arms in 3/4 view, or
  sideways feet in front view) and validate motion smoothness on rendered
  video rather than static contact sheets alone.
- Delegate visual and audio QA of rendered animation assets to a fresh
  read-only subagent (`research` on `flash`) provided only with rendered
  outputs and script/soundtrack specs to mitigate authoring confirmation bias.

- Text badges or labels attached to horizontally mirrored character rigs (e.g.,
status badges or bottle/prop labels) render mirror-flipped unless explicitly
counter-flipped when the rig faces the opposite direction.

- `renderCharacterModelSheet` intentionally uses `<clipPath>` elements for its
static calibration cards, while live character rig renders have zero
`<clipPath>`—rig tests asserting no `<clipPath>` should target live rig output
rather than full model sheets.
