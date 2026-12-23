---
topic: mkv-chapter-markers
category: knowledge
tags: [knowledge, mkv-chapter-markers]
updated_at: 2026-12-23T07:00:29.215340+00:00
confidence: 0.95
---

# Knowledge: Mkv-Chapter-Markers

- Matroska (RFC 9559) natively supports titled chapter markers (<Chapters> with
ChapterTimeStart, ChapterTimeEnd, and ChapString), supported by ffmpeg-static,
Jellyfin, VLC, mpv, and Plex.
- Per-chapter thumbnails cannot be attached directly to MKV <ChapterAtom>
markers; this is unsupported by both the Matroska spec and players like
Jellyfin.
- FFmpeg embeds MKV chapters without re-encoding by passing an FFMETADATA1 temp
file with `-f ffmetadata -i <file> -map_chapters <idx>` (works with stream-copy,
filter_complex, and concat muxing).
- In FFMETADATA1 values, escape `\`, `=`, `;`, `#`, and newlines using a
backslash followed by a literal newline (`\` + `\n`), as verified against
ffmpeg-static.
- When parsing FFmpeg probe output for chapters, stop chapter parsing on
`Stream #` or other top-level lines so stream metadata (such as subtitle
`title : English`) does not leak onto the preceding chapter.
