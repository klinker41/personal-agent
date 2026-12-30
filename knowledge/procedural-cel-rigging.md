---
topic: procedural-cel-rigging
category: knowledge
tags: [knowledge, procedural-cel-rigging]
updated_at: 2026-12-30T07:33:46.141398+00:00
compacted_at: 2026-12-30T07:33:46.141398+00:00
compacted_bullets: 21
compacted_chars: 5354
confidence: 0.95
---

# Knowledge: Procedural-Cel-Rigging

## Rig Geometry & Expressions

- Build cel-shaded 2D SVG limbs with concentric two-pass geometry and circular
  joint pivots to prevent detached segments and pinched joints. Prefer sculpted
  cubic-Bézier paths (`renderSculptedLimbPath`) over tapered capsules
  (`renderTaperedCapsulePath`) while keeping circular pivots for
  `auditPoseConnectivity`. Use 2-point perspective staging rather than flat
  side-scroller horizons.
- Eliminate wrist seams by terminating forearms flush at the wrist (tapered
  when bare) instead of protruding semicircular endcaps or closed wrist-stem
  polygons. Pair open-top Pass 1 hand contours (`stroke-linecap="butt"`, flush
  to forearm edges) with a stroke-free Pass 2 fill tucked into the wrist/cuff,
  curved cuff/hem closures, and explicit side strokes on uncuffed sleeve hems.
  Couple hand size to forearm wrist width (`wWrist`, `palmScale`) and mirror
  `thumbDir` on front-view right arms.
- Start barefoot foot paths with an ankle-pivot semicircle
  `(-rAnkle, 0) -> (rAnkle, 0)` so rotation stays flush across stance angles;
  merge barefoot geometry into both Pass 1 (unified ink silhouette) and Pass 2
  (stroke-free skin fill with sole shadow and toe contour).
- Use true single-eye side profiles, contralateral arm swing, and tucked
  jaw/tongue contours on side-facing character sheets.
- Counter-flip child `<text>` labels and badges (status, prop/bottle,
  timer/HUD) with `scale(${flipX}, 1)` when mirroring a rig (`facing: 'left'`)
  so text never renders backward.
- Use closed-mouth expressions (e.g., `mood: 'grim'`) on voice-over (V.O.)
  beats so characters do not speak visibly. Do not let gesture overrides
  (e.g., `yowl_hiss`) bypass viseme rendering; branch on viseme first and
  compose modifiers (fangs, wider aperture) across every viseme.

## Locomotion, Pose & Camera Staging

- Drive stride phase from grounded signed horizontal displacement (`worldX`)
  matched to step-span geometry (`computeStepSpanPx`, `mongoStepSpanPx`) rather
  than in-place cycles. Keep sprint frequencies moderate (~1.45 Hz quadrupeds,
  ~2.50 Hz bipeds), use `angle: 'side'` for lateral traversal, and export
  per-frame telemetry (`worldX`, `facing`, `walkPhase`, `walkAmount`,
  `stepSpanPx`) to catch sliding, moonwalking, or phase snaps.
- Pass a numeric `stepSpanPx` (not an options object) to `computeStridePhase`;
  an object yields `NaN` in `walkPhase` and invalid `rotate(NaN)` transforms
  that detach rigged parts.
- In `computeWalkCycleIK`, avoid stance-only pelvis drops and negative-tangent
  Hermite toe-offs. Use a flat-sole-aware C-infinity cosine pelvis envelope
  (`rearBiasFrac = 0.085`), zero-overshoot cubic S-curve swing, and
  zero-endpoint-slope lift bell (pelvis delta 1.48px -> 0.10-0.63px, knee snap
  15.2 deg -> 7.5-7.9 deg, 0.0000 px mid-stance sole error across `stepSpanPx`
  40..76).
- Avoid mid-shot snapping, binary posture/gesture toggling on stationary rigs,
  stepped cel pose-swaps, and discrete path-morph transitions. Use continuous
  kinematics, smooth interpolation, camera-cut alignment, or a grounded base
  stance with localized secondary animation.
- Break up static camera or insert holds longer than ~8-12s with reaction or
  macro cuts. Restrict camera shake to brief event-driven impact tremors
  (~0.9s on blasts) rather than continuous action wobble. Render letterbox bars
  and HUD overlays in screen-locked coordinates and verify no collision with
  centered background elements.

## SVG Props, Sets & Instancing

- Parameterize shared SVG `<defs>` IDs (e.g., `${idPrefix}_vignette`,
  `${idPrefix}_hatch_light`) with a unique `idPrefix` per layer, instance, or
  helper call to prevent ID collisions across composed scenes.
- Use `<defs>`/`<use>` instancing for repeated inline SVG geometry to shrink
  per-frame payloads (up to 57.7% smaller, 45.7% fewer elements) while staying
  compatible with headless `@resvg/resvg-js`.
- Remove unused unwrapped `renderGraphicDefs` calls inside prop
  `renderPreview()` helpers, and cover `renderPreview()` with smoke tests.
- `visibleWorldIndexRange` returns `{ firstIndex, lastIndex }`; wrong field
  names silently leave world-space scenery (dunes, street buildings) blank.

## Validation & QA

- Audit sampled SVG frames for `NaN`/`undefined`, and validate rendered poses
  via pixel flood-fill after `1px` erosion (`auditPoseConnectivity`) to catch
  multi-component gaps or `<3px` bridges.
- Automate lip-sync regression detection via rendered-SVG diff comparing closed
  vs wide visemes for visible, non-cutaway, unmasked speaking characters.
- Target zero-`<clipPath>` rig tests at live rig output only;
  `renderCharacterModelSheet` intentionally uses `<clipPath>` for its static
  calibration cards.
- Match `headFocusY` accurately to each rig's true `headCy` so viseme and blink
  cards frame eyes, nose/muzzle, and mouth without clipping.
- Supplement automated checks with visual model-sheet audits (missing necks,
  backward-bending joints, swapped near/far arms in 3/4 view, sideways feet in
  front view) and motion-smoothness checks on rendered video.
- Delegate visual and audio QA of rendered assets to a fresh read-only subagent
  (`research` on `flash`) given only rendered outputs and script/soundtrack
  specs to mitigate authoring confirmation bias.
