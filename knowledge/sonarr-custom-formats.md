---
topic: sonarr-custom-formats
category: knowledge
tags: [knowledge, sonarr-custom-formats]
updated_at: 2026-12-26T07:00:26.939267+00:00
confidence: 0.95
---

# Knowledge: Sonarr-Custom-Formats

- Sonarr does not natively upgrade an existing file solely for a larger file
size within the same quality tier (e.g., `WEBDL-2160p`). Within the same tier,
it only upgrades for a Proper/Repack or a higher Custom Format score while the
existing file is below `Upgrade Until Custom Format Score`
(`cutoffFormatScore`).
- When creating a Sonarr Custom Format to prefer a streaming source like `AMZN`,
pair a required Release Title regex (`\b(amzn|amazon)\b`) with optional OR'd
Source specs (`Web`: `3`, `WebRip`: `4`) so non-WEB releases containing the word
in an episode title do not match.
- Sonarr v5 exposes Custom Formats and Quality Profiles under
`/api/v3/customformat` and `/api/v3/qualityprofile`.
