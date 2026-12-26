---
topic: model-thinking-levels
category: knowledge
tags: [knowledge, model-thinking-levels]
updated_at: 2026-12-26T07:01:59.123070+00:00
confidence: 0.95
---

# Knowledge: Model-Thinking-Levels

- Anthropic `/v1/models` reports per-level `capabilities.effort`: Claude 4.7+
and 5.x (Opus 5.6, Sonnet 5.6, Fable 5.x, Haiku 5.5) support
`low`/`medium`/`high`/`xhigh`; Claude 4.6 and `claude-opus-4-5-*` support
`low`/`medium`/`high`; `claude-haiku-4-5-*` reports
`capabilities.effort.supported: false` and uses `budget_tokens` for
Low/Medium/High.
- OpenAI `/v1/models` omits thinking capability metadata, requiring model-ID
inference: `gpt-5.2+`, `gpt-5.1-codex-max`, `gpt-6+`, and `astra` support
`low`/`medium`/`high`/`xhigh`, while `o1`, `o3`, `o4-mini`, `gpt-5`, and
`gpt-5.1` support `low`/`medium`/`high`.

- Antigravity natively reads `defaultThinkingSuffix` on each entry in
`groupedModels`; when omitted, it falls back to `medium` if present, otherwise
the first available thinking level (e.g., `low` for models without a `medium`
tier).
