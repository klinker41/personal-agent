---
topic: jellyfin-client
category: project
tags: [project, jellyfin-client]
updated_at: 2026-12-05T07:53:19.644326+00:00
compacted_at: 2026-12-05T07:53:19.644326+00:00
compacted_bullets: 29
confidence: 0.95
---

# Project: Jellyfin-Client

## Repository, Fork & Upstream Sync

- Single-module Android Kotlin app (`:app` + `:benchmark`, 684 files / 152.5k
  LOC after 9-phase streamlining, down 42.4% from 1,112 files / 265k LOC) in
  `/workspace/jellyfin-client` (`klinker41/jellyfin-client`, branch `master`,
  Antigravity ID `1b308a30-734d-4f96-9d7c-ebcc3699d0da`), forked from
  `MakD/AFinity` (`upstream/master`) to replace Symphonium as a unified video,
  music, audiobook, and podcast client. Uses app ID `xyz.klinker.jellyfin`
  (`.debug`, `.nightly`, macrobenchmarks) with upstream namespace
  `com.makd.afinity`, isolates fork strings (`@string/launcher_name` =
  `Jellyfin`, `resValue` `Jellyfin Nightly`) in
  `app/src/main/res/values/fork_strings.xml` to avoid upstream/Weblate
  conflicts, and enforces rebranding via `BrandingRobolectricTest` (fails if
  `AFinity` leaks into English strings or paths like `Pictures/Jellyfin`).

- Upstream mergeability (`AGENTS.md` removal manifest +
  `jellyfin-upstream-sync` conflict/cleanup rules): keep upstream-file edits
  and indentation surgical, avoid broad refactors, repo-wide formatting on
  upstream files, or multi-module/KMP restructures (heavy `R.*`, Hilt,
  `Timber`, `Context`, and `java.*` coupling), and isolate custom logic and
  unit tests (`app/src/test/`) in standalone files.

- Intentional removals & preserved upstream-file edits: keep `libmpv`/MPV
  (`MpvDeviceCheckItem`, `MpvConfigEditorDialog`) and the GitHub self-updater
  (`UpdateAvailableDialog`, `REQUEST_INSTALL_PACKAGES`) removed, strip newly
  added MPV/self-update strings on merges, and cancel legacy
  `update_check_worker` jobs in `AfinityApplication.kt`. Preserve custom hooks
  across merges: `MainNavigation.kt` (`onPodcastEpisodeClick`),
  `ItemDetailScreen.kt` (`localTrailers`, `versionPositions`, `widthSizeClass`,
  `rememberDetailTopBarBlurState`, `ReportDrawnAfterFirstFrame`),
  `AfinityTopAppBar.kt` (TV focus modifiers, pinned-drawer insets),
  `LoginScreen.kt` (TV launcher support), `AudioMiniPlayerOverlay.kt` (isolated
  mini-player state), ExoPlayer-only settings, and long-form audio extensions
  (`continueListeningQueue` and `libraryPlaybackSpeedStore` in
  `AudiobookshelfPlayer`, `continueListeningQueue.clear()` in `closeSession`,
  and `startContinueListeningJumpListener()` in `AudioService`).

## Streamlining, Scope & UX Defaults

- Retained core scope: Movies, TV, Music, Jellyfin Audiobooks, Jellyfin
  Podcasts, Books (EPUB via Readium, PDF via `PdfRenderer`), Live TV,
  Chromecast, Multi-server/Multi-user/Quick Connect, Offline/Auto-Downloads,
  manual audio extras (Sleep Timer, Equalizer, Skip Silence), BlurHash
  placeholders, item-level admin actions, Foldable Pinned Drawer, and Android
  TV / TV Launcher.

- Removed non-core subsystems: Jellyseerr/Requests/ServicesHub/ExternalTitles,
  Audiobookshelf backend, external metadata APIs and SubtitleDB/subtitle search
  (eliminating Retrofit and `retrofit-kotlinx-serialization`), Server Admin
  Control Panel and metadata editors, Audio Widget, Theme Music, Comics
  (`me.zhanghai.android.libarchive`), SyncPlay, Watchlist, Log Viewer, Backup,
  Licenses/Changelog, ASS/SSA subtitles, Lottie, Custom Home sections, spoiler
  blur, and Playback -> Controls toggles (including auto-scheduled Bedtime
  Timer).

- Locked UX defaults & locale: normal-sized cards, separate Next Up home row,
  full-bleed hero, System light/dark with dynamic theme, and `Google Sans Flex`
  via GMSCore Downloadable Fonts (bundling only `inter_bold_digits.ttf` for
  ranked cards). Home drops Libraries and Photos/HomeVideos
  (`CollectionType.gallery`) rows while keeping Music Videos rows and drawer
  library navigation (including Photos). Retained settings: playback,
  download/storage, switch session, offline media, manage servers, and
  authorize quick connect. English-only: stripped 19 non-English `res/values-*`
  locales, `assets/flags/`, `CircleFlag`, `coil-svg`/`SvgDecoder`,
  `generateLocaleConfig`, and App Language Picker; `MediaLanguageFlags` renders
  ISO language code pills instead of SVG flags.

## Build, Verification, CI & Play Store Publishing

- Toolchain (`gradle/libs.versions.toml`): `minSdk = 34` (guard API 35 features
  like `PdfRenderer` text extraction in `BookPages.kt`), `targetSdk = 37`
  (`android-37.2`, `build-tools/37.0.0`, JDK 21), Gradle `9.9.3`, AGP `9.5.3`
  (`android.newDsl=true`), Media3 `1.11.1`, `ktfmt` `0.29.0`, `mockk`
  `1.14.13`. Keep core library desugaring enabled (Readium AAR metadata) and
  `slf4j-api` on the runtime classpath before `SdkLogBridge.install()`.

- Packaging & tuning: builds `arm64-v8a`/`armeabi-v7a` ABI-split APKs named
  `jellyfin-client-v<versionName>` (`base.archivesName`). Because
  `isBundleBuild` toggles `splits.abi` globally in `app/build.gradle.kts` when
  any `bundle*` task runs, run `:app:bundleRelease`/`:app:bundleNightly` in a
  separate `./gradlew` call from `assembleDebug`, lint, or tests.
  `gradle.properties` sets `-Xmx12g`, `kotlin.daemon.jvm.options=-Xmx6g`,
  `org.gradle.workers.max=10`, and `org.gradle.caching=true` (GitHub Actions:
  `-Xmx4096m`/`-Xmx2g`/`max=4`). Nightly enables `<profileable>`,
  `runtime-tracing`, `PerfTrace.kt`, and `StartupDrawReporting.kt`; release
  bundles a wildcard Baseline Profile (`:app:mergeReleaseArtProfile` /
  `:app:compileReleaseArtProfile`).

- Verification & git hook: full check is `./gradlew ktfmtCheck
  checkCancellationRethrow checkItemProjection compileDebugKotlin
  testDebugUnitTest :app:lintDebug
  :app:testDebugScreenshotTestDefaultTestSuite`. Format via `ktfmtFormat`;
  refresh lint baseline (`app/lint-baseline.xml`, `warningsAsErrors = true`,
  Slack `compose-lint-checks` incl. `ComposeViewModelForwarding`) via
  `:app:updateLintBaselineDebug`; update screenshot PNGs
  (`app/src/screenshotTestDefaultDebug/reference/`) via
  `:app:updateDebugScreenshotTestDefaultTestSuite`; generate JaCoCo coverage
  via `:app:createDebugUnitTestCoverageReport`. `.githooks/pre-push`
  (`setup-git.sh`) runs `ktfmtCheck` (including `ktfmtCheckMain` across
  untracked Kotlin files), so push isolated commits from a clean detached
  worktree when unrelated WIP files exist.

- Testing conventions: prefer `FakeApiClient` or `MockWebServer` over
  `mockkConstructor` on Jellyfin SDK classes; mock `android.net.Uri.encode` in
  JVM route tests (`DestinationRouteTest`); use
  `androidx.compose.ui.test.junit4.v2.createComposeRule` with
  `ComposeUiTestConfig(inputMode = InputMode.Keyboard)` in Robolectric TV UI
  tests (`TvFocusNavigationRobolectricTest`, `TvLauncherUiRobolectricTest`);
  expose stateless composable overloads with `@ScreenshotWindowPreviews` across
  phone/foldable/tablet configs.

- CI & publishing: Jenkins
  (`https://jenkins.klinker.computer/job/jellyfin-client/`, `unraid-nas`
  `/mnt/user/docker/jenkins/home/jobs/jellyfin-client/config.xml`, polling
  `master` `H/15 * * * *` on `jenkins-android-agent`) runs full checks,
  publishes via `fastlane android publish_release` (`PLAY_TRACKS` default
  `internal,alpha`; `PLAY_RELEASE_STATUS` default `completed`; version code
  `app.versionCode * 10000 + BUILD_NUMBER`) and `publish_nightly` when
  credentials exist, and alerts Slack on failure. Automated sidecars sync
  `upstream/master` every 12h and update dependencies weekly.

## Architecture, Persistence & Networking

- Stack & data layer: Jetpack Compose, Dagger/Hilt, Coil, DataStore, Media3
  ExoPlayer, Google Cast, and Room + KSP DAOs (`UserDataDao`, `ServerDao`,
  `MusicQueueDao`; migrations in `DatabaseMigrations.kt`, v93 -> v94 via
  `MIGRATION_93_94`, verified by `DatabaseMigrationsRobolectricTest`). Core
  repositories (`JellyfinMediaRepository`, `AppDataRepository`,
  `HomeSectionsRepository`) use `ItemStore` caching and `ApiClient`, alongside
  music repositories.

- Startup & Cast offloading: `SessionManager` does optimistic startup session
  restoration (skipping initial `refreshUserPolicy`) with async server address
  validation on `sessionScope`. `CastManager` offloads Dagger instantiation and
  Play Services checks to `Dispatchers.IO` before `Dispatchers.Main.immediate`
  for `CastContext.getSharedInstance`.

- Permissions & foreground services: retains `CHANGE_WIFI_MULTICAST_STATE` and
  API 37+ `ACCESS_LOCAL_NETWORK` for mDNS (`LocalServiceDiscovery.kt`) with
  `android.hardware.wifi` `required="false"` (tested by
  `AppManifestFeaturesRobolectricTest`). Declares
  `FOREGROUND_SERVICE_MEDIA_PLAYBACK` (`AudioService`) and
  `FOREGROUND_SERVICE_DATA_SYNC` (`MediaDownloadWorker`,
  `AbsMediaDownloadWorker`).

## Responsive Layout, Navigation & Visual Design

- Responsive & visual baseline: all UI changes must support phones, foldables
  (folded/unfolded), and tablets across compact, medium, and expanded window
  size classes without phone-portrait assumptions. Uses flat, zero-shadow
  themes (no card/drawer shadows, eliminating `ShadowCircularRRectOp`).

- Navigation defaults & modal drawer: `NavigationPreferenceDefaults.kt` enables
  the drawer (`DEFAULT_NAVIGATION_DRAWER_ENABLED = true`,
  `DrawerLibrariesMode.EACH`) and `side_sheet_enabled = true` (landscape +
  unfolded foldables). Sub-screen `NavigationBar`/`NavigationRail` slide
  animations use standalone `NavigationSuiteState.kt` in Material 3
  `NavigationSuiteScaffold`. `AppModalNavigationDrawer` wraps
  `ModalWideNavigationRail` with zeroed paddings and `statusBarsPadding()` to
  render full-bleed without a `20.dp` trailing seam.

- Pinned drawer: on unfolded foldables/tablets (`windowWidth >= 600.dp &&
  windowHeight >= 500.dp`, disabled on TV via `shouldPinNavigationDrawer`),
  `AppPinnedNavigationDrawer` pins a `240.dp` floating card (`16.dp` inset,
  `24.dp` radius, `0.25x` downscaled `PinnedDrawerBlur.kt` backdrop, `0.66f`
  tint) across authenticated sub-screens. `AfinityScreen` applies
  `LocalPinnedDrawerStartInset` (`256.dp`/`272.dp`); full-bleed carousels opt
  out (`insetContentForPinnedDrawer = false`) and apply start inset via
  `contentPadding` (`CardDimensions.RowContentPadding = 16.dp`,
  `LocalDetailEdgePadding`, `PortraitDetailLayout(edgeToEdgeItems = true)`).

- Top-bar progressive blur: `TopBarProgressiveBlur.kt`
  (`Modifier.topBarBlurBackdrop`, extending `16.dp` below the bar) renders a
  single-pass `0.25x` `20.dp` blur masked by a smoothstep gradient driven by
  `rememberTopBarScrollProgress` (`450.dp` hero ramp or `64.dp` without hero;
  forced `0f` in TV mode).

- Scroll performance (`120Hz` unfolded & TV): replaces Material 3 `Card` with
  `MediaCardContainer`, renders card metadata in a single-node
  `MediaMetadataRow` (`MetadataRowNode` + `CardRatingPainters` + shared
  `measureMetadataOverflowRow`), avoids offscreen `alpha = 0.99f` +
  `BlendMode.DstIn` saveLayers in `HeroCarousel`/`PortraitDetailLayout`,
  downsamples `HeroTone` (`160x90`) and `UserImageStore` avatars (`256px`), and
  pauses focus-pulse animations while scrolling.

## Android TV, D-Pad Focus & TV Launcher

- Shared TV support & focus styling: `MainActivity` and `PlayerActivity` run on
  Android TV (`LEANBACK_LAUNCHER`, `LocalIsTelevision`,
  `PlayerRemoteKeyHandler`). In TV mode, `AfinityTopAppBar` uses `60.dp`
  height, a `40.dp` back button, and
  `LocalMinimumInteractiveComponentSize = Dp.Unspecified` wrapping both
  `AfinityTopBar` and `AfinityTopBarButton` (preserving `Focusability`
  touch-mode gating without unconditional `canFocus = true`).
  `FocusIndication.kt` (`FocusScaleIndicationNode` / `FocusScaleNode` +
  `FocusOutlinePulseController` `ValueAnimator`) draws a pulsing `3.dp`
  high-contrast focus border, dark halo, and top-down sheen in the draw phase
  (suppressed during `InputMode.Touch` on non-TV devices).

- TV focus & home layout: `HomeScreen` caps `HeroCarousel` height at `2/3`
  (`HeroTvHeightFraction`), adds D-pad `HeroTvPagerControls`, pins hero
  `BringIntoView` to `(0, 0)` (`tvHeroPinBringIntoViewToTop`), focuses the
  first content row below the hero (`HomeTvFocus.kt`,
  `LocalCardRowInitialFocusRequester`), hides the scroll-to-top FAB
  (`shouldShowHomeScrollToTop`), gates top-bar focus to the top row, and resets
  via `HomeTvResetToInitialEffect` / `CardRowInitialTargetHandle`. Detail
  screens and playback side sheets immediately focus the primary Play button.

- Optional TV launcher (`com.makd.afinity.tvlauncher/`, disabled-by-default
  `.TvLauncherAlias`): adds a pinned apps row (`tv_launcher_pinned_apps` via
  `TvPinnedAppsStore` + `TvAllAppsTile`), `TvLauncherAppsDialogContent`
  (initial focus at index `0` via `rememberTvInitialFocusRequester`),
  `TvLauncherFallbackPanel` when logged out, `NetworkTransport` Ethernet/Wi-Fi
  indicator (`ic_ethernet.xml`), and safeguards in
  `TvLauncherManager.disableAlias` (plus settings docs to re-enable `launcherx`
  and `setupwraith` before disabling).

## Video & Audio Playback

- Video playback, PiP & seekbar: `PlayerViewModel` drives ExoPlayer across
  offline files, DirectPlay, and automatic transcode fallback
  (`retryWithTranscodeFallback` / `forceTranscodeFallback = true` on
  decode/container errors) with atomic `StateFlow.update`.
  `PlayerWrapperViewModel` initializes `_isLoading = true` to avoid flashing
  `'Failed to load media'` on frame 1. `PlayerActivity` wraps PiP calls in
  `PlayerPipHelper` (`safeSetPictureInPictureParams`,
  `safeEnterPictureInPictureMode`) to avoid crashes in the TV HOME launcher
  task. Non-live seekbar (`PlayerControls.kt`, `SeekBarTimestamps.kt`) stacks
  current and total/`-remaining` timestamps
  (`focusProperties { canFocus = false }`) above the slider
  (`overlayBottomPadding = 116.dp`, `seekBarAnchor` clearing
  `TrickplayPreview`); TV mode uses `PlayerSeekBarDpadController`,
  `TvSeekBarThumb` (`10.dp` -> `20.dp`), `PlayerOverlayBackdrop`, and
  `rememberPlayerOverlayInitialFocusRequester`.

- Audio engines & playback speed: `AudioService.kt` runs two engines:
  `ActiveEngine.MUSIC` (music & Jellyfin podcasts via `MusicQueueManager` +
  `PodcastProgressTracker`) and `ActiveEngine.ABS` (Jellyfin audiobooks via
  `AudiobookshelfPlayer` + `JellyfinAudiobookStarter`/`Reporter`). Both use
  `C.AUDIO_CONTENT_TYPE_MUSIC` so playback ducks instead of pausing on
  notifications. `LibraryPlaybackSpeedStore` persists per-library speeds
  (`0.5x-3.0x`) under `playback_speed_abs_<libraryId>` and
  `playback_speed_jf_<libraryId>` with cached offline mappings;
  `AudioService.playResolved()` re-applies speed after player init.
  `MusicCastRemote` hides Cast lyrics when `isPodcast`.

- External touch scrubbing policy: SystemUI notification, lock screen, Wear OS,
  and Android Auto scrubbing is unconditionally disabled (no user setting) for
  long-form audio via
  `app/src/main/java/com/makd/afinity/player/NotificationScrubPolicy.kt` when
  `ActiveEngine.ABS` is active or `ActiveEngine.MUSIC` plays a Jellyfin
  podcast, while in-app seeking (`AudiobookshelfPlayer`,
  `MusicPlaybackManager`) and music notification scrubbing stay unrestricted.
  `AudioService.kt` tracks `isPlayingJellyfinPodcast` and
  `lastNotificationScrubDisabled` across transitions (`initializePlayer`,
  `switchToAbs`, `switchToMusic`, `pauseForCast`, `tearDown`, `onDestroy`,
  `onMediaItemTransition`, `applyMusicTrackSpeed`), gating
  `Player.COMMAND_SEEK_IN_CURRENT_MEDIA_ITEM` in
  `AudioServiceCallback.onConnect` and refreshing connected controllers via
  `NotificationScrubPolicy.updateSessionScrubCommands(...)`.

## Continue Listening, Progress Sync & Auto-Download

- Podcast progress sync: Jellyfin podcast episodes (`Audio` items) sync via
  `UserDataApi` in `PodcastProgressTracker` (bypassing `SessionApi`), using
  `allowCompletion` so periodic syncs/pauses do not prematurely mark played and
  reporting outgoing position before `clearMediaItems()` since `< 10,000 ms`
  clears resume state.

- Home Continue Listening & Latest rows: queries `Filters=IsResumable`
  (including hidden libraries), merges Jellyfin audiobooks/podcasts sorted by
  `lastPlayedDate`, coordinates cross-engine autoplay + Up Next
  (`ContinueListeningQueue`), and resumes immediately on tap (`autoPlay = true`
  on `AUDIOBOOKSHELF_PLAYER_ROUTE`, synchronous `isMusicCasting` check in
  `MusicPlayerViewModel.playOrResumeTrack`). Latest Podcasts/Audiobooks sort
  via `sortedByRecency()` and open `PodcastEpisodeDetailScreen` from album/home
  taps.

- Offline progress sync: persists in Room `userdata` with `toBeSynced = true`
  (scoped by `userId`, `itemId`, `serverId`), overlaid onto online responses
  (`withPendingUserData`) and cleared atomically via
  `UserDataDao.markUserDataSyncedIfUnchanged` / `updateSyncedPlaybackState` so
  stale offline rows or concurrent syncs never clobber newer server positions.

- Auto-download (`com.makd.afinity.data.autodownload`): combines 4h periodic
  WorkManager sync, 15m throttled foreground sync, and 2s-debounced WebSocket
  `itemsAdded` triggers with a 6h retry cooldown; tracks auto-managed IDs
  separately from manual downloads, deletes completed items via
  `PlayedItemEventBus`, and checks cross-user references before deleting shared
  `shows/` or `music/` directories.
