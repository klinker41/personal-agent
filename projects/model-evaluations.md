---
topic: model-evaluations
category: project
tags: [project, model-evaluations]
updated_at: 2026-12-26T07:00:45.557489+00:00
confidence: 0.95
---

# Project: Model-Evaluations

- Qwen 4 (custom-openai-qwen4-35b-a3b-ud-iq4_xs-medium) 7-day shadow eval
reported 15 paired runs (9 completed, 6 with 0 shadow turns from Dec 15 07:00Z
onward indicating a local Qwen 4/shadow outage), and a Qwen 4 vs. Gemini 4 Neon
DCC podcast script comparison report was posted.

- Podcast script eval verdict: keep `Qwen3.8-Flash-Next NVIDIA-NVFP4` on
`flash_lite` over Qwen 4 35B. It scored B/B+ on canon reasoning, refuted parent
guardrail #1 with 5 corpus citations, maintained clean studio formatting (`3`
`---` delimiters, `1` `<laugh>`), ran in `40.9 min` with `96.2%` KV-cache hit
rate up to 118.5k ctx, though trailing Gemini 4 Neon on prose richness
(`MATTR-500 0.551` vs `0.619–0.650`) and agentic discipline (killed Auditor at
`9.5 min`, `5` output-token-limit retries).
- Moving Qwen 4 35B from Strata (`128k`, `IQ4_XS`) to Basalt (`262k`, `NVFP4`,
96 GB DDR5) eliminated its prior memory cliff: KV-cache hit rate jumped `40.9%`
→ `95.6%`, runtime dropped `61.1 min` → `7.1 min` (`8.6×` faster, `178 t/s` at
100k ctx), errors fell `12` → `4`, and canon accuracy improved D/F → B, though
it still broke studio formatting relative to Qwen 3.8 Flash Next.

- Evaluating a multi-agent run (dcc-opening-cinema) showed 6 parallel local
flash_lite subagents (Qwen4-35B-A3B-medium) under a gemini-4-neon-medium parent
authored 100% of a 3,107-line codebase across 7 files plus 3 visual-polish
rounds, with net savings in cost and wall-clock time.

- Sequential 8-way podcast script eval results on Basalt (`aibox`):
`Qwen4-35B-A3B-xhigh` graded `B` in 11.2m (strong jump over `med`'s `C+`, ties
Qwen 3.8 Flash Next `med` at 3.6× speed, though exhibits `<laugh>` overuse at
26.7% and 'Not X. It's Y.' phrasing), `Mistral-5-Nano-Preview MXFP4-high` graded
`C` in 82.7m (388 KB calls, 0.0% `| head`, dry prose), and
`Muse Glimmer 1.5 30B NVFP4-high` graded `D+` in 14.0m (skipped Stage 5 Audit,
bloated to 9,747–10,098 words over the 7,000-word cap).
