---
topic: jellyfin-chapter-extraction
category: knowledge
tags: [knowledge, jellyfin-chapter-extraction]
updated_at: 2026-12-07T07:01:28.612942+00:00
confidence: 0.95
---

# Knowledge: Jellyfin-Chapter-Extraction

- Jellyfin ChapterManager FfmpegException ('ffmpeg image extraction failed')
during Extract Chapter Images is commonly caused by trailing stub chapter
markers within a few seconds of EOF (a MakeMKV/Blu-ray/WEB-DL artifact where
seeking yields no decodable video frame), multi-episode Blu-ray chapter tables
extending past the episode duration, or 4K Blu-ray remuxes hitting Jellyfin's
20-second extraction timeout.
- MKV chapter metadata can be repaired in-place in milliseconds without
re-encoding using a one-off mkvtoolnix Docker container on unraid-nas: combine
mkvextract and mkvpropedit to strip trailing stub chapters, or run
`mkvpropedit --chapters ""` to clear all chapter metadata, then trigger
`jellyfin_refresh_item` with `scan_library: true`.
