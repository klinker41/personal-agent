---
topic: jellyfin-client
category: project
tags: [project, jellyfin-client]
updated_at: 2026-12-17T07:33:50.015294+00:00
compacted_at: 2026-12-17T07:33:50.015294+00:00
compacted_bullets: 32
compacted_chars: 25089
confidence: 0.95
---

# Project: Jellyfin-Client

## Repository, Fork & Upstream Sync

- **Identity & branding**: Single-module Android Kotlin app (`:app`,
  `:benchmark`) at `/workspace/jellyfin-client` (`klinker41/jellyfin-client`,
  `master`, Antigravity ID `1b308a30-734d-4f96-9d7c-ebcc3699d0da`), forked from
  `MakD/AFinity` (`upstream/master`) to replace Symphonium. App ID
  `xyz.klinker.jellyfin` (`.debug`, `.nightly`, macrobenchmarks); upstream
  namespace `com.makd.afinity`. Fork strings (`@string/launcher_name` =
  `Jellyfin`, `resValue` `Jellyfin Nightly`) live in
  `app/src/main/res/values/fork_strings.xml` to avoid upstream/Weblate
  conflicts; `BrandingRobolectricTest` fails if `AFinity` leaks into English
  strings or paths (e.g., `Pictures/Jellyfin`).
- **Mergeability rules** (`AGENTS.md`, `jellyfin-upstream-sync`): Keep upstream
  edits/indentation surgical; avoid broad refactors, repo-wide formatting on
  upstream files, and multi-module/KMP restructures (heavy `R.*`, Hilt,
  `Timber`, `Context`, `java.*` coupling). Isolate custom logic and unit tests
  (`app/src/test/`) in standalone files.
- **Merge removals** (`AGENTS.md` `## Intentionally Removed Features & Paths`):
  Discard on sync: `.github/workflows/`, `libmpv`/MPV (`MpvDeviceCheckItem`,
  `MpvConfigEditorDialog`), GitHub self-updater (`UpdateAvailableDialog`,
  `REQUEST_INSTALL_PACKAGES`), `watchpath` / Watch Paths franchise additions
  (keep core Jellyfin improvements), new MPV/self-update strings, `coil-gif`
  params (`animationRepeatCount` on `AsyncImage`/`UserAvatar`), non-English
  locales (`values-ru`, `values-sv`, etc.), and upstream-only modules
  (`LastFmRepository.kt`, `WikidataAwardsRepository.kt`,
  `AbsRewindViewModel.kt`, `LicensesScreen.kt`, custom home sections in
  `HomeSectionsRepository.kt`). Cancel legacy `update_check_worker` jobs in
  `AfinityApplication.kt`.
- **Preserved hooks**: Retain `MainNavigation.kt` (`onPodcastEpisodeClick`),
  `ItemDetailScreen.kt` (`localTrailers`, `versionPositions`, `widthSizeClass`,
  `rememberDetailTopBarBlurState`, `ReportDrawnAfterFirstFrame`),
  `AfinityTopAppBar.kt` (TV focus modifiers, pinned-drawer insets),
  `LoginScreen.kt` (TV launcher), `AudioMiniPlayerOverlay.kt` (isolated
  mini-player state), ExoPlayer-only settings, offline/download/speed-store
  support in `JellyfinAudiobookLoader.kt` and `JellyfinAudiobookStarter.kt`,
  and long-form audio extensions (`continueListeningQueue`,
  `libraryPlaybackSpeedStore`, `continueListeningQueue.clear()` in
  `AudiobookshelfPlayer.closeSession`, `startContinueListeningJumpListener()`
  in `AudioService`).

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
  Licenses/Changelog, ASS/SSA subtitles (`ass-media`), `coil-gif`, Lottie,
  Custom Home sections, Watch Paths, spoiler blur, and Playback -> Controls
  toggles (incl. auto-scheduled Bedtime Timer).
- **Locked UX & English-only**: Normal cards, separate Next Up row,
  full-bleed hero, System light/dark dynamic theme, and `Google Sans Flex` via
  GMSCore Downloadable Fonts (bundling only `inter_bold_digits.ttf` for ranked
  cards). Home omits Libraries and Photos/HomeVideos (`CollectionType.gallery`)
  rows while keeping Music Videos rows and drawer library nav (incl. Photos).
  Retained settings: playback, download/storage, switch session, offline media,
  manage servers, authorize quick connect. Stripped 19 non-English
  `res/values-*` locales, `assets/flags/`, `CircleFlag`,
  `coil-svg`/`SvgDecoder`, `generateLocaleConfig`, and App Language Picker;
  `MediaLanguageFlags` renders ISO code pills instead of SVG flags.

## Build, Verification & CI/Publishing

- **Toolchain (`gradle/libs.versions.toml`)**: `minSdk = 34` (guard API 35+
  features like `PdfRenderer` text extraction in `BookPages.kt`),
  `targetSdk = 37` (`android-37.2`, `build-tools/37.0.0`, JDK 21), Gradle
  `9.9.4`, AGP `9.5.3` (`android.newDsl=true`), Media3 `1.11.1`, `ktfmt`
  `0.29.0`, `mockk` `1.14.13`, `screenshot-validation-api` `0.0.1-alpha18`.
  Keep core library desugaring (Readium AAR metadata) and `slf4j-api` on
  runtime classpath before `SdkLogBridge.install()`.
- **Packaging, native libs & tuning (`app/build.gradle.kts`,
  `gradle.properties`)**: `arm64-v8a`/`armeabi-v7a` ABI-split APKs named
  `jellyfin-client-v<versionName>` (`base.archivesName`). `isBundleBuild`
  toggles `splits.abi` globally on any `bundle*` task—run
  `:app:bundleRelease`/`:app:bundleNightly` separately from `assembleDebug`,
  lint, or tests. Keep AGP default uncompressed (`Stored`) packaging (never
  `useLegacyPackaging = true` for `dex`/`jniLibs`, reverted upstream
  `e9d8db66`), retaining only `excludes += "/DebugProbesKt.bin"` and
  `jniLibs { pickFirsts += "**/libc++_shared.so" }`; APK packages only three
  `.so` libs: `libffmpegJNI.so` (`org.jellyfin.media3:media3-ffmpeg-decoder`),
  `libdatastore_shared_counter.so` (`androidx.datastore:datastore-core`), and
  `libandroidx.graphics.path.so` (`androidx.graphics:graphics-path`).
  Heap/workers: `-Xmx12g`, `kotlin.daemon.jvm.options=-Xmx6g`,
  `org.gradle.workers.max=10`, `org.gradle.caching=true`. Nightly enables
  `<profileable>`, `runtime-tracing`, `PerfTrace.kt`, and
  `StartupDrawReporting.kt`; release bundles a wildcard Baseline Profile
  (`:app:mergeReleaseArtProfile`, `:app:compileReleaseArtProfile`).
- **Verification & git hook**: Full suite: `./gradlew ktfmtCheck
  checkCancellationRethrow checkItemProjection compileDebugKotlin
  :app:testDebugUnitTest :app:lintDebug
  :app:testDebugScreenshotTestDefaultTestSuite`. Other tasks: `ktfmtFormat`,
  `:app:updateLintBaselineDebug` (`app/lint-baseline.xml` tracks upstream
  findings; `warningsAsErrors = true`, Slack `compose-lint-checks` incl.
  `ComposeViewModelForwarding`),
  `:app:updateDebugScreenshotTestDefaultTestSuite` (updates
  `app/src/screenshotTestDefaultDebug/reference/` on UI changes), and
  `:app:createDebugUnitTestCoverageReport` (JaCoCo). `.githooks/pre-push`
  (`setup-git.sh`) runs `ktfmtCheck` (incl. `ktfmtCheckMain` over untracked
  Kotlin files); push isolated commits from a clean detached worktree when
  unrelated WIP files exist.
- **Testing conventions**: Prefer `FakeApiClient`/`MockWebServer` over
  `mockkConstructor` on Jellyfin SDK classes; mock `android.net.Uri.encode` in
  JVM route tests (`DestinationRouteTest`); use
  `androidx.compose.ui.test.junit4.v2.createComposeRule` with
  `ComposeUiTestConfig(inputMode = InputMode.Keyboard)` in Robolectric TV UI
  tests (`TvFocusNavigationRobolectricTest`, `TvLauncherUiRobolectricTest`);
  use `StandardTestDispatcher()` in `PlayerViewModelRobolectricTest` so
  `createExoPlayer()` resumes on Robolectric's main thread after
  `withContext(Dispatchers.Default)`; cover focus indication with
  native-graphics Robolectric tests (`FocusIndicationRobolectricTest.kt`);
  expose stateless composable overloads with `@ScreenshotWindowPreviews` across
  phone/foldable/tablet configs.
- **CI, publishing & automation**: Jenkins
  (`https://jenkins.klinker.computer/job/jellyfin-client/`, `unraid-nas`
  `/mnt/user/docker/jenkins/home/jobs/jellyfin-client/config.xml`, polling
  `master` `H/15 * * * *` on `jenkins-android-agent`) runs full checks,
  publishes via `fastlane android publish_release` (`PLAY_TRACKS` default
  `internal,alpha`; `PLAY_RELEASE_STATUS` default `completed`; version code
  `app.versionCode * 10000 + BUILD_NUMBER`) and `publish_nightly` when
  credentials exist, and alerts Slack on failure. `publish_release` uploads to
  Google Play before post-build archiving/fingerprinting—never re-trigger
  builds failing only in post-build steps (avoids duplicate releases). Sidecars
  sync `upstream/master` every 12h and update dependencies weekly.

## Architecture, Persistence & Networking

- **Stack, data layer & `ItemStore` invariant**: Jetpack Compose, Dagger/Hilt,
  Coil, DataStore, Media3 ExoPlayer, Google Cast, and Room + KSP DAOs
  (`UserDataDao`, `ServerDao`, `MusicQueueDao`). `AfinityDatabase` schema
  exports live under
  `app/schemas/com.makd.afinity.data.database.AfinityDatabase/` (v96;
  migrations in `DatabaseMigrations.kt`, incl. `MIGRATION_95_96` indexing
  `sources.itemId` and `mediastreams.sourceId`, verified by
  `DatabaseMigrationsRobolectricTest`). Core repos (`JellyfinMediaRepository`,
  `AppDataRepository`, `HomeSectionsRepository`) and music repos use
  `ItemStore` caching and `ApiClient`. `ItemStore` uses revision-based
  projection tracking: any method inserting/updating cached items (e.g.,
  `ItemStore.putCached` for disk-cache staleness tracking) must call
  `recordChanges(added)` to keep projections in sync.
- **Startup & Cast offloading**: `SessionManager` restores sessions
  optimistically at startup (skipping initial `refreshUserPolicy`) with async
  server address validation on `sessionScope`. `CastManager` offloads Dagger
  instantiation and Play Services checks to `Dispatchers.IO` before
  `Dispatchers.Main.immediate` for `CastContext.getSharedInstance`.
- **Permissions & foreground services**: Retains `CHANGE_WIFI_MULTICAST_STATE`
  and API 37+ `ACCESS_LOCAL_NETWORK` for mDNS (`LocalServiceDiscovery.kt`) with
  `android.hardware.wifi` `required="false"`
  (`AppManifestFeaturesRobolectricTest`). Declares
  `FOREGROUND_SERVICE_MEDIA_PLAYBACK` (`AudioService`) and
  `FOREGROUND_SERVICE_DATA_SYNC` (`MediaDownloadWorker`,
  `AbsMediaDownloadWorker`).

## Responsive Layout, Navigation & Rendering

- **Responsive & visual baseline**: Support phones, foldables
  (folded/unfolded), and tablets across compact, medium, and expanded window
  size classes without phone-portrait assumptions. Uses flat, zero-shadow
  themes (no card/drawer shadows, eliminating `ShadowCircularRRectOp`).
- **Navigation & drawers**: `NavigationPreferenceDefaults.kt` enables the
  drawer (`DEFAULT_NAVIGATION_DRAWER_ENABLED = true`,
  `DrawerLibrariesMode.EACH`) and `side_sheet_enabled = true` (landscape +
  unfolded foldables). Sub-screen `NavigationBar`/`NavigationRail` slide
  animations use standalone `NavigationSuiteState.kt` in Material 3
  `NavigationSuiteScaffold`. `AppModalNavigationDrawer` wraps
  `ModalWideNavigationRail` with zeroed paddings and `statusBarsPadding()` for
  full-bleed rendering without a `20.dp` trailing seam. On unfolded
  foldables/tablets (`windowWidth >= 600.dp && windowHeight >= 500.dp`,
  disabled on TV via `shouldPinNavigationDrawer`), `AppPinnedNavigationDrawer`
  pins a `240.dp` floating card (`16.dp` inset, `24.dp` radius, `0.25x`
  downscaled `PinnedDrawerBlur.kt` backdrop, `0.66f` tint) across authenticated
  sub-screens. `AfinityScreen` applies `LocalPinnedDrawerStartInset`
  (`256.dp`/`272.dp`); full-bleed carousels opt out
  (`insetContentForPinnedDrawer = false`) and apply start inset via
  `contentPadding` (`CardDimensions.RowContentPadding = 16.dp`,
  `LocalDetailEdgePadding`, `PortraitDetailLayout(edgeToEdgeItems = true)`).
- **Item routing**: `dispatchLibraryGridClick` and `dispatchGalleryItemClick`
  (`LibraryItemClick.kt`, `LibraryContentScreen.kt`) route `AfinityVideo`
  via `onItemClick` to `ItemDetailScreen`/`VideoDetailContent` in grid/folder
  and gallery views (exposing offline downloads and media options instead of
  immediate playback). `NavController.navigateToItem` (`MainNavigation.kt`)
  passes explicit item-type lookup hints (`"Video"` for `AfinityVideo`,
  `"MusicVideo"` for `AfinityMusicVideo`) for direct offline lookup.
- **Top-bar blur & scroll performance (`120Hz` unfolded & TV)**:
  `TopBarProgressiveBlur.kt` (`Modifier.topBarBlurBackdrop`, extending `16.dp`
  below the bar) renders a single-pass `0.25x` `20.dp` blur masked by a
  smoothstep gradient driven by `rememberTopBarScrollProgress` (`450.dp` hero
  ramp, `64.dp` without hero, `0f` on TV). Replaces Material 3 `Card` with
  `MediaCardContainer`, renders card metadata in single-node `MediaMetadataRow`
  (`MetadataRowNode`, `CardRatingPainters`, shared
  `measureMetadataOverflowRow`), avoids offscreen `alpha = 0.99f` +
  `BlendMode.DstIn` saveLayers in `HeroCarousel`/`PortraitDetailLayout`,
  downsamples `HeroTone` (`160x90`) and `UserImageStore` avatars (`256px`), and
  pauses focus-pulse animations while scrolling.

## Android TV, Focus & Launcher

- **TV chrome, home & detail focus**: `MainActivity` and `PlayerActivity` run
  on Android TV (`LEANBACK_LAUNCHER`, `LocalIsTelevision`,
  `PlayerRemoteKeyHandler`). In TV mode, `AfinityTopAppBar` uses `60.dp`
  height, a `40.dp` back button, and
  `LocalMinimumInteractiveComponentSize = Dp.Unspecified` wrapping
  `AfinityTopBar`/`AfinityTopBarButton` (preserving `Focusability` touch-mode
  gating without unconditional `canFocus = true`). `HomeScreen` caps
  `HeroCarousel` at `2/3` height (`HeroTvHeightFraction`), adds D-pad
  `HeroTvPagerControls`, pins hero `BringIntoView` to `(0, 0)`
  (`tvHeroPinBringIntoViewToTop`), focuses the first content row below the hero
  (`HomeTvFocus.kt`, `LocalCardRowInitialFocusRequester`), hides the
  scroll-to-top FAB (`shouldShowHomeScrollToTop`), gates top-bar focus to the
  top row, and resets via `HomeTvResetToInitialEffect` /
  `CardRowInitialTargetHandle`. Detail screens and playback side sheets focus
  the primary Play button immediately.
- **Focus & click indication**
  (`app/src/main/java/com/makd/afinity/ui/theme/FocusIndication.kt`): Covers
  explicit `focusOutline`/`focusScale` (`FocusScaleNode`, elevating z-order in
  `measure` without `.zIndex(...)`) and implicit `LocalIndication`
  (`FocusScaleIndication`/`FocusScaleIndicationNode`).
  `FocusOutlinePulseController` (`ValueAnimator`) draws a pulsing `3.dp`
  high-contrast border, dark halo, and top-down sheen in the draw phase
  (suppressed in `InputMode.Touch` on non-TV); `drawFocusHighlight`,
  `Modifier.focusOutline`, `FocusScaleElement`, and `FocusScaleNode` support
  `outset: Dp` for an exterior ring around solid white controls (e.g.,
  Play/Pause) without interior sheen. `FocusPressFeedbackController` runs a
  `75ms` press-in, `80ms` hold (`ClickFeedbackHoldMs`), and `StiffnessMedium`
  non-bouncing release rebound (`PressInteraction` in
  `FocusScaleIndicationNode`; passive `KeyInputModifierNode` +
  `PointerInputModifierNode` in `FocusScaleNode` with stale/cancelled `KeyUp`
  handling and touch suppression). `resolvePressedScale`
  (`PressedFocusLiftRetention = 0.5f`), `resolveFocusPressScale`, and
  `resolveFocusHighlightVisuals` (`FocusHighlightCache`) retain half the focus
  lift on press (`1.14f -> 1.07f`, `1.06f -> 1.03f`, `1.03f -> 1.015f`;
  respecting `focusedScale <= 1f` and interpolating monotonically to `1f` on
  mid-press focus loss) with softened sheen/glow (`0.24f`/`0.12f`/`0.50f`,
  border alpha `1.0f`) and no idle allocations.
- **Rewind banner & alphabet scroller TV focus**: `RewindBanner.kt` separates
  the clickable banner surface and dismiss `X` `IconButton` into sibling
  focusables inside a non-clickable root `Box` (linked via `focusProperties`
  end/start, `LocalCardRowInitialFocusRequester`, and `zIndex(2f)` on dismiss).
  `HomeTvFocus.kt`/`HomeScreen.kt` track it via `YOUR_YEAR_BANNER_ROW_KEY` and
  `showYearBanner` in `resolveInitialTvFocusTarget`,
  `resolveTopmostTvFocusRowKey`, and `HomeTvRowBox`, calling
  `recoverFocusAfterRowDismissed` on TV dismissal. `AlphabetScroller` uses
  `focusOutline`, `PauseFocusPulseWhileScrolling`, and
  `resolveAlphabetLetterStyle` to distinguish TV D-pad focus from active
  letter-filter selection, with a `44.dp` TV rail and `LazyColumn`
  `contentPadding` preventing `1.14f` outline clipping.
- **Optional TV launcher** (`com.makd.afinity.tvlauncher/`,
  disabled-by-default `.TvLauncherAlias`): Adds a pinned apps row
  (`tv_launcher_pinned_apps` via `TvPinnedAppsStore` + `TvAllAppsTile`),
  `TvLauncherAppsDialogContent` (initial focus at index `0` via
  `rememberTvInitialFocusRequester`), `TvLauncherFallbackPanel` when logged
  out, `NetworkTransport` Ethernet/Wi-Fi indicator (`ic_ethernet.xml`), and
  `TvLauncherManager.disableAlias` safeguards (settings docs remind to
  re-enable `launcherx` and `setupwraith` before disabling).

## Video & Audio Playback

- **Video playback, PiP & seekbar**: `PlayerViewModel` drives ExoPlayer across
  offline files, DirectPlay, and automatic transcode fallback
  (`retryWithTranscodeFallback` / `forceTranscodeFallback = true` on
  decode/container errors) with atomic `StateFlow.update`.
  `PlayerWrapperViewModel` initializes `_isLoading = true` to avoid flashing
  `'Failed to load media'` on frame 1. `PlayerActivity` wraps PiP calls in
  `PlayerPipHelper` (`safeSetPictureInPictureParams`,
  `safeEnterPictureInPictureMode`) to avoid TV HOME launcher task crashes.
  Non-live seekbar (`PlayerControls.kt`, `SeekBarTimestamps.kt`) stacks current
  and total/`-remaining` timestamps (`focusProperties { canFocus = false }`)
  above the slider (`overlayBottomPadding = 116.dp`, `seekBarAnchor` clearing
  `TrickplayPreview`); TV mode uses `PlayerSeekBarDpadController`,
  `TvSeekBarThumb` (`10.dp` -> `20.dp`), `PlayerOverlayBackdrop`,
  `rememberPlayerOverlayInitialFocusRequester`, and
  `TransportSeekBarTvStyle.kt` (larger thumb, halo ring, thicker track while
  preserving unfocused phone/touch and screenshot test baselines).
- **Audio engines, playback speed & spoken-word UI**: `AudioService.kt` runs
  `ActiveEngine.MUSIC` (`MusicQueueManager`) and `ActiveEngine.ABS` (Jellyfin
  audiobooks/podcasts via `AudiobookshelfPlayer`, `JellyfinAudiobookStarter`,
  `JellyfinPodcastStarter`), both using `C.AUDIO_CONTENT_TYPE_MUSIC` to duck
  rather than pause on notifications. `LibraryPlaybackSpeedStore` persists
  per-library speeds (`0.5x-3.0x`) under `playback_speed_abs_<libraryId>` and
  `playback_speed_jf_<libraryId>` with cached offline mappings, re-applied in
  `AudioService.playResolved()`. Jellyfin podcasts (Music-library `Audio`
  tracks) route to `AudiobookshelfPlayerScreen` (via
  `AudiobookshelfPlayerViewModel`, `AudiobookshelfPlayer`, `AudioService`,
  `LastPlaybackStore`) instead of `MusicPlayerScreen` for spoken-word controls
  (skip silence, smart rewind, custom seek steps, speed bar, end-of-episode
  sleep timer, rewind/forward mini-player) without music-only UI.
  `MusicCastRemote` hides Cast lyrics when `isPodcast`; `AudioPlayerScaffold`
  uses `basicMarquee` for overflowing titles, shows podcast show/album via
  `displayAuthor`, and restricts favorite to music; `MusicBrowseScreen` hides
  queue/instant mix/radio/playlist actions for podcast libraries via nullable
  actions in `TracksHeaderPanel` and `MusicLibraryScreen`. Audio player modals
  and controls (`AudiobookshelfPlayerScreen`, `TransportControls`,
  `EqualizerBottomSheet`, `ChapterSelector`, `PlaybackSpeedSelector`,
  `AudioMiniPlayer`) use `rememberTvInitialFocusRequester` and TV focus rings
  for D-pad navigation.
- **External touch scrubbing policy**
  (`app/src/main/java/com/makd/afinity/player/NotificationScrubPolicy.kt`):
  Unconditionally disables SystemUI notification, lock screen, Wear OS, and
  Android Auto scrubbing (no user setting) when `ActiveEngine.ABS` is active
  or `ActiveEngine.MUSIC` plays a Jellyfin podcast; in-app seeking
  (`AudiobookshelfPlayer`, `MusicPlaybackManager`) and music notification
  scrubbing stay enabled. `AudioService.kt` tracks `isPlayingJellyfinPodcast`
  and `lastNotificationScrubDisabled` across engine/lifecycle transitions,
  gating `Player.COMMAND_SEEK_IN_CURRENT_MEDIA_ITEM` in
  `AudioServiceCallback.onConnect` and refreshing connected controllers via
  `NotificationScrubPolicy.updateSessionScrubCommands(...)`.

## Continue Listening, Progress Sync & Offline Downloads

- **Podcast & offline progress sync**: Jellyfin podcast episodes (`Audio`
  items) sync via `UserDataApi` in `PodcastProgressTracker` (bypassing
  `SessionApi`), kept in `JellyfinAudiobookReporter` with `latestPodcastTrack`
  serialized under `reportOrder.withLock`. `PodcastProgressTracker` validates
  session keys during background refreshes, uses `allowCompletion` so periodic
  syncs/pauses do not prematurely mark played, and reports outgoing position
  before `clearMediaItems()` since `< 10,000 ms` clears resume state. Offline
  progress persists in Room `userdata` (`toBeSynced = true`, scoped by
  `userId`, `itemId`, `serverId`), overlays online responses
  (`withPendingUserData`), and clears atomically via
  `UserDataDao.markUserDataSyncedIfUnchanged` / `updateSyncedPlaybackState`.
- **Home Continue Listening & Latest rows**: Queries `Filters=IsResumable`
  (incl. hidden libraries), merges Jellyfin audiobooks/podcasts sorted by
  `lastPlayedDate`, coordinates cross-engine autoplay + Up Next
  (`ContinueListeningQueue`), and resumes immediately on tap (`autoPlay = true`
  on `AUDIOBOOKSHELF_PLAYER_ROUTE`, synchronous `isMusicCasting` check in
  `MusicPlayerViewModel.playOrResumeTrack`). Latest Podcasts/Audiobooks sort
  via `sortedByRecency()` and open `PodcastEpisodeDetailScreen` from album/home
  taps.
- **Offline-first audiobooks & podcasts**: `AudiobookDetailViewModel` and
  `MusicAlbumViewModel` render downloaded items local-first from Room download
  stores with silent background refresh when online, preserving local `file://`
  assets/URIs and pending `toBeSynced` Room userdata. Audiobook playback
  (`JellyfinAudiobookStarter`, `JellyfinAudiobookLoader`) starts/resumes
  downloaded books without blocking on network (`preferDownloaded = true`) via
  bulk `AudiobookDownloadStore.localFiles(partIds)`. For `BaseItemKind.AUDIO`
  podcast downloads, `JellyfinDownloadRepository.startDownload()`
  (`ensureCachedMusicAlbum()`) and `MediaDownloadWorker.ensureItemInDatabase()`
  cache the parent `MusicAlbum` alongside `music_tracks` without overwriting
  existing rows (populating `track.album` and `DownloadDto.seriesName`) for
  instant offline playback with show names in the player, mini bar, and
  notification. `LocalPodcastTrack.kt` (`loadLocalPodcastTrack()` falling back
  to `databaseRepository.getMusicAlbum()` when `track.album` is blank;
  `mergeLocalPodcastTrackAssets()` for asset merging, show names, and
  background backfill) powers `JellyfinPodcastStarter.loadDownloadedEpisode()`,
  overlaying `fallbackTrack` and non-stale `ItemStore` metadata (preferring
  non-stale `ItemStore`) to avoid stale filenames after server renames. When
  online, `JellyfinPodcastStarter.scheduleLocalMetadataRefresh` runs a
  non-blocking refresh to persist targeted Room updates
  (`MusicTrackDao.updateMetadata`, `ServerDatabaseDao.updateDownloadMetadata`),
  publish to `ItemStore`, and push live title/show updates to
  `AudiobookshelfPlaybackManager`, `AudiobookshelfPlayer`, and
  `JellyfinAudiobookReporter`.

## Auto-Download & WebSocket Sync

- **Auto-download manager** (`com.makd.afinity.data.autodownload`): Combines 4h
  periodic WorkManager sync, 15m throttled foreground sync, and 2s-debounced
  WebSocket `itemsAdded` triggers with a 6h retry cooldown. Tracks auto-managed
  IDs separately from manual downloads, deletes completed items via
  `PlayedItemEventBus`, and checks cross-user references before deleting shared
  `shows/` or `music/` directories.
- **Reconnection & foreground resync**: `JellyfinWebSocketManager` binds its
  WebSocket to `ProcessLifecycleOwner` via
  `repeatOnLifecycle(Lifecycle.State.STARTED)` (so backgrounded sessions miss
  `LibraryChangedMessage`). Foreground reconnect or connectivity recovery
  triggers `JellyfinWebSocketManager.scheduleResync()` and
  `JellyfinServerRepository` to emit `RefreshTrigger.CONTENT_RESYNC` /
  `LIBRARY_CHANGED` on `MediaRefreshBus` (observed by `AppDataRepository` and
  `LibraryContentViewModel`).
- **Sync triggers & deduplication**: `AutoDownloadManager` merges
  `RefreshTrigger.CONTENT_RESYNC`, `RefreshTrigger.LIBRARY_CHANGED`, WebSocket
  `itemsAdded`, and warm foreground resume (`onAppForegrounded()` via
  `autoDownloadForegroundObserver` in `AfinityApplication` after 30s away) to
  call `scheduler.triggerSyncNow(wifiOnly, replace = true)`. It retries
  cold-start library fetch failures, deduplicates foreground/`CONTENT_RESYNC`
  triggers against recent or in-flight recovery syncs to avoid
  `ExistingWorkPolicy.REPLACE` thrashing, and resets its 15m throttle (with
  `replace = true`) when the server URL switches after optimistic startup,
  reachability recovers, or offline mode is exited.
