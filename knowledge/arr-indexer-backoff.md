---
topic: arr-indexer-backoff
category: knowledge
tags: [knowledge, arr-indexer-backoff]
updated_at: 2026-12-02T07:06:57.243273+00:00
confidence: 0.95
---

# Knowledge: Arr-Indexer-Backoff

- During indexer outages, Sonarr/Radarr RSS sync failures escalate an indexer's
backoff up to EscalationLevel 9 (24-hour lockout via DisabledTill). Even after
the indexer recovers and resumes IRC announces, pushed releases from that
indexer trigger a temporary rejection ('Indexer ... is blocked till ... due to
failures, cannot grab release.').
- Because an indexer failure lockout is treated as a temporary rejection rather
than a profile/quality rejection, Sonarr places the release in Pending Releases
to retry later. Subsequent pushes for the same episode from healthy indexers
then hit Sonarr's pending-episode guard ('Release containing at least one
matching episode is already pending, delaying pushed release'), causing
cascading delays even with Delay Profile torrentDelay set to 0.
- Calling POST /api/v3/indexer/test against a backed-off indexer in
Sonarr/Radarr (HTTP 204 on success) immediately clears DisabledTill (NULL in the
database and clears /api/v3/indexerstatus) and steps EscalationLevel down by 1;
subsequent RSS syncs step EscalationLevel down to 0 and clear the
IndexerLongTermStatusCheck health warning.
