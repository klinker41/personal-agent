---
topic: autobrr-filter-routing
category: knowledge
tags: [knowledge, autobrr-filter-routing]
updated_at: 2026-12-02T07:06:57.243735+00:00
confidence: 0.95
---

# Knowledge: Autobrr-Filter-Routing

- Autobrr evaluates filters from highest priority to lowest (1000 down to 0) in
internal/release/service.go and breaks immediately after the first matching
filter runs its action, skipping all lower-priority filters.
- Qui's /api/cross-seed/webhook/check matches loosely on matchType 'metadata'
when sent only torrentName, instanceIds, and indexer, returning 200 OK
(canCrossSeed: true) whenever any copy of the movie or episode exists in the
client. If the Qui Cross Seed filter outranks Sonarr/Radarr filters, it
intercepts REPACK and DV/HDR/Custom Format upgrades, forcing *arr to wait for
RSS sync; setting Sonarr/Radarr filter priorities higher than Qui Cross Seed
prevents this.
- An indexer's identifier_external in autobrr.db must match its exact display
name in Sonarr/Radarr (e.g., 'TorrentLeech (Prowlarr)') so *arr resolves the
indexer and routes grabs to that indexer's configured download client instead of
falling back to the default client.
