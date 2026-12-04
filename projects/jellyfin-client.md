---
topic: jellyfin-client
category: project
tags: [project, jellyfin-client]
updated_at: 2026-12-04T16:15:00+00:00
compacted_at: 2026-12-04T16:15:00+00:00
compacted_bullets: 36
confidence: 0.95
---

# Project: Jellyfin-Client

## Repository, Fork & Upstream Mergeability

- Single-module Android Kotlin app (`:app` + `:benchmark`, ~250k LOC) in
  `/workspace/jellyfin-client` (`klinker41/jellyfin-client`, default branch
  `master`, Antigravity project ID `1b308a30-734d-4f96-9d7c-ebcc3699d0da`),
  maintained as a fork of `MakD/AFinity` (`upstream/master`). Product goal is
  to replace Symphonium as a unified Android client for video, music,
  audiobooks, and podcasts.
- Enforces strict upstream mergeability (`AGENTS.md`): keep edits and
  indentation changes in upstream files surgical, avoid broad refactors or
  repo-wide formatting on existing upstream files, and isolate custom logic and
  unit tests (`app/src/test/`) into standalone files. Major multi-module or KMP
  restructures would break upstream mergeability (heavy coupling to Android
  `R.*`, Hilt, `Timber`, `Context`, and `java.*`).
- Uses application ID `xyz.klinker.jellyfin` (`.debug`, `.nightly`) while
  retaining upstream Kotlin namespace `com.makd.afinity`; macrobenchmark
  targets use `xyz.klinker.jellyfin`. Isolates fork string resources like
  `@string/launcher_name` (`Jellyfin`, overridden to `Jellyfin Nightly` via
  `resValue`) in `app/src/main/res/values/fork_strings.xml` to avoid Weblate
  conflicts.
- Intentionally removes `libmpv`/MPV playback (`MpvDeviceCheckItem`,
  `MpvConfigEditorDialog`) and the in-app GitHub self-updater
  (`UpdateAvailableDialog`, `REQUEST_INSTALL_PACKAGES`) for APK size and Play
  Store compliance; keep both removed and strip newly added MPV/self-update
  strings during upstream merges, while retaining the read-only release notes
  viewer and cancelling legacy `update_check_worker` jobs in
  `AfinityApplication.kt`.
- Core fork customizations to preserve across upstream merges: podcast episode
  callbacks (`onPodcastEpisodeClick` in `MainNavigation.kt`), explicit state
  parameters (`localTrailers`, `versionPositions`) and adaptive blur
  (`widthSizeClass`, `rememberDetailTopBarBlurState`,
  `ReportDrawnAfterFirstFrame`) in `ItemDetailScreen.kt`, TV top-bar focus
  modifiers and pinned-drawer insets in `AfinityTopAppBar.kt`, TV launcher
  support in `LoginScreen.kt`, and pinned-drawer/card-row padding on request
  section skeletons in `RequestsSections.kt`.

## Build, Verification, CI & Play Store Publishing

- Targets Android `minSdk = 34` (guarding API 35 features like `PdfRenderer`
  text extraction in `BookPages.kt`), `targetSdk = 37` (`android-37.2`,
  `build-tools/37.0.0`, JDK 21), Gradle `9.9.3`, AGP `9.5.3`
  (`android.newDsl=true`), `ktfmt` `0.29.0`, and `mockk` `1.14.13`, managed in
  `gradle/libs.versions.toml`. Core library desugaring must remain enabled for
  Readium AAR metadata, and `slf4j-api` must stay on the runtime classpath
  before `SdkLogBridge.install()`.
- Build types produce `arm64-v8a`/`armeabi-v7a` ABI-split APKs named
  `jellyfin-client-v<versionName>` (`base.archivesName`). Because
  `app/build.gradle.kts` toggles `splits.abi` globally via `isBundleBuild` when
  any `bundle*` task is present, run `:app:bundleRelease`/`:app:bundleNightly`
  in a separate `./gradlew` invocation from `assembleDebug`, lint, or tests.
- Full Gradle verification suite: `./gradlew ktfmtCheck
  checkCancellationRethrow checkItemProjection compileDebugKotlin
  testDebugUnitTest :app:lintDebug
  :app:testDebugScreenshotTestDefaultTestSuite`. Format via `ktfmtFormat`;
  refresh Android Lint baseline (`app/lint-baseline.xml`, `warningsAsErrors =
  true`, Slack `compose-lint-checks` including `ComposeViewModelForwarding`)
  via `:app:updateLintBaselineDebug`; update screenshot PNGs
  (`app/src/screenshotTestDefaultDebug/reference/`) via
  `:app:updateDebugScreenshotTestDefaultTestSuite`; generate JaCoCo coverage
  via `:app:createDebugUnitTestCoverageReport`.
- Local `.githooks/pre-push` (`setup-git.sh`) runs `ktfmtCheck` (including
  `ktfmtCheckMain` across untracked Kotlin files); push isolated commits from a
  clean detached worktree if unrelated WIP files exist.
- Testing conventions: use `FakeApiClient` or `MockWebServer` rather than
  `mockkConstructor` on Jellyfin SDK classes; mock `android.net.Uri.encode` in
  JVM route tests (`DestinationRouteTest`); use
  `androidx.compose.ui.test.junit4.v2.createComposeRule` with
  `ComposeUiTestConfig(inputMode = InputMode.Keyboard)` in Robolectric TV UI
  tests (`TvFocusNavigationRobolectricTest`, `TvLauncherUiRobolectricTest`);
  expose stateless composable overloads with `@ScreenshotWindowPreviews` across
  phone/foldable/tablet configurations.
- `gradle.properties` sets `-Xmx12g`, `kotlin.daemon.jvm.options=-Xmx6g`,
  `org.gradle.workers.max=10`, and `org.gradle.caching=true` (GitHub Actions
  overrides to `-Xmx4096m`/`-Xmx2g`/`max=4`). Nightly builds enable
  `<profileable>` + `runtime-tracing` + `PerfTrace.kt` +
  `StartupDrawReporting.kt`; release builds bundle a wildcard Baseline Profile
  (`:app:mergeReleaseArtProfile` / `:app:compileReleaseArtProfile`).
- Jenkins CI job (`https://jenkins.klinker.computer/job/jellyfin-client/`,
  `unraid-nas` `/mnt/user/docker/jenkins/home/jobs/jellyfin-client/config.xml`,
  polling `master` `H/15 * * * *` on `jenkins-android-agent`) runs full checks,
  publishes `xyz.klinker.jellyfin` via `fastlane android publish_release`
  (`PLAY_TRACKS`, default `internal,alpha`; `PLAY_RELEASE_STATUS`, default
  `completed`; version code `app.versionCode * 10000 + BUILD_NUMBER`) and
  `fastlane android publish_nightly` when credentials exist, and alerts Slack
  on failure. Automated sidecars sync `upstream/master` every 12h and update
  dependencies weekly.

## Architecture, Persistence & Networking

- Stack: Jetpack Compose, Room + KSP DAOs (`UserDataDao`, `ServerDao`,
  `CustomHomeSectionDao`, `MusicQueueDao`, migrations in
  `DatabaseMigrations.kt`), Dagger/Hilt, Coil, DataStore, Media3 ExoPlayer,
  Google Cast, and Audiobookshelf sync.
- Data layer centers on `JellyfinMediaRepository`, `AppDataRepository`, and
  `HomeSectionsRepository` backed by `ItemStore` caching and `ApiClient`,
  alongside music, Audiobookshelf, Jellyseerr, and admin repositories.
- `SessionManager` performs optimistic startup session restoration (skipping
  initial `refreshUserPolicy`) with async server address validation on
  `sessionScope`. `CastManager` offloads Dagger instantiation and Play Services
  checks onto `Dispatchers.IO` before `Dispatchers.Main.immediate` for
  `CastContext.getSharedInstance`.
- Retains `CHANGE_WIFI_MULTICAST_STATE` and API 37+ `ACCESS_LOCAL_NETWORK` for
  mDNS (`LocalServiceDiscovery.kt`) with `android.hardware.wifi`
  `required="false"` (tested by `AppManifestFeaturesRobolectricTest`).
  Declares `FOREGROUND_SERVICE_MEDIA_PLAYBACK` (`AudioService`) and
  `FOREGROUND_SERVICE_DATA_SYNC` (`MediaDownloadWorker`,
  `AbsMediaDownloadWorker`).

## Responsive Layout, Navigation & Visual Design

- All UI changes must work across phones, foldables (folded/unfolded), and
  tablets across compact, medium, and expanded window size classes without
  phone-portrait assumptions. Uses a flat, zero-shadow design across themes
  (removing card and drawer shadows to eliminate `ShadowCircularRRectOp`).
- `NavigationPreferenceDefaults.kt` enables the navigation drawer by default
  (`DEFAULT_NAVIGATION_DRAWER_ENABLED = true`, `DrawerLibrariesMode.EACH`) and
  `side_sheet_enabled = true` (landscape + unfolded foldables). Sub-screen
  NavigationBar/NavigationRail slide animations use standalone
  `NavigationSuiteState.kt` wired into Material 3 `NavigationSuiteScaffold`.
- `AppModalNavigationDrawer` wraps `ModalWideNavigationRail` with zeroed
  paddings and `statusBarsPadding()` to render full-bleed without a `20.dp`
  trailing seam.
- On unfolded foldables/tablets (`windowWidth >= 600.dp && windowHeight >=
  500.dp`, disabled in TV mode via `shouldPinNavigationDrawer`),
  `AppPinnedNavigationDrawer` pins a `240.dp` floating card (`16.dp` inset,
  `24.dp` radius, `0.25x` downscaled `PinnedDrawerBlur.kt` backdrop with
  `0.66f` tint) across authenticated sub-screens. `AfinityScreen` applies
  `LocalPinnedDrawerStartInset` (`256.dp`/`272.dp`); full-bleed carousels opt
  out (`insetContentForPinnedDrawer = false`) and apply start inset via
  `contentPadding` (`CardDimensions.RowContentPadding = 16.dp`,
  `LocalDetailEdgePadding`, `PortraitDetailLayout(edgeToEdgeItems = true)`).
- `TopBarProgressiveBlur.kt` (`Modifier.topBarBlurBackdrop`, extending `16.dp`
  below the bar) renders a single-pass `0.25x` `20.dp` blur masked by a
  smoothstep gradient driven by `rememberTopBarScrollProgress` (`450.dp` hero
  ramp or `64.dp` without hero; forced `0f` in TV mode).
- Typography loads `AppFont` families (`Google Sans Flex`, `Quicksand`, `IBM
  Plex Sans`, `IBM Plex Sans Condensed`) via GMSCore Downloadable Fonts,
  bundling only `inter_bold_digits.ttf` for ranked cards (`RemoteViews` audio
  widgets use system `sans-serif`).
- Scroll performance (`120Hz` unfolded & TV): replaces Material 3 `Card` with
  `MediaCardContainer`, renders card metadata in a single-node
  `MediaMetadataRow` (`MetadataRowNode` + `CardRatingPainters` + shared
  `measureMetadataOverflowRow`), avoids offscreen `alpha = 0.99f` +
  `BlendMode.DstIn` saveLayers in `HeroCarousel`/`PortraitDetailLayout`,
  downsamples `HeroTone` (`160x90`) and `UserImageStore` avatars (`256px`), and
  pauses focus-pulse animations while scrolling.

## Android TV, D-Pad Focus & TV Launcher

- Supports Android TV directly in shared `MainActivity` and `PlayerActivity`
  (`LEANBACK_LAUNCHER`, `LocalIsTelevision`, `PlayerRemoteKeyHandler`).
  In TV mode, `AfinityTopAppBar` uses `60.dp` height, `40.dp` back button, and
  `LocalMinimumInteractiveComponentSize = Dp.Unspecified` wrapped around both
  `AfinityTopBar` and `AfinityTopBarButton` (preserving `Focusability`
  touch-mode gating without unconditional `canFocus = true`).
- `FocusIndication.kt` (`FocusScaleIndicationNode`/`FocusScaleNode` +
  `FocusOutlinePulseController` `ValueAnimator`) draws a pulsing `3.dp`
  high-contrast focus border, dark halo, and top-down sheen in the draw phase
  (suppressed during `InputMode.Touch` on non-TV devices).
- TV `HomeScreen` caps `HeroCarousel` height at `2/3` (`HeroTvHeightFraction`),
  adds D-pad `HeroTvPagerControls`, pins hero `BringIntoView` to `(0, 0)`
  (`tvHeroPinBringIntoViewToTop`), focuses the first content row below the hero
  (`HomeTvFocus.kt`, `LocalCardRowInitialFocusRequester`), hides the
  scroll-to-top FAB (`shouldShowHomeScrollToTop`), gates top-bar focus to the
  top row, and resets cleanly via `HomeTvResetToInitialEffect` /
  `CardRowInitialTargetHandle`. Detail screens and playback side sheets focus
  the primary Play button immediately.
- Optional TV launcher mode (`com.makd.afinity.tvlauncher/`, disabled-by-default
  `.TvLauncherAlias` activity alias): adds pinned apps row
  (`tv_launcher_pinned_apps` via `TvPinnedAppsStore` + `TvAllAppsTile`),
  `TvLauncherAppsDialogContent` (initial focus bound to index `0` via
  `rememberTvInitialFocusRequester`), `TvLauncherFallbackPanel` when logged
  out, `NetworkTransport` Ethernet/Wi-Fi indicator (`ic_ethernet.xml`), and
  safeguards in `TvLauncherManager.disableAlias` (plus settings docs to
  re-enable `launcherx` and `setupwraith` before disabling).

## Video, Audio, Podcasts & Offline Downloads

- `PlayerViewModel` uses ExoPlayer across local offline files, DirectPlay, and
  automatic transcode fallback (`retryWithTranscodeFallback` /
  `forceTranscodeFallback = true` on decode/container errors) with atomic
  `StateFlow.update`. `PlayerWrapperViewModel` initializes `_isLoading = true`
  to prevent flashing `'Failed to load media'` on frame 1.
- `PlayerActivity` wraps PiP calls in `PlayerPipHelper`
  (`safeSetPictureInPictureParams`, `safeEnterPictureInPictureMode`) to avoid
  crashes when hosted inside the TV HOME launcher task.
- Non-live seekbar (`PlayerControls.kt`, `SeekBarTimestamps.kt`) stacks current
  and total/`-remaining` timestamps (`focusProperties { canFocus = false }`)
  above the slider (`overlayBottomPadding = 116.dp`, `seekBarAnchor` clearing
  `TrickplayPreview`). TV mode uses `PlayerSeekBarDpadController`,
  `TvSeekBarThumb` (`10.dp` -> `20.dp`), `PlayerOverlayBackdrop`, and
  `rememberPlayerOverlayInitialFocusRequester`.
- `AudioService` runs two engines: `ActiveEngine.MUSIC` (music & Jellyfin
  podcasts via `MusicQueueManager` + `PodcastProgressTracker`) and
  `ActiveEngine.ABS` (Audiobookshelf & Jellyfin audiobooks via
  `AudiobookshelfPlayer` + `JellyfinAudiobookStarter/Reporter`). Both audio
  attribute sets use `C.AUDIO_CONTENT_TYPE_MUSIC` so playback ducks instead of
  pausing on notifications.
- `LibraryPlaybackSpeedStore` persists per-library speeds (`0.5x–3.0x`) under
  `playback_speed_abs_<libraryId>` and `playback_speed_jf_<libraryId>` with
  cached offline mappings; `AudioService.playResolved()` re-applies speed after
  player init; `MusicCastRemote` hides Cast lyrics when `isPodcast`.
- Podcast episodes (Jellyfin `Audio` items) sync progress via `UserDataApi` in
  `PodcastProgressTracker` (bypassing `SessionApi`, using `allowCompletion` so
  periodic syncs/pauses don't prematurely mark played, and reporting outgoing
  position before `clearMediaItems()` since `< 10,000 ms` clears resume state).
- Home Continue Listening queries `Filters=IsResumable` (including hidden
  libraries), merges Jellyfin audiobooks/podcasts sorted by `lastPlayedDate`,
  coordinates cross-engine autoplay + Up Next queue (`ContinueListeningQueue`),
  and resumes immediately on tap (`autoPlay = true` on
  `AUDIOBOOKSHELF_PLAYER_ROUTE`, synchronous `isMusicCasting` check in
  `MusicPlayerViewModel.playOrResumeTrack`). Latest Podcasts/Audiobooks sort
  via `sortedByRecency()` and open `PodcastEpisodeDetailScreen` from album/home
  taps.
- Offline progress persists in Room `userdata` with `toBeSynced = true` (scoped
  by `userId`, `itemId`, `serverId`), overlaid onto online responses
  (`withPendingUserData`) and cleared atomically via
  `UserDataDao.markUserDataSyncedIfUnchanged` / `updateSyncedPlaybackState` so
  stale offline rows or concurrent syncs never clobber newer server positions.
- Auto-download (`com.makd.afinity.data.autodownload`) combines 4h periodic
  WorkManager sync, 15m throttled foreground sync, and 2s-debounced WebSocket
  `itemsAdded` triggers with 6h retry cooldown; tracks auto-managed IDs
  separately from manual downloads, deletes completed items via
  `PlayedItemEventBus`, and checks cross-user references before deleting shared
  `shows/` or `music/` directories.
