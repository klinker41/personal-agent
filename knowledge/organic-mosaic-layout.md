---
topic: organic-mosaic-layout
category: knowledge
tags: [knowledge, organic-mosaic-layout]
updated_at: 2026-12-28T07:01:03.828548+00:00
confidence: 0.95
---

# Knowledge: Organic-Mosaic-Layout

- To build a 2D mural that feels spontaneous beat-to-beat yet zooms out into a
clean 16:9 mosaic, size a target 16:9 bounding box from total panel count N
(areaFactor ~1.5), walk semi-randomly from the previous panel with soft neighbor
overlap (target 0.06, max 0.14; non-adjacent max 0.08), drift out of crowded
pockets into open space, and run a light relaxation pass.
- With open-pocket escape and light relaxation, 50-panel layouts achieve 0
excessive overlaps across 50 random seeds while maintaining a 1.53-1.90 aspect
ratio.

- In ledger-sketch-animation (mural.ts/runtime.ts), an edge-placed final panel
can cause the interpolateCamera zoom swoop during the outro pullback to
overshoot the sheet boundary (sheet.x + sheet.w) and expose the paper edge.
- Seed search for organic mural layouts should check the full 16:9 camera
viewports around 4:3 panels and diptychs against the interior title text box
(preferring side-by-side diptych geometry) and validate outro pullback padding,
not just panel-to-panel overlap.
