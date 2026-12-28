---
topic: torrent-cross-seeding
category: knowledge
tags: [knowledge, torrent-cross-seeding]
updated_at: 2026-12-28T07:01:16.421093+00:00
confidence: 0.95
---

# Knowledge: Torrent-Cross-Seeding

- Actively downloading torrents cannot be safely cross-seeded concurrently:
uncoordinated disk writes across two torrent entries cause hash failures, `.!qB`
or incomplete folders break path matching, and merging private trackers into one
torrent leaks passkeys/peers (bannable).
- Partial cross-seeding across two separate infohashes does not work practically
in qBittorrent/libtorrent: each torrent caches its own verified piece bitfield
in memory (requiring repeated pause + Force Recheck to see newly downloaded
pieces), and mismatched piece sizes combined with rarest-first downloading
drastically reduce valid piece overlap (e.g., at 40% completion with 4 MiB vs 16
MiB pieces, only ~2.5% of the larger pieces hash-match).
