---
topic: mkv-cover-art
category: knowledge
tags: [knowledge, mkv-cover-art]
updated_at: 2026-12-21T07:02:36.692620+00:00
confidence: 0.95
---

# Knowledge: Mkv-Cover-Art

- Matroska cover.jpg/cover.png attachments act as a single file-level poster per
MKV (players like Jellyfin and VLC pick one cover per file rather than
displaying per-chapter cover attachments on a combined movie).
- When probing MKVs with embedded cover art, filter out '(attached pic)' streams
so they are not misreported as the primary video codec or dimensions.
