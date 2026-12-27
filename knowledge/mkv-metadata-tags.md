---
topic: mkv-metadata-tags
category: knowledge
tags: [knowledge, mkv-metadata-tags]
updated_at: 2026-12-27T07:00:30.968878+00:00
confidence: 0.95
---

# Knowledge: Mkv-Metadata-Tags

- FFmpeg's human-readable `-i` probe log truncates metadata tag values at 255
bytes even though the full text is stored in the MKV; export full container tags
via `-f ffmetadata -` (and unescape `ffmetadata` values) when verifying long or
multiline UTF-8 tags.
- When losslessly retagging an existing MKV with FFmpeg, pass
`-map_metadata:g -1` so only global container tags are replaced while existing
chapter titles, stream tags, subtitles, and cover art are preserved.
- FFmpeg embeds MKV container metadata (`title`, `synopsis`, `description`,
`date_released`, `date`, `creation_time`, `genre`, `copyright`, `show_name`,
`artist`, `sort_name`) and audio stream language tags
(`-metadata:s:a:0 language=eng`, `title=English`) directly in a single file with
no `.nfo` sidecar required.
