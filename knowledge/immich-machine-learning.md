---
topic: immich-machine-learning
category: knowledge
tags: [knowledge, immich-machine-learning]
updated_at: 2026-12-23T07:01:03.987392+00:00
confidence: 0.95
---

# Knowledge: Immich-Machine-Learning

- In Immich v4.0.0, `IMMICH_MACHINE_LEARNING_URL` is deprecated and replaced by
`IMMICH_CONFIG_MACHINE_LEARNING_URLS`, which accepts a comma-separated list of
URLs in priority order (primary first, fallbacks after).
- Immich v4 automatically maps the legacy `IMMICH_MACHINE_LEARNING_URL` env var
to `IMMICH_CONFIG_MACHINE_LEARNING_URLS` at startup with a deprecation warning.
- Environment variable overrides take precedence over Postgres database settings
in Immich v4 and lock the Admin UI field, so setting a single URL via env var
overrides any fallback URLs stored in the DB.

- When the host NVIDIA GPU driver fails to initialize, immich_machine_learning
continues running by falling back to CPUExecutionProvider.
