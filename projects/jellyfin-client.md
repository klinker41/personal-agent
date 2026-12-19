---
topic: jellyfin-client
category: project
tags: [project, jellyfin-client]
updated_at: 2026-12-19T07:33:19.862099+00:00
compacted_at: 2026-12-19T07:33:19.862099+00:00
compacted_bullets: 31
compacted_chars: 23977
confidence: 0.95
---

# Project: Jellyfin-Client

## Repository, Fork & Upstream Sync

- **Identity & branding**: Android Kotlin app (`:app`, `:benchmark`) at
  `/workspace/jellyfin-client` (`klinker41/jellyfin-client`, `master`,
  Antigravity ID `1b308a30-734d-4f96-9d7c-ebcc3699d0da`), forked from
  `MakD/AFinity` (`upstream/master`, synced through `v0.12.13-beta`) to replace
  Symphonium. App ID `xyz.klinker.jellyfin` (`.debug`, `.nightly`,
  macrobenchmarks); upstream namespace `com.makd.afinity`. Fork strings
  (`@string/launcher_name` = `Jellyfin`, `resValue` `Jellyfin Nightly`) live in
  `app/src/main/res/values/fork_strings.xml`; `BrandingRobolectricTest` fails
  if `AFinity` leaks into English strings or paths (e.g. `Pictures/Jellyfin`).
- **Mergeability (`AGENTS.md`, `jellyfin-upstream-sync`)**: Keep upstream
  edits/indentation surgical; avoid broad refactors, repo-wide formatting on
  upstream files, and multi-module/KMP restructures (`R.*`, Hilt, `Timber`,
  `Context`, `java.*` coupling). Isolate custom logic and unit tests
  (`app/src/test/`) in standalone files.
- **Discard on sync**: `.github/workflows/`, `libmpv`/MPV
  (`MpvDeviceCheckItem`, `MpvConfigEditorDialog`), GitHub self-updater
  (`UpdateAvailableDialog`, `REQUEST_INSTALL_PACKAGES`; cancel legacy
  `update_check_worker` jobs in `AfinityApplication.kt`), Watch Paths
  (`watchpath`, keep core Jellyfin improvements), new MPV/self-update strings,
  `coil-gif` params (`animationRepeatCount` on `AsyncImage`/`UserAvatar`),
  non-English locales (`values-*`), and upstream-only modules
  (`LastFmRepository.kt`, `WikidataAwardsRepository.kt`,
  `AbsRewindViewModel.kt`, `LicensesScreen.kt`, custom home sections in
  `HomeSectionsRepository.kt`, ABS, Jellyseerr, Admin Control Panel).
- **Adopted upstream & preserved hooks**: Adopted Navigation 3 (`NavKey`,
  `currentKey`), `ImageRef` (`imageBase`, `ImageUrlResolver`) across
  sources/tests, and landscape `HeroCarousel` split-layout redesign. Preserve:
  `MainNavigation.kt` (`onPodcastEpisodeClick`), `ItemDetailScreen.kt`
  (`localTrailers`, `versionPositions`, `widthSizeClass`,
  `rememberDetailTopBarBlurState`, `ReportDrawnAfterFirstFrame`),
  `AfinityTopAppBar.kt` (TV focus modifiers, pinned-drawer insets),
  `LoginScreen.kt` (TV launcher), `AudioMiniPlayerOverlay.kt` (isolated state),
  ExoPlayer-only settings, offline/download/speed-store in
  `JellyfinAudiobookLoader.kt`/`JellyfinAudiobookStarter.kt`, and long-form
  audio extensions (`continueListeningQueue`, `libraryPlaybackSpeedStore`,
  `continueListeningQueue.clear()` in `AudiobookshelfPlayer.closeSession`,
  `startContinueListeningJumpListener()` in `AudioService`).

## Scope & UX Defaults

- **Retained core**: Movies, TV, Music, Jellyfin Audiobooks/Podcasts, Books
  (EPUB via Readium, PDF via `PdfRenderer`), Live TV, Chromecast,
  multi-server/multi-user/Quick Connect, offline/auto-downloads, manual audio
  extras (Sleep Timer, Equalizer, Skip Silence), BlurHash placeholders,
  item-level admin actions, foldable pinned drawer, and Android TV/launcher.
- **Removed subsystems**: Audiobookshelf backend, Server Admin Control Panel &
  metadata editors, Jellyseerr/Requests/ServicesHub/ExternalTitles, external
  metadata APIs & SubtitleDB/subtitle search (dropped Retrofit &
  `retrofit-kotlinx-serialization`), Audio Widget, Theme Music, Comics
  (`me.zhanghai.android.libarchive`), SyncPlay, Watchlist, Log Viewer, Backup,
  Licenses/Changelog, ASS/SSA (`ass-media`), `coil-gif`, Lottie, Custom Home
  sections, Watch Paths, spoiler blur, and Playback -> Controls toggles (incl.
  auto-scheduled Bedtime Timer).
- **UX & English-only**: Normal cards, separate Next Up row, full-bleed hero,
  System light/dark dynamic theme, and `Google Sans Flex` via GMSCore
  Downloadable Fonts (only `inter_bold_digits.ttf` bundled for ranked cards).
  Home omits Libraries and Photos (`CollectionType.Photos`) rows while keeping
  Music Videos, unplayed Home Videos, and drawer library nav (incl. Photos).
  Retained settings: playback, download/storage, switch session, offline media,
  manage servers, authorize quick connect. Stripped 19 non-English
  `res/values-*` locales, `assets/flags/`, `CircleFlag`, `coil-svg`/
  `SvgDecoder`, `generateLocaleConfig`, and App Language Picker;
  `MediaLanguageFlags` renders ISO code pills.

## Build, Verification & CI

- **Toolchain (`gradle/libs.versions.toml`)**: `minSdk = 34` (guard API 35+
  e.g. `PdfRenderer` text extraction in `BookPages.kt`), `targetSdk = 37`
  (`android-37.2`, `build-tools/37.0.0`, JDK 21), Gradle `9.9.4`, AGP `9.5.3`
  (`android.newDsl=true`), Media3 `1.11.1`, `ktfmt` `0.29.0`, `mockk` `1.14.13`,
  `screenshot-validation-api` `0.0.1-alpha18`. Keep core library desugaring
  (Readium AAR) and `slf4j-api` on runtime classpath before
  `SdkLogBridge.install()`.
- **Packaging & tuning (`app/build.gradle.kts`, `gradle.properties`)**:
  `arm64-v8a`/`armeabi-v7a` ABI splits named `jellyfin-client-v<versionName>`
  (`base.archivesName`). `isBundleBuild` toggles `splits.abi` globally on any
  `bundle*` task—run `:app:bundleRelease`/`:app:bundleNightly` separately from
  `assembleDebug`, lint, or tests. Keep default uncompressed (`Stored`)
  packaging (never `useLegacyPackaging = true` for `dex`/`jniLibs`, reverted
  `e9d8db66`), with only `excludes += "/DebugProbesKt.bin"` and
  `jniLibs { pickFirsts += "**/libc++_shared.so" }`; ships only
  `libffmpegJNI.so` (`media3-ffmpeg-decoder`), `libdatastore_shared_counter.so`
  (`datastore-core`), and `libandroidx.graphics.path.so` (`graphics-path`).
  Heap/workers: `-Xmx12g`, `kotlin.daemon.jvm.options=-Xmx6g`,
  `org.gradle.workers.max=10`, `org.gradle.caching=true`. Nightly adds
  `<profileable>`, `runtime-tracing`, `PerfTrace.kt`, and
  `StartupDrawReporting.kt`; release bundles a wildcard Baseline Profile
  (`mergeReleaseArtProfile`, `compileReleaseArtProfile`).
- **Verification & hook**: Full suite: `./gradlew ktfmtCheck
  checkCancellationRethrow checkItemProjection compileDebugKotlin
  :app:testDebugUnitTest :app:lintDebug
  :app:testDebugScreenshotTestDefaultTestSuite`. Helpers: `ktfmtFormat`,
  `:app:updateLintBaselineDebug` (`app/lint-baseline.xml`;
  `warningsAsErrors = true`, Slack `compose-lint-checks` incl.
  `ComposeViewModelForwarding`),
`:app:updateDebugScreenshotTestDefaultTestSuite`
  (`app/src/screenshotTestDefaultDebug/reference/`), and
  `:app:createDebugUnitTestCoverageReport` (JaCoCo). `.githooks/pre-push`
  (`setup-git.sh`) runs `ktfmtCheck` (incl. `ktfmtCheckMain` on untracked `.kt`
  files); push isolated commits from a clean detached worktree when WIP exists.
- **Testing conventions**: Prefer `FakeApiClient`/`MockWebServer` over
  `mockkConstructor` on Jellyfin SDK classes; mock `android.net.Uri.encode` in
  JVM route tests (`DestinationRouteTest`); use
  `androidx.compose.ui.test.junit4.v2.createComposeRule` with
  `ComposeUiTestConfig(inputMode = InputMode.Keyboard)` in Robolectric TV tests
  (`TvFocusNavigationRobolectricTest`, `TvLauncherUiRobolectricTest`); use
  `StandardTestDispatcher()` in `PlayerViewModelRobolectricTest` so
  `createExoPlayer()` resumes on main after `withContext(Dispatchers.Default)`;
  cover focus indication via native-graphics Robolectric tests
  (`FocusIndicationRobolectricTest.kt`); expose stateless overloads with
  `@ScreenshotWindowPreviews` across phone/foldable/tablet configs.
- **CI, publishing & automation**: Jenkins
  (`https://jenkins.klinker.computer/job/jellyfin-client/`, config on
  `unraid-nas` at
`/mnt/user/docker/jenkins/home/jobs/jellyfin-client/config.xml`,
  logs at `.../builds/<build-number>/log`, polling `master` `H/15 * * * *` in
  `jenkins-android-agent` on `unraid-server-android-agent`) runs checks,
  publishes via `fastlane android publish_release` (`PLAY_TRACKS`
  `internal,alpha`; `PLAY_RELEASE_STATUS` `completed`; version code
  `app.versionCode * 10000 + BUILD_NUMBER`) and `publish_nightly` when
  credentials exist, and alerts Slack on failure. Never re-trigger builds that
  fail only post-upload (Play upload runs before archiving/fingerprinting;
  avoids duplicate releases). Sidecars sync `upstream/master` every 12h and
  update dependencies weekly.

## Architecture, Persistence & Networking

- **Stack, `ItemStore` & DB**: Jetpack Compose, Dagger/Hilt, Coil, DataStore,
  Media3 ExoPlayer, Google Cast, and Room + KSP DAOs (`UserDataDao`,
  `ServerDao`, `MusicQueueDao`). `AfinityDatabase` schemas live in
  `app/schemas/com.makd.afinity.data.database.AfinityDatabase/` (v97;
  `DatabaseMigrations.kt`, incl. `MIGRATION_95_96` indexing `sources.itemId` and
  `mediastreams.sourceId` tested by `DatabaseMigrationsRobolectricTest`, and
  v97 `ImageRefMigration` clearing `home_cache` and rewriting image refs to
  `ImageRef`). Core/music repos (`JellyfinMediaRepository`, `AppDataRepository`,
  `HomeSectionsRepository`) use `ItemStore` and `ApiClient`. Invariant: any
  method inserting/updating cached items (e.g. `ItemStore.putCached`) must call
  `recordChanges(added)` to keep revision-based projections in sync.
- **Startup & Cast**: `SessionManager` restores sessions optimistically
  (skipping initial `refreshUserPolicy`) with async server address validation
  on `sessionScope`. `CastManager` offloads Dagger instantiation and Play
  Services checks to `Dispatchers.IO` before `Dispatchers.Main.immediate` for
  `CastContext.getSharedInstance`.
- **Permissions & services**: Retains `CHANGE_WIFI_MULTICAST_STATE` and API 37+
  `ACCESS_LOCAL_NETWORK` for mDNS (`LocalServiceDiscovery.kt`) with
  `android.hardware.wifi` `required="false"`
  (`AppManifestFeaturesRobolectricTest`). Declares
  `FOREGROUND_SERVICE_MEDIA_PLAYBACK` (`AudioService`) and
  `FOREGROUND_SERVICE_DATA_SYNC` (`MediaDownloadWorker`,
  `AbsMediaDownloadWorker`).

## Responsive Layout, Navigation & Rendering

- **Baseline & drawers**: Support phones, foldables (folded/unfolded), and
  tablets across compact/medium/expanded window classes with flat, zero-shadow
  themes (eliminates `ShadowCircularRRectOp`). `NavigationPreferenceDefaults.kt`
  sets `DEFAULT_NAVIGATION_DRAWER_ENABLED = true`, `DrawerLibrariesMode.EACH`,
  and `side_sheet_enabled = true` (landscape + unfolded foldables). Sub-screen
  `NavigationBar`/`NavigationRail` slide animations use
  `NavigationSuiteState.kt` in M3 `NavigationSuiteScaffold`.
  `AppModalNavigationDrawer` wraps `ModalWideNavigationRail` with zeroed
  paddings and `statusBarsPadding()` (no `20.dp` trailing seam).
  `AppPinnedNavigationDrawer` pins a `240.dp` floating card (`16.dp` inset,
  `24.dp` radius, `0.25x` `PinnedDrawerBlur.kt` backdrop, `0.66f` tint) on
  unfolded foldables/tablets (`width >= 600.dp && height >= 500.dp`, off on TV
  via `shouldPinNavigationDrawer`). `AfinityScreen` applies
  `LocalPinnedDrawerStartInset` (`256.dp`/`272.dp`); full-bleed carousels set
  `insetContentForPinnedDrawer = false` and apply start inset via
  `contentPadding` (`CardDimensions.RowContentPadding = 16.dp`,
  `LocalDetailEdgePadding`, `PortraitDetailLayout(edgeToEdgeItems = true)`).
- **Item routing**: `dispatchLibraryGridClick` and `dispatchGalleryItemClick`
  (`LibraryItemClick.kt`, `LibraryContentScreen.kt`) route `AfinityVideo` to
  `ItemDetailScreen`/`VideoDetailContent` via `onItemClick` (exposing offline
  downloads and media options instead of instant playback).
  `NavController.navigateToItem` (`MainNavigation.kt`) passes explicit lookup
  hints (`"Video"`, `"MusicVideo"`) for direct offline lookup.
- **Top-bar blur & 120Hz scrolling**: `TopBarProgressiveBlur.kt`
  (`Modifier.topBarBlurBackdrop`, extending `16.dp` below the bar) renders a
  single-pass `0.25x` `20.dp` smoothstep-masked blur driven by
  `rememberTopBarScrollProgress` (`450.dp` hero ramp, `64.dp` no-hero, `0f` on
  TV). Replaces M3 `Card` with `MediaCardContainer`, renders metadata in a
  single-node `MediaMetadataRow` (`MetadataRowNode`, `CardRatingPainters`,
  `measureMetadataOverflowRow`), drops offscreen `alpha = 0.99f` +
  `BlendMode.DstIn` saveLayers in `HeroCarousel`/`PortraitDetailLayout`,
  downsamples `HeroTone` (`160x90`) and `UserImageStore` avatars (`256px`), and
  pauses focus-pulse animations while scrolling.

## Android TV, Focus & Launcher

- **TV chrome & screen focus**: `MainActivity` and `PlayerActivity` run on TV
  (`LEANBACK_LAUNCHER`, `LocalIsTelevision`, `PlayerRemoteKeyHandler`). TV
  `AfinityTopAppBar` uses `60.dp` height, a `40.dp` back button, and
  `LocalMinimumInteractiveComponentSize = Dp.Unspecified` around
  `AfinityTopBar`/`AfinityTopBarButton` (preserving `Focusability` touch-mode
  gating without unconditional `canFocus = true`). `HomeScreen` caps
  `HeroCarousel` at `2/3` height (`HeroTvHeightFraction`), adds D-pad
  `HeroTvPagerControls`, pins hero `BringIntoView` to `(0, 0)`
  (`tvHeroPinBringIntoViewToTop`), focuses the first row below the hero
  (`HomeTvFocus.kt`, `LocalCardRowInitialFocusRequester`), hides the
  scroll-to-top FAB (`shouldShowHomeScrollToTop`), gates top-bar focus to the
  top row, and resets via `HomeTvResetToInitialEffect` /
  `CardRowInitialTargetHandle`. Detail screens and playback side sheets focus
  the primary Play button immediately.
- **Focus & press indication** (`ui/theme/FocusIndication.kt`): Covers explicit
  `focusOutline`/`focusScale` (`FocusScaleNode`, elevating z-order in `measure`
  without `.zIndex(...)`) and implicit `LocalIndication`
  (`FocusScaleIndication`/`FocusScaleIndicationNode`).
  `FocusOutlinePulseController` (`ValueAnimator`) draws a pulsing `3.dp`
  high-contrast border, dark halo, and top-down sheen (suppressed in non-TV
  `InputMode.Touch`); `drawFocusHighlight`, `focusOutline`, `FocusScaleElement`,
  and `FocusScaleNode` support `outset: Dp` for an exterior ring on solid white
  controls without interior sheen. `FocusPressFeedbackController` runs a `75ms`
  press-in, `80ms` hold (`ClickFeedbackHoldMs`), and `StiffnessMedium`
  non-bouncing release rebound (`PressInteraction` in
  `FocusScaleIndicationNode`; passive `KeyInputModifierNode` +
  `PointerInputModifierNode` in `FocusScaleNode` with stale/cancelled `KeyUp`
  handling and touch suppression). `resolvePressedScale`
  (`PressedFocusLiftRetention = 0.5f`), `resolveFocusPressScale`, and
  `resolveFocusHighlightVisuals` (`FocusHighlightCache`) retain half the focus
  lift on press (`1.14f->1.07f`, `1.06f->1.03f`, `1.03f->1.015f`; respecting
  `focusedScale <= 1f` and interpolating to `1f` on mid-press focus loss) with
  softened sheen/glow (`0.24f`/`0.12f`/`0.50f`, border alpha `1.0f`) and no
  idle allocations.
- **Rewind banner & alphabet scroller**: `RewindBanner.kt` splits the clickable
  banner and dismiss `X` `IconButton` into sibling focusables inside a
  non-clickable root `Box` (`focusProperties` end/start,
  `LocalCardRowInitialFocusRequester`, `zIndex(2f)` on dismiss).
`HomeTvFocus.kt`
  and `HomeScreen.kt` track it via `YOUR_YEAR_BANNER_ROW_KEY` and
  `showYearBanner` (`resolveInitialTvFocusTarget`,
  `resolveTopmostTvFocusRowKey`, `HomeTvRowBox`), calling
  `recoverFocusAfterRowDismissed` on TV dismiss. `AlphabetScroller` uses
  `focusOutline`, `PauseFocusPulseWhileScrolling`, and
  `resolveAlphabetLetterStyle` to separate TV focus from active filter state,
  with a `44.dp` TV rail and `LazyColumn` `contentPadding` avoiding `1.14f`
  outline clipping.
- **Optional TV launcher** (`com.makd.afinity.tvlauncher/`, disabled-by-default
  `.TvLauncherAlias`): Provides pinned apps (`tv_launcher_pinned_apps`,
  `TvPinnedAppsStore`, `TvAllAppsTile`), `TvLauncherAppsDialogContent` (focus
  index `0` via `rememberTvInitialFocusRequester`), `TvLauncherFallbackPanel`
  when logged out, `NetworkTransport` Ethernet/Wi-Fi icon (`ic_ethernet.xml`),
  and `TvLauncherManager.disableAlias` safeguards (remind users to re-enable
  `launcherx` and `setupwraith` before disabling).

## Video & Audio Playback

- **Video playback, PiP & seekbar**: `PlayerViewModel` runs ExoPlayer across
  offline files, DirectPlay, and transcode fallback
  (`retryWithTranscodeFallback` / `forceTranscodeFallback = true` on
  decode/container errors) with atomic `StateFlow.update`.
  `PlayerWrapperViewModel` starts with `_isLoading = true` to prevent flashing
  `'Failed to load media'` on frame 1. `PlayerActivity` guards PiP calls via
  `PlayerPipHelper` (`safeSetPictureInPictureParams`,
  `safeEnterPictureInPictureMode`) to avoid TV HOME crashes. Non-live seekbars
  (`PlayerControls.kt`, `SeekBarTimestamps.kt`) stack non-focusable current and
  total/`-remaining` timestamps above the slider
  (`overlayBottomPadding = 116.dp`, `seekBarAnchor` clearing
  `TrickplayPreview`); TV uses `PlayerSeekBarDpadController`, `TvSeekBarThumb`
  (`10.dp` -> `20.dp`), `PlayerOverlayBackdrop`,
  `rememberPlayerOverlayInitialFocusRequester`, and `TransportSeekBarTvStyle.kt`
  (larger thumb, halo ring, thicker track) without altering unfocused
  phone/touch or screenshot baselines.
- **Audio engines, speed & spoken-word UI**: `AudioService.kt` hosts
  `ActiveEngine.MUSIC` (`MusicQueueManager`) and `ActiveEngine.ABS` (Jellyfin
  audiobooks/podcasts via `AudiobookshelfPlayer`, `JellyfinAudiobookStarter`,
  `JellyfinPodcastStarter`), both using `C.AUDIO_CONTENT_TYPE_MUSIC` to duck on
  notifications. `LibraryPlaybackSpeedStore` persists per-library speeds
  (`0.5x-3.0x`) under `playback_speed_abs_<libraryId>` and
  `playback_speed_jf_<libraryId>` with offline mappings, re-applied in
  `AudioService.playResolved()`. Jellyfin podcasts (Music-library `Audio` items)
  route to `AudiobookshelfPlayerScreen` (via `AudiobookshelfPlayerViewModel`,
  `AudiobookshelfPlayer`, `AudioService`, `LastPlaybackStore`) for spoken-word
  controls (skip silence, smart rewind, custom seek steps, speed bar,
  end-of-episode sleep timer, rewind/forward mini-player). `MusicCastRemote`
  hides Cast lyrics when `isPodcast`; `AudioPlayerScaffold` uses `basicMarquee`
  for titles, shows podcast show via `displayAuthor`, and limits favorites to
  music; `MusicBrowseScreen` hides queue/mix/radio/playlist actions for podcast
  libraries via nullable actions in `TracksHeaderPanel` and
  `MusicLibraryScreen`. Audio modals and controls (`AudiobookshelfPlayerScreen`,
  `TransportControls`, `EqualizerBottomSheet`, `ChapterSelector`,
  `PlaybackSpeedSelector`, `AudioMiniPlayer`) use
  `rememberTvInitialFocusRequester` and TV focus rings.
- **External touch scrubbing policy** (`player/NotificationScrubPolicy.kt`):
  Unconditionally disables SystemUI notification, lock screen, Wear OS, and
  Android Auto scrubbing (no user setting) when `ActiveEngine.ABS` is active or
  `ActiveEngine.MUSIC` plays a Jellyfin podcast; in-app seeking
  (`AudiobookshelfPlayer`, `MusicPlaybackManager`) and music notification
  scrubbing stay enabled. `AudioService.kt` tracks `isPlayingJellyfinPodcast`
  and `lastNotificationScrubDisabled` across transitions, gating
  `Player.COMMAND_SEEK_IN_CURRENT_MEDIA_ITEM` in
`AudioServiceCallback.onConnect`
  and refreshing controllers via `updateSessionScrubCommands(...)`.

## Continue Listening, Progress Sync & Offline Downloads

- **Podcast & offline progress sync**: Jellyfin podcast episodes sync via
  `UserDataApi` in `PodcastProgressTracker` (bypassing `SessionApi`), serialized
  with `latestPodcastTrack` under `reportOrder.withLock` in
  `JellyfinAudiobookReporter`. `PodcastProgressTracker` validates session keys
  during background refreshes, gates played-marking with `allowCompletion`, and
  reports outgoing position before `clearMediaItems()` since `< 10,000 ms`
  clears resume state. Offline progress persists in Room `userdata`
  (`toBeSynced = true`, scoped by `userId`, `itemId`, `serverId`), overlays
  online responses (`withPendingUserData`), and clears atomically via
  `UserDataDao.markUserDataSyncedIfUnchanged` / `updateSyncedPlaybackState`.
- **Home Continue Listening, Latest & Home Video shelves**: Queries
  `Filters=IsResumable` (including hidden libraries), merges Jellyfin
  audiobooks/podcasts sorted by `lastPlayedDate`, coordinates cross-engine
  autoplay + Up Next (`ContinueListeningQueue`), and resumes immediately on tap
  (`autoPlay = true` on `AUDIOBOOKSHELF_PLAYER_ROUTE`; synchronous
  `isMusicCasting` check in `MusicPlayerViewModel.playOrResumeTrack`). Latest
  Podcasts/Audiobooks sort via `sortedByRecency()` and open
  `PodcastEpisodeDetailScreen`. `latestHomeVideoSections` shows only unplayed
  `BaseItemKind.VIDEO` items from `CollectionType.HomeVideos` (skipping
  `CollectionType.Photos`, albums, folders), strips legacy cached non-video/
  played items on restore, and unconditionally overwrites
  `latest_home_videos_<cacheKey>` so watching the last video clears stale
  entries. `refreshHomeVideoShelves` is split from `refreshVideoShelves` so
  `refreshPlaybackSections` skips unnecessary `MusicVideos` fetches; wired
  through `HomeUiState`, `ItemProjection.projectHome`, `heldItemById`,
  `sectionsForDisplay`, `MediaChangeManager` played-item removal, and
  `LatestGalleryRowSection` at the bottom of `HomeSections.kt` (`modifier`).
- **Offline-first audiobooks & podcasts**: `AudiobookDetailViewModel` and
  `MusicAlbumViewModel` render downloaded items local-first from Room download
  stores with silent background refresh when online, preserving `file://` URIs
  and pending `toBeSynced` userdata. Audiobooks (`JellyfinAudiobookStarter`,
  `JellyfinAudiobookLoader`) start/resume offline (`preferDownloaded = true`)
  via bulk `AudiobookDownloadStore.localFiles(partIds)`. For `AUDIO` podcast
  downloads, `JellyfinDownloadRepository.startDownload()`
  (`ensureCachedMusicAlbum()`) and `MediaDownloadWorker.ensureItemInDatabase()`
  cache parent `MusicAlbum` alongside `music_tracks` without overwriting
  existing rows (populating `track.album` and `DownloadDto.seriesName`).
  `LocalPodcastTrack.kt` (`loadLocalPodcastTrack()` falling back to
  `getMusicAlbum()`; `mergeLocalPodcastTrackAssets()` for assets, show names,
  and backfill) powers `JellyfinPodcastStarter.loadDownloadedEpisode()`,
  overlaying `fallbackTrack` and preferring non-stale `ItemStore` metadata to
  avoid stale filenames after server renames. Online,
  `JellyfinPodcastStarter.scheduleLocalMetadataRefresh` updates Room
  (`MusicTrackDao.updateMetadata`, `ServerDatabaseDao.updateDownloadMetadata`),
  publishes to `ItemStore`, and pushes live title/show updates to
  `AudiobookshelfPlaybackManager`, `AudiobookshelfPlayer`, and
  `JellyfinAudiobookReporter`.

## Auto-Download & Sync

- **Manager** (`com.makd.afinity.data.autodownload`): Runs 4h periodic
  WorkManager sync, 15m throttled foreground sync, and 2s-debounced WebSocket
  `itemsAdded` triggers with a 6h retry cooldown. Tracks auto-managed IDs
  separately from manual downloads, deletes completed items via
  `PlayedItemEventBus`, and checks cross-user references before deleting shared
  `shows/` or `music/` directories.
- **Reconnection**: `JellyfinWebSocketManager` binds to `ProcessLifecycleOwner`
  via `repeatOnLifecycle(Lifecycle.State.STARTED)` (so backgrounded sessions
  miss `LibraryChangedMessage`). Reconnect or connectivity recovery calls
  `scheduleResync()` and `JellyfinServerRepository` emits
  `RefreshTrigger.CONTENT_RESYNC` / `LIBRARY_CHANGED` on `MediaRefreshBus`
  (observed by `AppDataRepository` and `LibraryContentViewModel`).
- **Triggers & deduplication**: `AutoDownloadManager` merges `CONTENT_RESYNC`,
  `LIBRARY_CHANGED`, WebSocket `itemsAdded`, and warm resume
  (`onAppForegrounded()` via `autoDownloadForegroundObserver` in
  `AfinityApplication` after 30s away) into
  `scheduler.triggerSyncNow(wifiOnly, replace = true)`. Retries cold-start
  library fetch failures, deduplicates foreground/`CONTENT_RESYNC` against
  recent or in-flight recovery syncs to avoid `ExistingWorkPolicy.REPLACE`
  thrashing, and resets its 15m throttle (`replace = true`) on post-optimistic
  server URL switch, reachability recovery, or exiting offline mode.
