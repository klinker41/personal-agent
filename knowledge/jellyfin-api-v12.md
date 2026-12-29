---
topic: jellyfin-api-v12
category: knowledge
tags: [knowledge, jellyfin-api-v12]
updated_at: 2026-12-29T07:01:38.934574+00:00
compacted_at: 2026-12-28T07:34:16.395525+00:00
compacted_bullets: 15
compacted_chars: 3891
confidence: 0.95
---

# Knowledge: Jellyfin-Api-V12

## Authentication & User Resolution

- Legacy `X-Emby-Token` is disabled by default in Jellyfin 12; send
  `Authorization: MediaBrowser Token="<api-key>"`.
- API keys have no session user (`GET /Users/Me` returns HTTP 400); resolve
  `userId` via `GET /Users`. Because `GET /Users` sorts alphabetically and
  restricted users (`IsAdministrator: false`, `EnableAllFolders: false`
  without library access) get HTTP 404 on valid `GET /Items/{itemId}`, prefer
  admin + `EnableAllFolders: true`, then any admin, then any
  `EnableAllFolders: true` user, and finally `users[0]`.

## Item Endpoints, Metadata & Images

- `GET /Users/{userId}/Items/{itemId}` was removed in Jellyfin 12; use
  `GET /Items/{itemId}?userId={userId}`. Unlike `GET /Items` (which allows
  userless queries), `GET /Items/{itemId}` requires `userId` even with an API
  key (HTTP 400 if omitted).
- To update metadata via API key, resolve `userId` via `GET /Users`, fetch
  `GET /Items/{itemId}?userId={userId}`, apply edits, and save via
  `POST /Items/{itemId}`.
- Image uploads (`POST /Items/{itemId}/Images/{imageType}`) require raw binary
  buffer data (`format: binary`), not base64 strings.
- Audio/podcast metadata maps disc number to `ParentIndexNumber` and track
  number to `IndexNumber`.
- For unmatched `Video` items without `.nfo` sidecars, `FFProbeVideoInfo` /
  `ProbeResultNormalizer` reads MKV container tags via `ffprobe`
  (`SYNOPSIS`/`DESCRIPTION` -> `Overview`,
  `DATE_RELEASED`/`DATE`/`creation_time` -> `PremiereDate`/`year`, `GENRE` ->
  `Genres`).
- In Jellyfin 12.4, refreshing with `replace_all_metadata: true` clears
  `ProbeProvider`-extracted fields when no `.nfo` exists; use
  `replace_all_metadata: false` for non-destructive MKV tag refreshes.

## Library Queries & Playback State

- `/Items/Resume` skips libraries in `LatestItemsExcludes` (commonly
  Audiobooks and Podcasts). Query `/Items` with `Recursive=true`,
  `Filters=IsResumable`, and `IncludeItemTypes` (e.g., `AudioBook`, `Audio`).
- For unplayed home videos without photos, albums, or folders, query
  `CollectionType.HomeVideos` libraries with `groupItems = false` and
  `includeItemTypes = listOf(BaseItemKind.VIDEO)`, then filter to unplayed.
- Podcast playback state (`Played`, `PlayCount`, `LastPlayedDate`,
  `PlaybackPositionTicks`) persists on `Audio` items in server-side `UserData`;
  marking a parent album watched marks its episodes played. Querying
  `isPlayed = false` skips played recent episodes and falls back to older
  backlog items unless historical episodes are marked played.
- Podcast `Audio` items often lack embedded `Album`, `Artists`, and
  `AlbumArtists` tags and link only via `ParentId`; `DtoService` returns
  `dto.album = null` with `dto.albumId = parentId`, so resolve the show name
  from the parent `MusicAlbum`.
- Since Jellyfin 12 (#17978), `GET /Items/Latest` returns single new TV
  episodes as `Type: "Episode"` (with `SeriesId` and `SeriesPrimaryImageTag`)
  rather than rolling them into a `Series`; multi-episode drops group into a
  `Season`. Jellyfin Web 12.4.0 passes `preferParentPoster: true` to
  `cardBuilder` on the TV Latest row to use `ParentPrimaryImageTag` /
  `SeriesPrimaryImageTag`; older clients without it (e.g., Tizen 1.1.0 on
  Samsung TVs) show clipped episode thumbnails instead of series posters.

## Log Auditing & Diagnostics

- When auditing Jellyfin logs (e.g., 12.4.0), ignore benign
  `WebSocketConnection` disconnects, startup `XmlKeyManager` warnings,
  `/wwwroot` static file notices, and upstream OMDb JSON parse errors (do not
  run `jellyfin_refresh_item` for OMDb errors, as it re-triggers the failure).
- Confirm `Probe Provider` MKV errors by running `ffprobe` inside the
  `jellyfin` container; corrupt files may start with `0x00` bytes and fail
  EBML parsing with `Invalid data found when processing input`.

- `LimitedConcurrencyLibraryScheduler: Error while performing a library
operation` in Jellyfin 12.4.0 logs (`/config/log/`) can be a benign `System.OperationCanceledException` triggered when a `Scan
Media Library` task is cancelled and immediately resumed.
