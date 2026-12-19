---
topic: ddr5-dimm-limits
category: knowledge
tags: [knowledge, ddr5-dimm-limits]
updated_at: 2026-12-19T07:00:59.850117+00:00
confidence: 0.95
---

# Knowledge: Ddr5-Dimm-Limits

- Populating all 4 DDR5 slots (2DPC) on consumer daisy-chain motherboards
increases electrical load and signal reflections, stepping down JEDEC defaults
(e.g., to 4400 MT/s on MSI B860M with 2R modules) and lowering XMP/OC ceilings.
- Dual-rank (2R) DDR5 modules (typically 32/48/64 GB sticks) suffer steeper 2DPC
speed drops, and mixing two separate 2-stick kits often fails to train above
base JEDEC speeds; keep hosts at 2 sticks (1DPC) to retain full 5600+ MT/s
speeds.
