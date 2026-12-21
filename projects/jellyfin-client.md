---
topic: jellyfin-client
category: project
tags: [project, jellyfin-client]
updated_at: 2026-12-21T07:34:41.111901+00:00
compacted_at: 2026-12-21T07:34:41.111901+00:00
compacted_bullets: 29
compacted_chars: 26057
confidence: 0.95
---

# Project: Jellyfin-Client

## Repository, Fork & Upstream Sync

- **Identity & branding**: Android Kotlin (`:app`, `:benchmark`, ~908 tracked
  source files / ~215k LOC) at `/workspace/jellyfin-client`
  (`klinker41/jellyfin-client`, `master` on `origin`, Antigravity ID
  `1b308a30-734d-4f96-9d7c-ebcc3699d0da`), forked from `MakD/AFinity`
  (`upstream/master`, synced through `v0.12.13-beta`) to replace Symphonium.
  App ID `xyz.klinker.jellyfin` (`.debug`, `.nightly`, macrobenchmarks);
  upstream namespace `com.makd.afinity`. Fork strings
  (`@string/launcher_name` = `Jellyfin`, `resValue` `Jellyfin Nightly`) live in
  `app/src/main/res/values/fork_strings.xml`; `BrandingRobolectricTest` guards
  against `AFinity` leaks in English strings/paths (e.g. `Pictures/Jellyfin`).
  Because it is tightly coupled, it is the only workspace project that
  meaningfully benefits from lightweight local code-graph or symbol navigation.

- **Mergeability (`AGENTS.md`, `jellyfin-upstream-sync`)**: Keep upstream
  edits/indentation surgical; avoid broad refactors, repo-wide formatting on
  upstream files, and multi-module/KMP restructures (`R.*`, Hilt, `Timber`,
  `Context`, `java.*` coupling). Isolate custom logic and unit tests
  (`app/src/test/`) in standalone files.

- **Discard on sync**: `.github/workflows/`, `libmpv`/MPV
  (`MpvDeviceCheckItem`, `MpvConfigEditorDialog`), GitHub self-updater
  (`UpdateAvailableDialog`, `REQUEST_INSTALL_PACKAGES`; cancel legacy
  `update_check_worker` in `AfinityApplication.kt`), MPV/self-update strings,
  `coil-gif` params (`animationRepeatCount` on `AsyncImage`/`UserAvatar`),
  non-English locales (`values-*`), Watch Paths (`watchpath`, keep core
  Jellyfin improvements), removed hero helpers in `AppDataRepository.kt`, and
  upstream-only modules (`HomeSectionsRepository.kt`, `LastFmRepository.kt`,
  `WikidataAwardsRepository.kt`, `AbsRewindViewModel.kt`, `LicensesScreen.kt`,
  plus removed subsystems below). Retain `MediaRepository` and
  `JellyfinMediaRepository` optimizations.

- **Adopted upstream & preserved hooks**: Adopted Navigation 3 (`NavKey`,
  `currentKey`), `ImageRef` (`imageBase`, `ImageUrlResolver`), and landscape
  `HeroCarousel` split-layout. Preserve: `MainNavigation.kt`
  (`onPodcastEpisodeClick`), `ItemDetailScreen.kt` (`localTrailers`,
  `versionPositions`, `widthSizeClass`, `rememberDetailTopBarBlurState`,
  `ReportDrawnAfterFirstFrame`), `AfinityTopAppBar.kt` (TV focus,
  pinned-drawer insets), `LoginScreen.kt` (TV launcher),
  `AudioMiniPlayerOverlay.kt` (isolated state), ExoPlayer-only settings,
  offline/download/speed-store in `JellyfinAudiobookLoader.kt`/
  `JellyfinAudiobookStarter.kt`, and long-form audio hooks
  (`continueListeningQueue`, `libraryPlaybackSpeedStore`,
  `continueListeningQueue.clear()` in `AudiobookshelfPlayer.closeSession`,
  `startContinueListeningJumpListener()` in `AudioService`).

## Scope & UX Defaults

- **Retained core**: Movies, TV, Music, Jellyfin Audiobooks/Podcasts, Books
  (EPUB/Readium, PDF/`PdfRenderer`), Live TV, Chromecast,
  multi-server/multi-user/Quick Connect, offline/auto-downloads, manual audio
  extras (Sleep Timer, Equalizer, Skip Silence), BlurHash placeholders,
  item-level admin actions, foldable pinned drawer, Android TV/launcher.

- **Removed subsystems**: Audiobookshelf backend, Server Admin Control Panel &
  metadata editors, Jellyseerr/Requests/ServicesHub/ExternalTitles, external
  metadata APIs & SubtitleDB/subtitle search (dropped Retrofit &
  `retrofit-kotlinx-serialization`), Audio Widget, Theme Music, Comics
  (`me.zhanghai.android.libarchive`), SyncPlay, Watchlist, Log Viewer, Backup,
  Licenses/Changelog, ASS/SSA (`ass-media`), `coil-gif`, Lottie, Custom Home
  sections, Watch Paths, spoiler blur, and Playback -> Controls toggles (incl.
  auto-scheduled Bedtime Timer).

- **UX & English-only**: Normal cards, separate Next Up row, full-bleed hero,
  System light/dark dynamic theme, `Google Sans Flex` via GMSCore Downloadable
  Fonts (only `inter_bold_digits.ttf` bundled for ranked cards). Home omits
  Libraries and Photos (`CollectionType.Photos`) rows while keeping Music
  Videos, unplayed Home Videos, and drawer library nav (incl. Photos). Retained
  settings: playback, download/storage, switch session, offline media, manage
  servers, authorize quick connect. Stripped 19 `res/values-*` locales,
  `assets/flags/`, `CircleFlag`, `coil-svg`/`SvgDecoder`,
  `generateLocaleConfig`, and App Language Picker; `MediaLanguageFlags` renders
  ISO code pills.

## Build, Verification & CI

- **Toolchain & SDK (`gradle/libs.versions.toml`, `app/build.gradle.kts`)**:
  `minSdk = 34` (lowered from 35 in `26b1d496` for Android TV; `README.md` still
  says "Android 15+"), `targetSdk = 37` (`android-37.2`, `build-tools/37.0.0`,
  JDK 21). API 35+/37+ runtime guards in `BookPages.kt` (`PdfRenderer` text)
  and `LocalNetworkPermission.kt` (no `NewApi` errors in `lintDebug`). Gradle
  `9.9.4`, AGP `9.5.3` (`android.newDsl=true`), Media3 `1.11.1`, `ktfmt`
  `0.29.0`, `mockk` `1.14.13`, `screenshot-validation-api` `0.0.1-alpha18`.
  Keep core library desugaring (Readium AAR) and `slf4j-api` on the runtime
  classpath before `SdkLogBridge.install()`.

- **Packaging & tuning (`app/build.gradle.kts`, `gradle.properties`)**:
  `arm64-v8a`/`armeabi-v7a` ABI splits named `jellyfin-client-v<versionName>`
  (`base.archivesName`). `isBundleBuild` toggles `splits.abi` globally on any
  `bundle*` task—run `:app:bundleRelease`/`:app:bundleNightly` separately from
  `assembleDebug`, lint, or tests. Keep default uncompressed (`Stored`)
  packaging (never `useLegacyPackaging = true` for `dex`/`jniLibs`, reverted
  `e9d8db66`), `excludes += "/DebugProbesKt.bin"`, and
  `jniLibs { pickFirsts += "**/libc++_shared.so" }`; ships only
  `libffmpegJNI.so` (`media3-ffmpeg-decoder`), `libdatastore_shared_counter.so`
  (`datastore-core`), and `libandroidx.graphics.path.so` (`graphics-path`).
  Release APK declares `minSdkVersion='34'`, `LEANBACK_LAUNCHER`, and DEX v039.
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

- **Testing & screenshot conventions**: Every UI change must add or update a
  screenshot test (`AGENTS.md`, `## Verification`), and every modified
  reference PNG must be visually inspected against `HEAD` before committing
  (especially during upstream merges). Expose stateless overloads with
  `@ScreenshotWindowPreviews` across phone/foldable/tablet configs.
  `ScreenshotPreviewAnnotations.kt` defines `@ScreenshotTvPreview`
  (`UI_MODE_NIGHT_YES | UI_MODE_TYPE_TELEVISION`, `960dp × 540dp`);
  `ScreenshotPreviewHost` takes optional `isTelevision: Boolean? = null`
  (falling back to `LocalIsTelevision.current`); TV home reference tests live
  in `HomeTvScreenshotTest.kt`. Prefer `FakeApiClient`/`MockWebServer` over
  `mockkConstructor` on Jellyfin SDK classes; mock `android.net.Uri.encode` in
  JVM route tests (`DestinationRouteTest`); use
  `androidx.compose.ui.test.junit4.v2.createComposeRule` with
  `ComposeUiTestConfig(inputMode = InputMode.Keyboard)` in Robolectric TV tests
  (`TvFocusNavigationRobolectricTest`, `TvLauncherUiRobolectricTest`); use
  `StandardTestDispatcher()` in `PlayerViewModelRobolectricTest` so
  `createExoPlayer()` resumes on main after `withContext(Dispatchers.Default)`;
  cover focus indication via native-graphics Robolectric tests
  (`FocusIndicationRobolectricTest.kt`); and test UI rendering regressions with
  `@GraphicsMode(GraphicsMode.Mode.NATIVE)` pixel sampling (e.g.,
  `DetailScreenUxFollowupRobolectricTest.kt` renders `LandscapeDetailLayout`
  directly rather than asserting only `TopBarBlurState` flags).

- **CI & publishing**: Jenkins
  (`https://jenkins.klinker.computer/job/jellyfin-client/`, config on
  `unraid-nas` at
  `/mnt/user/docker/jenkins/home/jobs/jellyfin-client/config.xml`, logs at
  `.../builds/<build-number>/log`, polling `master` `H/15 * * * *` on
  `jenkins-android-agent`/`unraid-server-android-agent`) runs checks, publishes
  via `fastlane android publish_release` (`PLAY_TRACKS` `internal,alpha`;
  `PLAY_RELEASE_STATUS` `completed`; version code
  `app.versionCode * 10000 + BUILD_NUMBER`) and `publish_nightly` when
  credentials exist, and alerts Slack on failure. Never re-trigger builds that
  fail only post-upload (Play upload precedes archiving/fingerprinting; avoids
  duplicate releases). Sidecars sync `upstream/master` every 12h and update
  deps weekly.

## Architecture, Persistence & Networking

- **Stack, `ItemStore` & DB**: Jetpack Compose, Dagger/Hilt, Coil, DataStore,
  Media3 ExoPlayer, Google Cast, Room + KSP DAOs (`UserDataDao`, `ServerDao`,
  `MusicQueueDao`). `AfinityDatabase` schemas live in
  `app/schemas/com.makd.afinity.data.database.AfinityDatabase/` (v97;
  `DatabaseMigrations.kt`, incl. `MIGRATION_95_96` indexing
  `sources.itemId`/`mediastreams.sourceId` tested by
  `DatabaseMigrationsRobolectricTest`, and v97 `ImageRefMigration` clearing
  `home_cache` and rewriting image refs to `ImageRef`). Core/music repos
  (`JellyfinMediaRepository`, `AppDataRepository`) use `ItemStore` and
  `ApiClient`. Invariant: any insert/update to cached items (e.g.
  `ItemStore.putCached`) must call `recordChanges(added)` to keep
  revision-based projections in sync.

- **Startup & Cast**: `SessionManager` restores sessions optimistically
  (skips initial `refreshUserPolicy`) with async server address validation on
  `sessionScope`. `CastManager` offloads Dagger instantiation and Play
  Services checks to `Dispatchers.IO` before `Dispatchers.Main.immediate` for
  `CastContext.getSharedInstance`.

- **Manifest, permissions & services**: Retains `CHANGE_WIFI_MULTICAST_STATE`
  and API 37+ `ACCESS_LOCAL_NETWORK` for mDNS (`LocalServiceDiscovery.kt`).
  `AndroidManifest.xml` marks `android.hardware.touchscreen`,
  `android.software.leanback`, and `android.hardware.wifi` as `required="false"`
  (`AppManifestFeaturesRobolectricTest`). Declares
  `FOREGROUND_SERVICE_MEDIA_PLAYBACK` (`AudioService`) and
  `FOREGROUND_SERVICE_DATA_SYNC` (`MediaDownloadWorker`,
  `AbsMediaDownloadWorker`).

## Responsive Layout, Navigation & UI Performance

- **Baseline & drawers**: Support phones, foldables (folded/unfolded), and
  tablets across compact/medium/expanded window classes with flat, zero-shadow
  themes (avoids `ShadowCircularRRectOp`). `NavigationPreferenceDefaults.kt`
sets
  `DEFAULT_NAVIGATION_DRAWER_ENABLED = true`, `DrawerLibrariesMode.EACH`, and
  `side_sheet_enabled = true` (landscape + unfolded foldables). Sub-screen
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

- **Item routing**: `dispatchLibraryGridClick` / `dispatchGalleryItemClick`
  (`LibraryItemClick.kt`, `LibraryContentScreen.kt`) route `AfinityVideo` to
  `ItemDetailScreen`/`VideoDetailContent` via `onItemClick` (exposing downloads
  and media options instead of instant playback). `NavController.navigateToItem`
  (`MainNavigation.kt`) passes lookup hints (`"Video"`, `"MusicVideo"`) for
  direct offline lookup.

- **Top-bar blur & 120Hz scrolling**: `TopBarProgressiveBlur.kt`
  (`Modifier.topBarBlurBackdrop`, extends `16.dp` below bar) renders a
  single-pass `0.25x` `20.dp` smoothstep-masked blur via
  `rememberTopBarScrollProgress` (`450.dp` hero, `64.dp` no-hero, `0f` TV).
  Removed upstream `ScrolledTopBarScrim` from `LandscapeDetailLayout.kt`
  (merge `0d32bd76` / upstream `35382afa`) because its opaque near-black bar
  inside `topBarBlurSource` broke the blur on scroll. Uses `MediaCardContainer`
  instead of M3 `Card`; single-node `MediaMetadataRow` (`MetadataRowNode`,
  `CardRatingPainters`, `measureMetadataOverflowRow`); drops offscreen
  `alpha = 0.99f` + `BlendMode.DstIn` saveLayers in
  `HeroCarousel`/`PortraitDetailLayout`; downsamples `HeroTone` (`160x90`) and
  `UserImageStore` avatars (`256px`); and pauses focus-pulse animations while
  scrolling.

## Android TV, Focus & Launcher

- **TV chrome, scaling & focus**: `MainActivity` and `PlayerActivity` run on TV
  (`LEANBACK_LAUNCHER`, `LocalIsTelevision`, `PlayerRemoteKeyHandler`). TV
  `AfinityTopAppBar` uses `60.dp` height, a `40.dp` back button, and
  `LocalMinimumInteractiveComponentSize = Dp.Unspecified` around
  `AfinityTopBar`/`AfinityTopBarButton` (preserves `Focusability` touch-mode
  gating without unconditional `canFocus = true`). `CardDimensionsTv.kt`
  defines `TvCardWidthScale = 0.75f` and
  `resolveTvScaledCardWidth(baseWidth, isTelevision)` (applied via
  `LocalIsTelevision.current` in `CardDimensions.defaultPosterWidth()`) so TV
  grids (`gridCells()`, `staggeredGridCells()`, `landscapeGridCells()`) scale
  to 0.75x while phones, foldables, tablets, and `TvAppTileWidth` (`176.dp` in
  `TvAppsRowSection.kt`) stay unchanged. `HomeScreen` caps `HeroCarousel` at
  `2/3` (`HeroTvHeightFraction`), adds `HeroTvPagerControls`, pins
  `BringIntoView` to `(0, 0)` (`tvHeroPinBringIntoViewToTop`), focuses the
  first row below the hero (`HomeTvFocus.kt`,
  `LocalCardRowInitialFocusRequester`), hides the scroll-to-top FAB
  (`shouldShowHomeScrollToTop`), gates top-bar focus to the top row, and resets
  via `HomeTvResetToInitialEffect`/`CardRowInitialTargetHandle`. Detail screens
  and playback side sheets focus primary Play immediately.

- **Focus & press indication** (`ui/theme/FocusIndication.kt`): Explicit
  `focusOutline`/`focusScale` (`FocusScaleNode` elevates z-order in `measure`,
  no `.zIndex(...)`) and implicit `LocalIndication`
  (`FocusScaleIndication`/`FocusScaleIndicationNode`).
  `FocusOutlinePulseController` (`ValueAnimator`) draws a pulsing `3.dp` border,
  dark halo, and top-down sheen (suppressed in non-TV `InputMode.Touch`).
  `drawFocusHighlight`, `focusOutline`, `FocusScaleElement`, and
  `FocusScaleNode` support `outset: Dp` for an exterior ring on white controls
  without interior sheen. `FocusPressFeedbackController` runs `75ms` press-in,
  `80ms` hold (`ClickFeedbackHoldMs`), and `StiffnessMedium` non-bouncing
  rebound (`PressInteraction` in `FocusScaleIndicationNode`; passive
  `KeyInputModifierNode` + `PointerInputModifierNode` in `FocusScaleNode` with
  stale/cancelled `KeyUp` handling and touch suppression). `resolvePressedScale`
  (`PressedFocusLiftRetention = 0.5f`), `resolveFocusPressScale`, and
  `resolveFocusHighlightVisuals` (`FocusHighlightCache`) retain half the focus
  lift (`1.14f->1.07f`, `1.06f->1.03f`, `1.03f->1.015f`; respects
  `focusedScale <= 1f`, interpolates to `1f` on mid-press focus loss) with
  softened sheen/glow (`0.24f`/`0.12f`/`0.50f`, border alpha `1.0f`) and no
  idle allocations.

- **Rewind banner & alphabet scroller**: `RewindBanner.kt` splits banner and
  dismiss `X` `IconButton` into sibling focusables in a non-clickable root `Box`
  (`focusProperties` end/start, `LocalCardRowInitialFocusRequester`,
  `zIndex(2f)` on dismiss). `HomeTvFocus.kt`/`HomeScreen.kt` track it via
  `YOUR_YEAR_BANNER_ROW_KEY` and `showYearBanner`
  (`resolveInitialTvFocusTarget`, `resolveTopmostTvFocusRowKey`,
  `HomeTvRowBox`), calling `recoverFocusAfterRowDismissed` on TV dismiss.
  `AlphabetScroller` uses `focusOutline`, `PauseFocusPulseWhileScrolling`, and
  `resolveAlphabetLetterStyle` to separate TV focus from active filter state,
  with a `44.dp` TV rail and `LazyColumn` `contentPadding` preventing `1.14f`
  clipping.

- **Optional TV launcher** (`com.makd.afinity.tvlauncher/`,
  disabled-by-default `.TvLauncherAlias`): Provides pinned apps
  (`tv_launcher_pinned_apps`, `TvPinnedAppsStore`, `TvAllAppsTile`),
  `TvLauncherAppsDialogContent` (focus index `0` via
  `rememberTvInitialFocusRequester`), `TvLauncherFallbackPanel` when logged out,
  `NetworkTransport` Ethernet/Wi-Fi icon (`ic_ethernet.xml`), and
  `TvLauncherManager.disableAlias` safeguards reminding users to re-enable
  `launcherx` and `setupwraith` before disabling.

## Video & Audio Playback

- **Video playback, PiP & seekbar**: `PlayerViewModel` runs ExoPlayer across
  offline files, DirectPlay, and transcode fallback
  (`retryWithTranscodeFallback`/`forceTranscodeFallback = true` on
  decode/container errors) with atomic `StateFlow.update`.
  `PlayerWrapperViewModel` starts with `_isLoading = true` to avoid a frame-1
  `'Failed to load media'` flash. `PlayerActivity` guards PiP via
  `PlayerPipHelper` (`safeSetPictureInPictureParams`,
  `safeEnterPictureInPictureMode`) to avoid TV HOME crashes. Non-live seekbars
  (`PlayerControls.kt`, `SeekBarTimestamps.kt`) stack non-focusable current and
  total/`-remaining` timestamps above the slider
  (`overlayBottomPadding = 116.dp`, `seekBarAnchor` clearing
  `TrickplayPreview`). TV uses `PlayerSeekBarDpadController`, `TvSeekBarThumb`
  (`10.dp` -> `20.dp`), `PlayerOverlayBackdrop`,
  `rememberPlayerOverlayInitialFocusRequester`, and `TransportSeekBarTvStyle.kt`
  (larger thumb, halo ring, thicker track) without altering phone/touch or
  screenshot baselines.

- **Audio engines, speed & spoken-word UI**: `AudioService.kt` hosts
  `ActiveEngine.MUSIC` (`MusicQueueManager`) and `ActiveEngine.ABS` (Jellyfin
  audiobooks/podcasts via `AudiobookshelfPlayer`, `JellyfinAudiobookStarter`,
  `JellyfinPodcastStarter`), both using `C.AUDIO_CONTENT_TYPE_MUSIC` for
  notification ducking. `LibraryPlaybackSpeedStore` persists per-library speeds
  (`0.5x-3.0x`) under `playback_speed_abs_<libraryId>` and
  `playback_speed_jf_<libraryId>` with offline mappings, re-applied in
  `AudioService.playResolved()`. Jellyfin podcasts (Music-library `Audio` items)
  route to `AudiobookshelfPlayerScreen` (`AudiobookshelfPlayerViewModel`,
  `AudiobookshelfPlayer`, `AudioService`, `LastPlaybackStore`) for spoken-word
  controls (skip silence, smart rewind, custom seek steps, speed bar,
  end-of-episode sleep timer, rewind/forward mini-player). `MusicCastRemote`
  hides Cast lyrics when `isPodcast`; `AudioPlayerScaffold` uses `basicMarquee`
  titles, `displayAuthor` show names, and music-only favorites;
  `MusicBrowseScreen` hides queue/mix/radio/playlist actions for podcast
  libraries via nullable actions in `TracksHeaderPanel` and
  `MusicLibraryScreen`. Audio modals/controls (`AudiobookshelfPlayerScreen`,
  `TransportControls`, `EqualizerBottomSheet`, `ChapterSelector`,
  `PlaybackSpeedSelector`, `AudioMiniPlayer`) use
  `rememberTvInitialFocusRequester` and TV focus rings.

- **External touch scrubbing policy** (`player/NotificationScrubPolicy.kt`):
  Always disables SystemUI notification, lock screen, Wear OS, and Android Auto
  scrubbing (no user setting) when `ActiveEngine.ABS` is active or
  `ActiveEngine.MUSIC` plays a Jellyfin podcast; in-app seeking
  (`AudiobookshelfPlayer`, `MusicPlaybackManager`) and music notification
  scrubbing stay enabled. `AudioService.kt` tracks `isPlayingJellyfinPodcast`
  and `lastNotificationScrubDisabled`, gating
  `Player.COMMAND_SEEK_IN_CURRENT_MEDIA_ITEM` in
  `AudioServiceCallback.onConnect` and refreshing controllers via
  `updateSessionScrubCommands(...)`.

## Progress Sync, Shelves & Offline Downloads

- **Podcast & offline progress sync**: Jellyfin podcasts sync via `UserDataApi`
  in `PodcastProgressTracker` (bypassing `SessionApi`), serialized with
  `latestPodcastTrack` under `reportOrder.withLock` in
  `JellyfinAudiobookReporter`. `PodcastProgressTracker` validates session keys
  on background refresh, gates played-marking with `allowCompletion`, and
  reports outgoing position before `clearMediaItems()` (`< 10,000 ms` clears
  resume state). Offline progress persists in Room `userdata`
  (`toBeSynced = true`, scoped by `userId`, `itemId`, `serverId`), overlays
  online responses (`withPendingUserData`), and clears atomically via
  `UserDataDao.markUserDataSyncedIfUnchanged`/`updateSyncedPlaybackState`.

- **Home shelves & season covers**: Continue Listening queries
  `Filters=IsResumable` (including hidden libraries), merges Jellyfin
  audiobooks/podcasts sorted by `lastPlayedDate`, coordinates cross-engine
  autoplay + Up Next (`ContinueListeningQueue`), and resumes on tap
  (`autoPlay = true` on `AUDIOBOOKSHELF_PLAYER_ROUTE`; synchronous
  `isMusicCasting` check in `MusicPlayerViewModel.playOrResumeTrack`). Latest
  Podcasts/Audiobooks sort via `sortedByRecency()` and open
  `PodcastEpisodeDetailScreen`. `latestHomeVideoSections` shows only unplayed
  `BaseItemKind.VIDEO` items from `CollectionType.HomeVideos` (skipping
  `CollectionType.Photos`, albums, folders), strips legacy non-video/played
  entries on restore, and overwrites `latest_home_videos_<cacheKey>`.
  `refreshHomeVideoShelves` is split from `refreshVideoShelves` so
  `refreshPlaybackSections` skips `MusicVideos`; wired through `HomeUiState`,
  `ItemProjection.projectHome`, `heldItemById`, `sectionsForDisplay`,
  `MediaChangeManager` played-item removal, and `LatestGalleryRowSection` at
  the bottom of `HomeSections.kt`. Home TV show cards swap in a season
  cover/blurhash only when exactly one non-missing season (`missing != true`)
  has unwatched episodes and a non-blank `primaryImageUrl` (Show Detail,
  Library, Favorites, Search unchanged), via `HomeShowSeasonCoverController`
  (`data/repository/home/HomeShowSeasonCover.kt`, inside `AppDataRepository`
  with no new constructor params). Persists JSON via `HomeCacheRepository` under
  `home_season_covers_<cacheKey>`, resolving online
  (`unplayedItemCount`/`played`) and offline (`episodes` filtered by
  `includedEpisodeIds`) with `Semaphore(6)`, generation-token invalidation on
  `clear()`, per-show sequence versioning, serialized `persistMutex`, transient
  empty-fetch preservation, and no-op `refreshShows()` write skipping.

- **Offline-first audiobooks & podcasts**: `AudiobookDetailViewModel` and
  `MusicAlbumViewModel` render downloaded items local-first from Room with
  silent online refresh, preserving `file://` URIs and pending `toBeSynced`
  userdata. Audiobooks (`JellyfinAudiobookStarter`, `JellyfinAudiobookLoader`)
  start/resume offline (`preferDownloaded = true`) via bulk
  `AudiobookDownloadStore.localFiles(partIds)`. For `AUDIO` podcast downloads,
  `JellyfinDownloadRepository.startDownload()` (`ensureCachedMusicAlbum()`) and
  `MediaDownloadWorker.ensureItemInDatabase()` cache parent `MusicAlbum` with
  `music_tracks` without overwriting existing rows (`track.album`,
  `DownloadDto.seriesName`). `LocalPodcastTrack.kt` (`loadLocalPodcastTrack()`
  falling back to `getMusicAlbum()`, `mergeLocalPodcastTrackAssets()`) backs
  `JellyfinPodcastStarter.loadDownloadedEpisode()`, overlaying `fallbackTrack`
  and preferring non-stale `ItemStore` metadata. Online,
  `JellyfinPodcastStarter.scheduleLocalMetadataRefresh` updates Room
  (`MusicTrackDao.updateMetadata`, `ServerDatabaseDao.updateDownloadMetadata`),
  `ItemStore`, and live title/show updates on `AudiobookshelfPlaybackManager`,
  `AudiobookshelfPlayer`, and `JellyfinAudiobookReporter`.

- **Auto-download & reconnection** (`com.makd.afinity.data.autodownload`):
  Runs 4h periodic WorkManager sync, 15m throttled foreground sync, and
  2s-debounced WebSocket `itemsAdded` triggers (6h retry cooldown). Tracks
  auto-managed IDs separately from manual downloads, deletes completed items
  via `PlayedItemEventBus`, and checks cross-user references before deleting
  shared `shows/` or `music/` directories. `AutoDownloadManager` consolidates
  `CONTENT_RESYNC`, `LIBRARY_CHANGED`, WebSocket `itemsAdded`, and warm resume
  (`onAppForegrounded()` via `autoDownloadForegroundObserver` in
  `AfinityApplication` after 30s away) into
  `scheduler.triggerSyncNow(wifiOnly, replace = true)`; retries cold-start
  library fetch failures, deduplicates foreground/`CONTENT_RESYNC` against
  recent or in-flight recovery syncs (avoiding `ExistingWorkPolicy.REPLACE`
  thrashing), and resets its 15m throttle (`replace = true`) on post-optimistic
  server URL switch, reachability recovery, or exiting offline mode.
  `JellyfinWebSocketManager` binds to `ProcessLifecycleOwner` via
  `repeatOnLifecycle(Lifecycle.State.STARTED)` (backgrounded sessions miss
  `LibraryChangedMessage`); reconnect/connectivity recovery calls
  `scheduleResync()`, and `JellyfinServerRepository` emits
  `RefreshTrigger.CONTENT_RESYNC`/`LIBRARY_CHANGED` on `MediaRefreshBus`
  (observed by `AppDataRepository` and `LibraryContentViewModel`).
