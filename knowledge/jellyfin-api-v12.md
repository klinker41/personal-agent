---
topic: jellyfin-api-v12
category: knowledge
tags: [knowledge, jellyfin-api-v12]
updated_at: 2026-12-01T07:42:55.743860+00:00
compacted_at: 2026-12-01T07:42:55.743860+00:00
confidence: 0.95
---

# Knowledge: Jellyfin-Api-V12

## Authentication & User Resolution

- Jellyfin 12 disabled the legacy `X-Emby-Token` header by default; requests
  must send `Authorization: MediaBrowser Token="<api-key>"`.
- API keys are server-level credentials with no session user; `GET /Users/Me`
  fails with HTTP 400. Resolve a valid user ID via `GET /Users`.
- `GET /Users` returns users alphabetically (not admins first). Querying
  `GET /Items/{itemId}?userId={userId}` with a restricted user
  (`IsAdministrator: false`, `EnableAllFolders: false`, lacking access to the
  item's library) returns HTTP 404 even when the item ID is valid.
- When selecting a user ID from `GET /Users` for item metadata or image
  updates, do not take `users[0]`: prefer a user with `IsAdministrator: true`
  and `EnableAllFolders: true`, falling back to any admin, then any user with
  `EnableAllFolders: true`, and finally `users[0]`.

## Item Endpoints, Metadata & Images

- `GET /Users/{userId}/Items/{itemId}` was removed in Jellyfin 12; use
  `GET /Items/{itemId}?userId={userId}` instead. Unlike `GET /Items` (which
  allows search and operations without a user), `GET /Items/{itemId}` strictly
  requires a `userId` query parameter even with a server API key (HTTP 400 if
  omitted).
- To update item metadata with an API key, select a user ID from `GET /Users`,
  fetch the item via `GET /Items/{itemId}?userId={userId}`, apply changes, and
  save via `POST /Items/{itemId}`.
- Image uploads (`POST /Items/{itemId}/Images/{imageType}`) require raw binary
  buffer data (`format: binary`) in the request body, not base64 strings.
- In audio item metadata, disc numbers map to `ParentIndexNumber` and track
  numbers map to `IndexNumber`.

## Resumable Items & Podcasts

- `/Items/Resume` filters out libraries in the user's `LatestItemsExcludes`
  preference (commonly Audiobooks and Podcasts). Query `/Items` directly with
  `Recursive=true` and `Filters=IsResumable` (plus `IncludeItemTypes` such as
  `AudioBook` or `Audio`) to reliably fetch resumable items from excluded
  libraries.
- Per-user podcast episode playback state (`Played`, `PlayCount`,
  `LastPlayedDate`, `PlaybackPositionTicks`) is persisted on `Audio` items in
  server-side `UserData`, and marking a parent podcast album watched marks its
  child episodes played.
- Querying unplayed podcast episodes with `isPlayed = false` skips played
  recent episodes and falls back to older unplayed backlog episodes from
  earlier in the feed unless historical episodes are marked played.
