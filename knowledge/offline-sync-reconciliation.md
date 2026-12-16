---
topic: offline-sync-reconciliation
category: knowledge
tags: [knowledge, offline-sync-reconciliation]
updated_at: 2026-12-16T07:00:26.275509+00:00
confidence: 0.95
---

# Knowledge: Offline-Sync-Reconciliation

- When a background worker uploads locally queued dirty records (such as Room
rows marked toBeSynced = true), clear the dirty flag using an atomic conditional
SQL UPDATE matching the uploaded snapshot values rather than an unconditional
clear, distinguishing cleanly synced rows from rows superseded by newer local
writes or already cleared by a concurrent foreground sync.
- When merging server list responses with local offline-dirty records, query the
local pending table after awaiting parallel network requests rather than before
to narrow the race window with in-flight playback updates or background sync
completions.

- When refreshing downloaded media metadata in the background while online,
preserve local file:// asset URIs and skip overwriting Room userdata rows
flagged as toBeSynced so unsynced offline progress is not lost.
- Track and validate a session key before applying background refresh results in
playback progress trackers so delayed network responses cannot overwrite state
for a newer session.

- When server-side metadata (such as podcast titles) can be renamed after an
item is downloaded for instant offline playback, overlay non-stale in-memory
store metadata onto the local database record at playback start (preserving
local file URIs and pending unsynced progress), then perform a non-blocking
background fetch to apply targeted metadata-only DB updates and push live
metadata updates to the active player.

- When real-time WebSocket event streams are lifecycle-scoped to the foreground
(e.g., repeatOnLifecycle(Lifecycle.State.STARTED)), background change events are
missed; downstream sync managers should subscribe to reconnect/resync bus events
and foreground resume with a minimum away duration plus deduplication against
recent/in-flight syncs to prevent WorkManager ExistingWorkPolicy.REPLACE
thrashing.
