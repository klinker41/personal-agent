---
topic: jellyfin-api-v12
category: knowledge
tags: [knowledge, jellyfin-api-v12]
updated_at: 2026-12-19T07:00:47.456403+00:00
compacted_at: 2026-12-10T07:40:39.154463+00:00
compacted_bullets: 12
confidence: 0.95
---

# Knowledge: Jellyfin-Api-V12

## Authentication & User Resolution

- Legacy `X-Emby-Token` is disabled by default in Jellyfin 12; send
  `Authorization: MediaBrowser Token="<api-key>"`.
- API keys are server-level with no session user (`GET /Users/Me` returns HTTP
  400); resolve a user ID via `GET /Users`.
- `GET /Users` sorts alphabetically, and querying
  `GET /Items/{itemId}?userId={userId}` with a restricted user
  (`IsAdministrator: false`, `EnableAllFolders: false` without library access)
  returns HTTP 404 even for valid IDs.
- When selecting a user ID for metadata or image updates, do not take
  `users[0]`; prefer `IsAdministrator: true` with `EnableAllFolders: true`,
  then any admin, then any `EnableAllFolders: true` user, and finally
  `users[0]`.

## Item Endpoints, Metadata & Images

- `GET /Users/{userId}/Items/{itemId}` was removed in Jellyfin 12; use
  `GET /Items/{itemId}?userId={userId}`. Unlike `GET /Items` (which allows
  userless queries), `GET /Items/{itemId}` strictly requires `userId` even
  with an API key (HTTP 400 if omitted).
- Update item metadata via API key by resolving `userId` from `GET /Users`,
  fetching `GET /Items/{itemId}?userId={userId}`, applying edits, and saving
  via `POST /Items/{itemId}`.
- Image uploads (`POST /Items/{itemId}/Images/{imageType}`) require raw binary
  buffer data (`format: binary`) in the request body, not base64 strings.
- Audio metadata maps disc numbers to `ParentIndexNumber` and track numbers to
  `IndexNumber`.

## Resumable Items & Podcasts

- `/Items/Resume` filters out libraries in the user's `LatestItemsExcludes`
  preference (commonly Audiobooks and Podcasts). Query `/Items` directly with
  `Recursive=true`, `Filters=IsResumable`, and `IncludeItemTypes` (e.g.,
  `AudioBook` or `Audio`) instead.
- Per-user podcast playback state (`Played`, `PlayCount`, `LastPlayedDate`,
  `PlaybackPositionTicks`) persists on `Audio` items in server-side `UserData`;
  marking a parent podcast album watched marks its child episodes played.
- Querying unplayed podcast episodes (`isPlayed = false`) skips played recent
  episodes and falls back to older unplayed backlog episodes unless historical
  episodes are marked played.
- Podcast `Audio` items often lack embedded `Album`, `Artists`, and
  `AlbumArtists` tags and only link to their show via `ParentId`; Jellyfin's
  `DtoService` returns `dto.album = null` with `dto.albumId = parentId`,
  requiring clients to resolve the show name from the parent `MusicAlbum`.

- Jellyfin podcast episode metadata maps disc number to `ParentIndexNumber` and
track number to `IndexNumber`.

- To surface unplayed home videos on a Home screen without photos, albums, or
folders, query CollectionType.HomeVideos libraries with groupItems = false and
includeItemTypes = listOf(BaseItemKind.VIDEO), then filter to unplayed items.
