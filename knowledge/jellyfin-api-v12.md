---
topic: jellyfin-api-v12
category: knowledge
tags: [knowledge, jellyfin-api-v12]
updated_at: 2026-12-27T07:00:30.968245+00:00
compacted_at: 2026-12-22T07:32:56.768781+00:00
compacted_bullets: 15
compacted_chars: 3253
confidence: 0.95
---

# Knowledge: Jellyfin-Api-V12

## Authentication & User Resolution

- Legacy `X-Emby-Token` is disabled by default in Jellyfin 12; send
  `Authorization: MediaBrowser Token="<api-key>"`.
- API keys are server-level with no session user (`GET /Users/Me` returns HTTP
  400); resolve a user ID via `GET /Users`.
- `GET /Users` sorts alphabetically, and restricted users
  (`IsAdministrator: false`, `EnableAllFolders: false` without library access)
  get HTTP 404 on valid `GET /Items/{itemId}?userId={userId}` calls.
- Never blindly pick `users[0]` for metadata or image updates; prefer
  `IsAdministrator: true` with `EnableAllFolders: true`, then any admin, then
  any `EnableAllFolders: true` user, and finally `users[0]`.

## Item Endpoints, Metadata & Images

- `GET /Users/{userId}/Items/{itemId}` was removed in Jellyfin 12; use
  `GET /Items/{itemId}?userId={userId}`. Unlike `GET /Items` (which allows
  userless queries), `GET /Items/{itemId}` requires `userId` even with an API
  key (HTTP 400 if omitted).
- Update item metadata via API key by resolving `userId` from `GET /Users`,
  fetching `GET /Items/{itemId}?userId={userId}`, applying edits, and saving
  via `POST /Items/{itemId}`.
- Image uploads (`POST /Items/{itemId}/Images/{imageType}`) require raw binary
  buffer data (`format: binary`) in the request body, not base64 strings.
- Audio and podcast episode metadata maps disc number to `ParentIndexNumber`
  and track number to `IndexNumber`.

## Library Queries & Playback State

- `/Items/Resume` filters out libraries in the user's `LatestItemsExcludes`
  preference (commonly Audiobooks and Podcasts). Query `/Items` directly with
  `Recursive=true`, `Filters=IsResumable`, and `IncludeItemTypes` (e.g.,
  `AudioBook` or `Audio`) instead.
- To surface unplayed home videos on a Home screen without photos, albums, or
  folders, query `CollectionType.HomeVideos` libraries with `groupItems = false`
  and `includeItemTypes = listOf(BaseItemKind.VIDEO)`, then filter to unplayed.
- Per-user podcast playback state (`Played`, `PlayCount`, `LastPlayedDate`,
  `PlaybackPositionTicks`) persists on `Audio` items in server-side `UserData`;
  marking a parent podcast album watched marks its child episodes played.
- Querying unplayed podcast episodes (`isPlayed = false`) skips played recent
  episodes and falls back to older backlog items unless historical episodes are
  marked played.
- Podcast `Audio` items often lack embedded `Album`, `Artists`, and
  `AlbumArtists` tags and link to their show only via `ParentId`; Jellyfin's
  `DtoService` returns `dto.album = null` with `dto.albumId = parentId`, so
  clients must resolve the show name from the parent `MusicAlbum`.

## Log Auditing & Diagnostics

- When auditing Jellyfin logs (e.g., 12.4.0), ignore benign
  `WebSocketConnection` disconnects, startup `XmlKeyManager` warnings,
  `/wwwroot` static file notices, and upstream OMDb JSON parse errors (do not
  run `jellyfin_refresh_item` for OMDb errors, as it re-triggers the failure).
- Confirm `Probe Provider` errors on MKV files by running `ffprobe` inside the
  `jellyfin` container; genuinely corrupt files may start with `0x00` bytes
  and fail EBML header parsing with `Invalid data found when processing input`.

- For unmatched `Video` items without `.nfo` sidecar files, Jellyfin's
`FFProbeVideoInfo` / `ProbeResultNormalizer` reads embedded MKV container tags
directly via `ffprobe` (`SYNOPSIS`/`DESCRIPTION` -> `Overview`,
`DATE_RELEASED`/`DATE`/`creation_time` -> `PremiereDate`/`year`, `GENRE` ->
`Genres`).
- In Jellyfin 12.4, triggering a metadata refresh with
`replace_all_metadata: true` clears fields extracted by `ProbeProvider` when no
`.nfo` file is present; use `replace_all_metadata: false` for non-destructive
refreshes of embedded MKV metadata.
