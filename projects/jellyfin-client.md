---
topic: jellyfin-client
category: project
tags: [project, jellyfin-client]
updated_at: 2027-01-02T07:01:41.970570+00:00
compacted_at: 2027-01-01T07:31:16.478367+00:00
compacted_bullets: 36
compacted_chars: 28488
confidence: 0.95
---

# Project: Jellyfin-Client

## Repository, Fork & Upstream Sync

- **Identity & branding**: Android Kotlin (`:app`, `:benchmark`, ~908 files /
  ~215k LOC) at `/workspace/jellyfin-client` (`klinker41/jellyfin-client`,
  `origin/master`, ID `1b308a30-734d-4f96-9d7c-ebcc3699d0da`), forked from
  `MakD/AFinity` (`upstream/master`, synced to `v0.12.14-beta` / PR #332,
  `fe46c454`) to replace Symphonium. App ID `xyz.klinker.jellyfin` (`.debug`,
  `.nightly`, macrobenchmarks); upstream namespace `com.makd.afinity`. Only
  workspace project coupled enough for local code-graph/symbol navigation.
  Branding (`app.name=Jellyfin`, no `homebutton.*` in `gradle.properties`,
  `@string/launcher_name`, `Jellyfin Nightly` `resValue`,
  `tv_other_music_allow_message`) lives in
  `app/src/main/res/values/fork_strings.xml`; `BrandingRobolectricTest` blocks
  `AFinity` leaks in English strings/paths (`Pictures/Jellyfin`).

- **Merge workflow (`AGENTS.md`, `jellyfin-upstream-sync`)**: On a clean
  default branch (`master` if `refs/heads/master` exists, else `main`) with no
  unpushed local commits, save `PRE_MERGE_HEAD` and run
  `git merge --no-edit upstream/<branch>` (never rebase or force-push). Keep
  empty merge commits (`git commit --no-edit`) when only removed paths changed.
  Abort to `PRE_MERGE_HEAD` (`git merge --abort`) and alert via
  `notify-the-user` on ambiguous retained-code conflicts or unresolvable
  verification failures. Verify contiguous Room DB migrations and fork
  customizations per `AGENTS.md`. Keep upstream edits/indentation surgical (no
  broad refactors, reformatting, or multi-module/KMP restructures touching
  `R.*`, Hilt, `Timber`, `Context`, `java.*`). Isolate custom logic and unit
  tests (`app/src/test/`) in standalone files. Discard upstream Room schema
  JSONs and regenerate via `compileDebugKotlin`.

- **Discard on sync**: `.github/workflows/` (incl. `nightly.yml`),
  `libmpv`/MPV (`MpvDeviceCheckItem`, `MpvConfigEditorDialog`, MPV settings in
  `TvPlaybackSettingsScreen`), GitHub self-updater (`UpdateAvailableDialog`,
  `REQUEST_INSTALL_PACKAGES`; cancel legacy `update_check_worker` in
  `AfinityApplication.kt`), MPV/self-update strings, `coil-gif`
  (`animationRepeatCount` on `AsyncImage`/`UserAvatar`), `:homebutton`,
  `:homebutton-shared`, `HomePressReporter`/helper APK, Open-Meteo weather
  widget, removed `AppDataRepository.kt` cache helpers (`PUBLIC_LIST_PREFIX`,
  `invalidateLibraryContent()`, `deleteAllExceptPrefix()`), `isPodcastPlaylist`
  checks in `AudiobookAwarePlayer`, and upstream-only paths
  (`HomeSectionsRepository.kt`, `LastFmRepository.kt`,
  `WikidataAwardsRepository.kt`, `AbsRewindViewModel.kt`, `LicensesScreen.kt`,
  `curated/`, `audiobookshelf/libraries/`, `ui/admin/abs/*`,
  `ui/audiobookshelf/{item,libraries}/*`, `ui/settings/servers/*`,
  `HighestRatedSection.kt`, `ServicesHubScreen.kt`, `SyncPlayGroupSheet.kt`,
  `requests/`, `tv/requests/`, `watchpath/`, `data/repository/calendar/*`,
  `ui/favorites/chips/*`, ListenBrainz/Last.fm popularity). `git rm -f`
  conflicts and new files in removed paths or non-English
  `app/src/main/res/values-*/` (keep `values-night/`). Strip auto-merged
  calendar refs from `ForgetUserUseCase.kt`, `AfinityApplication.kt`,
  `CacheMaintenance.kt`, and `ServerManagementViewModel.kt`. Keep core Jellyfin
  improvements in `watchpath` diffs and `MediaRepository`/
  `JellyfinMediaRepository`.

- **Adopted upstream**: Navigation 3 (`NavKey`, `currentKey`), `ImageRef`
  (`imageBase`, `ImageUrlResolver`), landscape `HeroCarousel` split layout,
  `Scale.FILL` prefetch (`HeroCarousel.kt`), `MotionScheme.standard()`,
  `TvGridNextRow.kt`/`TvGridFocus.kt`, `RowsAheadWindow`
  (`PaginatedMediaGrid.kt`), `showSeparators` (`CardMetadataLine.kt`), nullable
  `artworkWidth`/`cardWidth` (`MediaItemGridCard.kt`, `MediaBadges.kt`),
  centralized spinner delay/fade (`SharedUIStates.kt`, `DetailReveal.kt`),
  `SettingsPickerItem`, `SelectionRows`, `AfinityCircleCheckbox`,
  `RatingScorecard`, `InsecureConnectionBanner`, `ShareStatCell`,
  `LevelIndicator` (`PlayerIndicators.kt`), `AfinityConfirmDialog` (required by
  retained screens), `AfinityErrorBanner`, `AfinityOptionMenuItem`,
  `AfinityOptionRow`, `AfinityPickerDialog`, `AfinitySearchField`,
  `CardProgressBar`, `TrackActions`, `PlayerEpisodeRow`, `SearchResultCard`,
  `TvWindow`, `AFinitySnackbarHost` (`AFinitySnackbar.kt`), chapter-aware
  audiobook playback (`AudiobookAwarePlayer`, `ChapterTimeline` with
  `audiobook.BookChapter`, `AudiobookshelfPlayer`), unified selection top bars
  (replacing bottom bar in `LibrarySelectionScreenshotTest`),
  `AfinitySegmentedTabs` `StretchedTabs` layout, and automatic audio/subtitle
  track carryover.

- **Preserved hooks**: `SurprisePicker.kt` (Jellyfin-only),
  `MainNavigation.kt` (`onPodcastEpisodeClick`), `ItemDetailScreen.kt`
  (`localTrailers`, `versionPositions`, `widthSizeClass`,
  `rememberDetailTopBarBlurState`, `ReportDrawnAfterFirstFrame`),
  `AfinityTopAppBar.kt` (TV focus, pinned-drawer insets), `LoginScreen.kt` (TV
  launcher), `AudioMiniPlayerOverlay.kt` (isolated state), ExoPlayer-only
  settings, `MediaCardContainer` (`ItemCard.kt`, `TvItemCard.kt`),
  `PinnedDrawerContentContainer` (`SettingsScene.kt`), 0.75x TV card scaling
  (`CardDimensions.kt`), `AppDataRepository.invalidateAll()`,
  offline/download/speed-store in `JellyfinAudiobookLoader.kt` /
  `JellyfinAudiobookStarter.kt`, `SurfaceFrameRateVote.kt`,
  `FrameRateVoteTargetTest.kt`, `SurroundPassthrough`
  (`PreferencesRepository`), long-form audio hooks (`continueListeningQueue`,
  `libraryPlaybackSpeedStore`, `continueListeningQueue.clear()` in
  `AudiobookshelfPlayer.closeSession`, `startContinueListeningJumpListener()`
  in `AudioService`), `LocalShowEpisodeCounts` removed from `MediaBadges.kt`
  and `SeriesDetailContent.kt`, and `lottie-compose`/episode blur removed from
  `PlayerEpisodeRow`.

## Scope & UX Defaults

- **Retained core**: Movies, TV, Music, Jellyfin Audiobooks/Podcasts, Books
  (EPUB/Readium, PDF/`PdfRenderer`), Live TV, Chromecast, multi-server/user &
  Quick Connect, offline/auto-downloads, manual audio extras (Sleep Timer,
  Equalizer, Skip Silence), BlurHash placeholders, item-level admin actions,
  foldable pinned drawer, Android TV/launcher.

- **Removed subsystems** (beyond sync-discarded paths): Audiobookshelf
  backend, Server Admin Control Panel & metadata editors, Jellyseerr /
  ExternalTitles, external metadata APIs & SubtitleDB/subtitle search (dropped
  Retrofit & `retrofit-kotlinx-serialization`), Audio Widget, Theme Music,
  Comics (`me.zhanghai.android.libarchive`), Watchlist, Log Viewer, Backup,
  Changelog, ASS/SSA (`ass-media`), Lottie, spoiler blur, and Playback ->
  Controls toggles (incl. auto-scheduled Bedtime Timer).

- **UX & English-only**: Normal cards, separate Next Up row, full-bleed hero,
  System light/dark dynamic theme, `Google Sans Flex` via GMSCore Downloadable
  Fonts (only `inter_bold_digits.ttf` bundled for ranked cards). Home omits
  Libraries and Photos (`CollectionType.Photos`) rows; keeps Music Videos,
  unplayed Home Videos, and drawer library nav (incl. Photos). Settings keep
  playback, download/storage, switch session, offline media, manage servers,
  and authorize quick connect. Stripped 19 `res/values-*` locales,
  `assets/flags/`, `CircleFlag`, `coil-svg`/`SvgDecoder`,
  `generateLocaleConfig`, and App Language Picker; `MediaLanguageFlags` shows
  ISO code pills.

## Build, Verification & CI

- **Toolchain & SDK (`gradle/libs.versions.toml`, `app/build.gradle.kts`)**:
  `minSdk = 34` (lowered from 35 in `26b1d496` for TV; `README.md` still says
  "Android 15+"), `targetSdk = 37` (`android-37.2`, `build-tools/37.0.0`, JDK
  21). API 35+/37+ guards in `BookPages.kt` (`PdfRenderer` text) and
  `LocalNetworkPermission.kt` (no `NewApi` in `lintDebug`). Gradle `9.9.4`, AGP
  `9.5.3` (`android.newDsl=true`), Media3 `1.11.1`, `ktfmt` `0.29.0`, `mockk`
  `1.14.13`, `screenshot-validation-api` `0.0.1-alpha18`. Keep core library
  desugaring (Readium AAR) and `slf4j-api` on runtime classpath before
  `SdkLogBridge.install()`.

- **Packaging & tuning (`app/build.gradle.kts`, `gradle.properties`)**:
  `arm64-v8a`/`armeabi-v7a` ABI splits named `jellyfin-client-v<versionName>`.
  `isBundleBuild` toggles `splits.abi` globally on any `bundle*` task—run
  `:app:bundleRelease`/`:app:bundleNightly` separately from `assembleDebug`,
  lint, or tests. Keep uncompressed (`Stored`) packaging (never
  `useLegacyPackaging = true` for `dex`/`jniLibs`, reverted `e9d8db66`),
  `excludes += "/DebugProbesKt.bin"`, and
  `jniLibs { pickFirsts += "**/libc++_shared.so" }`; ships only
  `libffmpegJNI.so`, `libdatastore_shared_counter.so`,
  `libandroidx.graphics.path.so`. Release APK declares `LEANBACK_LAUNCHER` and
  DEX v039. Heap/workers: `-Xmx12g`, `kotlin.daemon.jvm.options=-Xmx6g`,
  `org.gradle.workers.max=10`, `org.gradle.caching=true`. Nightly adds
  `<profileable>`, `runtime-tracing`, `PerfTrace.kt`, and
  `StartupDrawReporting.kt`; release bundles wildcard Baseline Profile
  (`mergeReleaseArtProfile`, `compileReleaseArtProfile`).

- **Verification & git hook**: Run `./gradlew ktfmtCheck
  checkCancellationRethrow checkItemProjection compileDebugKotlin
  :app:testDebugUnitTest :app:lintDebug
  :app:testDebugScreenshotTestDefaultTestSuite`. Helpers: `ktfmtFormat`,
  `:app:updateLintBaselineDebug` (`app/lint-baseline.xml`;
  `warningsAsErrors = true`, Slack `compose-lint-checks` incl.
  `ComposeViewModelForwarding`; refresh on new upstream errors/hints and re-run
  suite), `:app:updateDebugScreenshotTestDefaultTestSuite`
  (`app/src/screenshotTestDefaultDebug/reference/`),
  `:app:createDebugUnitTestCoverageReport` (JaCoCo). `.githooks/pre-push`
  (`setup-git.sh`) runs `ktfmtCheck` (incl. `ktfmtCheckMain` on untracked `.kt`
  files); push isolated commits from a clean detached worktree when WIP
  exists.

- **Testing & screenshots**: Every UI change adds/updates a screenshot test
  (`AGENTS.md`; 258 total, incl. `FullScreenSearchScreenshotTest` with 14
  variants across phone/foldable/tablet/dark/light/150% font scale); visually
  inspect changed reference PNGs against `HEAD` before committing. Expose
  stateless overloads with `@ScreenshotWindowPreviews` (phone/foldable/tablet).
  `ScreenshotPreviewAnnotations.kt` defines `@ScreenshotTvPreview`
  (`UI_MODE_NIGHT_YES | UI_MODE_TYPE_TELEVISION`, `960dp x 540dp`);
  `ScreenshotPreviewHost` takes optional `isTelevision: Boolean? = null`
  (fallback `LocalIsTelevision.current`); TV home tests live in
  `HomeTvScreenshotTest.kt`. Prefer `FakeApiClient`/`MockWebServer` over
  `mockkConstructor` on Jellyfin SDK classes; mock `android.net.Uri.encode` in
  JVM route tests (`DestinationRouteTest`). Robolectric tests not needing the
  full app should use `@Config(application = Application::class, sdk = [35])` to
  avoid booting `AfinityApplication` / racing on `androidDevice()`. TV tests
  (`TvFocusNavigationRobolectricTest`, `TvLauncherUiRobolectricTest`) use
  `androidx.compose.ui.test.junit4.v2.createComposeRule` with
  `ComposeUiTestConfig(inputMode = InputMode.Keyboard)`. In
  `PlayerViewModelRobolectricTest`, use `StandardTestDispatcher()` for
  `createExoPlayer()` main resumption after `withContext(Dispatchers.Default)`,
  await `onNextEpisode()`'s `playQueueItem(nextItem)` (`getItemById` on
  `Dispatchers.IO`) via `CompletableDeferred<Unit>` +
  `awaitOnMain(timeoutMs = 5_000L) { nextAdvanced.isCompleted }` instead of
  `runCurrent()` (`e2589fb5`), and mock `isPlaying = true` in the
  segment-monitoring test (upstream defers cold monitoring until playback
  starts). Test focus indication (`FocusIndicationRobolectricTest.kt`) and
  rendering regressions with `@GraphicsMode(GraphicsMode.Mode.NATIVE)` pixel
  sampling (e.g. `DetailScreenUxFollowupRobolectricTest.kt` on
  `LandscapeDetailLayout`).

- **Jenkins & maintenance**:
  `https://jenkins.klinker.computer/job/jellyfin-client/` (config on
  `unraid-nas` at
  `/mnt/user/docker/jenkins/home/jobs/jellyfin-client/config.xml`; logs at
  `.../builds/<build-number>/log`). Polls `master` (`H/15 * * * *`) on
  `jenkins-android-agent`/`unraid-server-android-agent`, runs checks, publishes
  via `fastlane android publish_release` (`PLAY_TRACKS=internal,alpha`,
  `PLAY_RELEASE_STATUS=completed`, version code
  `app.versionCode * 10000 + BUILD_NUMBER`) and `publish_nightly` when creds
  exist, and alerts Slack on failure. Never re-trigger builds failing only
  post-upload (Play upload precedes archiving/fingerprinting). Sidecars sync
  `upstream/master` every 12h and update deps weekly.

## Core Data, Startup & Manifest

- **Stack & DB**: Jetpack Compose, Dagger/Hilt, Coil, DataStore, Media3
  ExoPlayer, Google Cast, and Room + KSP DAOs (`UserDataDao`, `ServerDao`,
  `MusicQueueDao`). `AfinityDatabase` schemas live in
  `app/schemas/com.makd.afinity.data.database.AfinityDatabase/` (v98;
  `DatabaseMigrations.kt`: `MIGRATION_95_96` indexes
  `sources.itemId`/`mediastreams.sourceId`
  [`DatabaseMigrationsRobolectricTest`]; v97 `ImageRefMigration` clears
  `home_cache` and rewrites refs to `ImageRef`; v98 `MIGRATION_97_98` runs
  `UPDATE users SET accessToken = NULL`, `98.json` differs only in version).

- **`ItemStore` invariant**: Core/music repos (`JellyfinMediaRepository`,
  `AppDataRepository`) use `ItemStore` + `ApiClient`. Any insert/update to
  cached items (e.g. `ItemStore.putCached`) must call `recordChanges(added)` to
  keep revision-based projections in sync.

- **Startup & Cast**: `SessionManager` restores sessions optimistically (skips
  initial `refreshUserPolicy`) with async address validation on `sessionScope`.
  `CastManager` offloads Dagger instantiation and Play Services checks to
  `Dispatchers.IO` before `Dispatchers.Main.immediate` for
  `CastContext.getSharedInstance`.

- **Search & Live TV repos**: Search history and cached genre counts use
  `GenreCount`, `SearchHistoryRepository`, `SearchGenresRepository`,
  `SearchWarmUp`, `SearchFilters`, `SearchHome`, `getGenresResult`/
  `getGenreCountsResult` (`MediaRepository`/`JellyfinMediaRepository`), and
  `SearchExploreFullScreenScreenshotTest`. Live TV uses `LiveTvRowsRepository`,
  `LiveTvWarmUp`, and `TvGuideGlide` (EPG label pinning, viewport slots,
  progressive channel loading).

- **Permissions & services**: `CHANGE_WIFI_MULTICAST_STATE` and API 37+
  `ACCESS_LOCAL_NETWORK` for mDNS (`LocalServiceDiscovery.kt`).
  `AndroidManifest.xml` marks `android.hardware.touchscreen`,
  `android.software.leanback`, and `android.hardware.wifi` `required="false"`
  (`AppManifestFeaturesRobolectricTest`). Declares
  `FOREGROUND_SERVICE_MEDIA_PLAYBACK` (`AudioService`) and
  `FOREGROUND_SERVICE_DATA_SYNC` (`MediaDownloadWorker`,
  `AbsMediaDownloadWorker`).

## Mobile UI, Navigation & Scrolling

- **Layout & drawers**: Flat, zero-shadow themes across
  compact/medium/expanded classes (avoids `ShadowCircularRRectOp`).
  `NavigationPreferenceDefaults.kt` sets
  `DEFAULT_NAVIGATION_DRAWER_ENABLED = true`, `DrawerLibrariesMode.EACH`, and
  `side_sheet_enabled = true` (landscape + unfolded foldables). Sub-screen
  `NavigationBar`/`NavigationRail` slides use `NavigationSuiteState.kt` in M3
  `NavigationSuiteScaffold`. `AppModalNavigationDrawer` wraps
  `ModalWideNavigationRail` (zeroed paddings, `statusBarsPadding()`, no
  `20.dp` seam). `AppPinnedNavigationDrawer` pins a `240.dp` floating card
  (`16.dp` inset, `24.dp` radius, `0.25x` `PinnedDrawerBlur.kt`, `0.66f` tint)
  at `width >= 600.dp && height >= 500.dp` (off on TV via
  `shouldPinNavigationDrawer`). `AfinityScreen` applies
  `LocalPinnedDrawerStartInset` (`256.dp`/`272.dp`); full-bleed carousels set
  `insetContentForPinnedDrawer = false` with `contentPadding`
  (`CardDimensions.RowContentPadding = 16.dp`, `LocalDetailEdgePadding`,
  `PortraitDetailLayout(edgeToEdgeItems = true)`).

- **Item routing**: `dispatchLibraryGridClick`/`dispatchGalleryItemClick`
  (`LibraryItemClick.kt`, `LibraryContentScreen.kt`) route `AfinityVideo` to
  `ItemDetailScreen`/`VideoDetailContent`. `NavController.navigateToItem`
  (`MainNavigation.kt`) passes `"Video"`/`"MusicVideo"` hints for direct
  offline lookup.

- **Top-bar blur & 120Hz scrolling**: `TopBarProgressiveBlur.kt`
  (`Modifier.topBarBlurBackdrop`, `+16.dp` below bar) renders single-pass
  `0.25x` `20.dp` smoothstep-masked blur via `rememberTopBarScrollProgress`
  (`450.dp` hero, `64.dp` no-hero, `0f` TV). Dropped `ScrolledTopBarScrim` from
  `LandscapeDetailLayout.kt` (`0d32bd76`/upstream `35382afa`) to preserve
  `topBarBlurSource`. Uses `MediaCardContainer` (not M3 `Card`), single-node
  `MediaMetadataRow` (`MetadataRowNode`, `CardRatingPainters`,
  `measureMetadataOverflowRow`), no `alpha = 0.99f` + `BlendMode.DstIn`
  saveLayers (`HeroCarousel`/`PortraitDetailLayout`), downsampled `HeroTone`
  (`160x90`) and `UserImageStore` avatars (`256px`), and pauses focus-pulse
  while scrolling.

- **Fork features & UI fixes**: Retains library batch selection mode
  (`LibrarySelectionController`, `LibrarySelectionParts`,
  `AfinitySelectionBars`, `LibraryContentScreen`), multi-item metadata
  refresh (`RefreshMetadataDialog`, `RefreshMetadataViewModel`), and version
  grouping/splitting. `LibrarySelectionController` cancels prior
  `canDelete`/`resolutions` checks and resets state across selection sessions;
  `RefreshMetadataViewModel` avoids short-circuiting `itemIds.all`. Fixed
  `AfinitySegmentedTabs` collapsing tab labels to zero width when
  `scrollable = true`, and updated `AfinityDangerButton` to center wrapped text
  at 150% font scale on 320dp.

## Android TV & Launcher

- **Dedicated TV stack (PR #332 / `fe46c454`)**: Upstream `ui/tv/*` and
  `tvhome/*` in `MainActivity` via `LocalIsTelevision.current`
  (`LEANBACK_LAUNCHER`, `PlayerRemoteKeyHandler`). Includes top tab bar
  (`TvNavigationFrame`/`TvTopTabs`), right system menu (HDMI, network,
  settings, random, search, profile, clock), and dedicated screens
  (`TvHomeScreen`/`TvHeroCarousel`, `TvItemDetailScreen`, `TvGuideScreen`,
  `TvPlayerControls`, `TvMusicPlayerScreen`, `TvAudiobookPlayerScreen`,
  `TvSearchScreen`, `TvLoginScreen`, `TvSettingsScreen`,
  `TvAppsRow`/`TvAllAppsScreen`).

- **Launcher & Home routing**: `homebutton/` is ADB-only; `HomeButtonManager`
  inits `_state` synchronously via `findHomeReplacement(context)`.
  `.TvLauncherAlias` (`xyz.klinker.jellyfin/com.makd.afinity.TvLauncherAlias`,
  `targetActivity=.MainActivity`, `android:enabled=false`) is the sole
  `CATEGORY_HOME` component; on Android 14, enable it in-app before running
  `cmd package set-home-activity --user 0`. `MainActivity` routes
  `EXTRA_HOME_PRESSED` and `ACTION_MAIN`/`CATEGORY_HOME` to Home via
  `scrollToTopTrigger: Long` + `lastHandledHomeTrigger` (Back on Home skips
  scroll-to-top). `TvAppsRepository` migrates legacy DataStore
  `tv_launcher_pinned_apps` into `tv_apps/on_home` on first launch.

- **Card sizing**: `ui/theme/CardDimensionsTv.kt` isolates a `0.75f` width
  scale (`TvCardWidthScale`, `resolveTvScaledCardWidth`,
  `resolveTvCappedPosterWidth`) from non-TV. `CardDimensions.kt` gates
  `defaultPosterWidth()` on `LocalIsTelevision.current` (home rows,
  `landscapeCardWidth`, `TvAppsRow`, episodes, landscape/staggered grids),
  caps `TvGridPosterWidth` (`140.dp`) at `posterCardWidth`
  (`tvCompactPosterWidth` for `TvSearchRows`), and applies
  `gridPosterWidth()`/`gridCells()`. At 1080p TV (`960dp x 540dp`):
  `~125.87.dp` portrait / `~194.81.dp` landscape (7 portrait cols on `928.dp`
  vs 6).

- **Focus & press indication (`ui/theme/FocusIndication.kt`)**: Explicit
  `focusOutline`/`focusScale` (`FocusScaleNode` elevates z-order in `measure`,
  no `.zIndex`) and implicit `LocalIndication`
  (`FocusScaleIndication`/`FocusScaleIndicationNode`).
  `FocusOutlinePulseController` (`ValueAnimator`) draws a pulsing `3.dp`
  border, dark halo, and sheen (off in non-TV `InputMode.Touch`; optional
  `outset: Dp` for white controls). `FocusPressFeedbackController` runs `75ms`
  press-in, `80ms` hold (`ClickFeedbackHoldMs`), and `StiffnessMedium`
  non-bouncing rebound (`PressInteraction` in `FocusScaleIndicationNode`;
  passive key/pointer nodes in `FocusScaleNode`). `resolvePressedScale`
  (`PressedFocusLiftRetention = 0.5f`), `resolveFocusPressScale`, and
  `resolveFocusHighlightVisuals` (`FocusHighlightCache`) halve focus lift
  (`1.14f->1.07f`, `1.06f->1.03f`, `1.03f->1.015f`) with softened sheen/glow
  (`0.24f`/`0.12f`/`0.50f`, border `1.0f`) and no idle allocations.

## Video & Audio Playback

- **Video, PiP & seekbar**: `PlayerViewModel` runs ExoPlayer over offline,
  DirectPlay, and transcode fallback
  (`retryWithTranscodeFallback`/`forceTranscodeFallback = true` on
  decode/container errors) with atomic `StateFlow.update`.
  `PlayerWrapperViewModel` starts `_isLoading = true` to avoid a frame-1
  error flash. `PlayerActivity` guards PiP via `PlayerPipHelper`
  (`safeSetPictureInPictureParams`, `safeEnterPictureInPictureMode`) against
  TV HOME crashes. Non-live seekbars (`PlayerControls.kt`,
  `SeekBarTimestamps.kt`) stack non-focusable current and total/`-remaining`
  timestamps above the slider (`overlayBottomPadding = 116.dp`, `seekBarAnchor`
  clearing `TrickplayPreview`). TV uses `PlayerSeekBarDpadController`,
  `TvSeekBarThumb` (`10.dp->20.dp`), `PlayerOverlayBackdrop`,
  `rememberPlayerOverlayInitialFocusRequester`, and
  `TransportSeekBarTvStyle.kt` without changing non-TV baselines.

- **Audio engines, speed & spoken-word UI**: `AudioService.kt` hosts
  `ActiveEngine.MUSIC` (`MusicQueueManager`) and `ActiveEngine.ABS` (Jellyfin
  audiobooks/podcasts via `AudiobookshelfPlayer`, `JellyfinAudiobookStarter`,
  `JellyfinPodcastStarter`), both using `C.AUDIO_CONTENT_TYPE_MUSIC` ducking.
  `LibraryPlaybackSpeedStore` persists per-library speeds (`0.5x-3.0x`) under
  `playback_speed_abs_<libraryId>` and `playback_speed_jf_<libraryId>` (+
  offline mappings), re-applied in `playResolved()`. Jellyfin podcasts
  (Music-library `Audio`) route to `AudiobookshelfPlayerScreen`
  (`AudiobookshelfPlayerViewModel`, `AudiobookshelfPlayer`, `AudioService`,
  `LastPlaybackStore`) for spoken-word controls (skip silence, smart rewind,
  custom seek steps, speed bar, end-of-episode sleep timer, rewind/forward
  mini-player). `MusicCastRemote` hides lyrics when `isPodcast`;
  `AudioPlayerScaffold` uses `basicMarquee` titles, `displayAuthor` show names,
  and music-only favorites; `MusicBrowseScreen` hides queue/mix/radio/playlist
  actions for podcasts via nullable actions (`TracksHeaderPanel`,
  `MusicLibraryScreen`). Audio modals/controls use
  `rememberTvInitialFocusRequester` and TV focus rings.

- **External touch scrubbing (`player/NotificationScrubPolicy.kt`)**: Always
  disables SystemUI notification, lock screen, Wear OS, and Android Auto
  scrubbing (no setting) for `ActiveEngine.ABS` or Jellyfin podcasts on
  `ActiveEngine.MUSIC`; in-app seeking and music notification scrubbing stay
  enabled. `AudioService.kt` tracks `isPlayingJellyfinPodcast` and
  `lastNotificationScrubDisabled`, gating
  `Player.COMMAND_SEEK_IN_CURRENT_MEDIA_ITEM` in
  `AudioServiceCallback.onConnect` and refreshing via
  `updateSessionScrubCommands(...)`.

## Progress Sync, Shelves & Offline Downloads

- **Shelf loading (`AppDataRepository`)**: Uses `getLatestDtosResult` with
  `orLogged`/`loadedShelves` (not `getLatestDtos`); `loadPodcastShelves` must
  keep `.filter { it.items.isNotEmpty() }` at the end.

- **Podcast & offline sync**: Jellyfin podcasts sync via `UserDataApi` in
  `PodcastProgressTracker` (no `SessionApi`), serialized with
  `latestPodcastTrack` under `reportOrder.withLock` in
  `JellyfinAudiobookReporter`. Validates session keys on background refresh,
  gates played-marking with `allowCompletion`, and reports outgoing position
  before `clearMediaItems()` (`< 10,000 ms` clears resume state). Offline
  progress persists in Room `userdata` (`toBeSynced = true`, keyed by `userId`,
  `itemId`, `serverId`), overlays online responses (`withPendingUserData`), and
  clears atomically via
  `UserDataDao.markUserDataSyncedIfUnchanged`/`updateSyncedPlaybackState`.

- **Continue Listening & Latest**: Queries `Filters=IsResumable` (including
  hidden libraries), merges Jellyfin audiobooks/podcasts by `lastPlayedDate`,
  coordinates cross-engine autoplay/Up Next (`ContinueListeningQueue`), and
  resumes on tap (`autoPlay = true` on `AUDIOBOOKSHELF_PLAYER_ROUTE`; sync
  `isMusicCasting` check in `MusicPlayerViewModel.playOrResumeTrack`). Latest
  Podcasts/Audiobooks sort via `sortedByRecency()` and open
  `PodcastEpisodeDetailScreen`.

- **Home Video Shelves**: `latestHomeVideoSections` shows only unplayed
  `BaseItemKind.VIDEO` items from `CollectionType.HomeVideos` (skips
  `CollectionType.Photos`, albums, folders), strips legacy invalid entries on
  restore, and overwrites `latest_home_videos_<cacheKey>`.
  `refreshHomeVideoShelves` is split from `refreshVideoShelves` so
  `refreshPlaybackSections` skips `MusicVideos`; wired via `HomeUiState`,
  `ItemProjection.projectHome`, `heldItemById`, `sectionsForDisplay`,
  `MediaChangeManager`, and `LatestGalleryRowSection` at the bottom of
  `HomeSections.kt`.

- **Home TV Season Covers**: Home TV show cards swap in a season
  cover/blurhash only when exactly one non-missing season (`missing != true`)
  has unwatched episodes and a non-blank `primaryImageUrl` (other screens
  unchanged), via `HomeShowSeasonCoverController`
  (`data/repository/home/HomeShowSeasonCover.kt`, in `AppDataRepository`).
  Persists JSON via `HomeCacheRepository` under
  `home_season_covers_<cacheKey>`, resolving online
  (`unplayedItemCount`/`played`) and offline (`episodes` filtered by
  `includedEpisodeIds`) with `Semaphore(6)`, generation-token invalidation on
  `clear()`, per-show sequence versioning, serialized `persistMutex`, transient
  empty-fetch preservation, and no-op `refreshShows()` write skipping.

- **Offline-first audiobooks & podcasts**: `AudiobookDetailViewModel` and
  `MusicAlbumViewModel` render downloaded items from Room with silent online
  refresh, preserving `file://` URIs and pending `toBeSynced` userdata.
  Audiobooks (`JellyfinAudiobookStarter`, `JellyfinAudiobookLoader`) start and
  resume offline (`preferDownloaded = true`) via bulk
  `AudiobookDownloadStore.localFiles(partIds)`. For `AUDIO` podcast downloads,
  `JellyfinDownloadRepository.startDownload()` (`ensureCachedMusicAlbum()`) and
  `MediaDownloadWorker.ensureItemInDatabase()` cache the parent `MusicAlbum`
  with `music_tracks` without overwriting existing rows (`track.album`,
  `DownloadDto.seriesName`). `LocalPodcastTrack.kt` (`loadLocalPodcastTrack()`
  falling back to `getMusicAlbum()`, `mergeLocalPodcastTrackAssets()`) backs
  `JellyfinPodcastStarter.loadDownloadedEpisode()`, overlaying `fallbackTrack`
  and preferring non-stale `ItemStore` metadata. Online,
  `JellyfinPodcastStarter.scheduleLocalMetadataRefresh` updates Room
  (`MusicTrackDao.updateMetadata`,
  `ServerDatabaseDao.updateDownloadMetadata`), `ItemStore`, and live
  title/show updates on `AudiobookshelfPlaybackManager`,
  `AudiobookshelfPlayer`, and `JellyfinAudiobookReporter`.

- **Auto-download & reconnection**: `com.makd.afinity.data.autodownload` runs a
  4h periodic WorkManager sync, 15m throttled foreground sync, and 2s-debounced
  WebSocket `itemsAdded` triggers (6h retry cooldown). Tracks auto-managed IDs
  separately from manual downloads, deletes completed items via
  `PlayedItemEventBus`, and checks cross-user references before deleting
  shared `shows/` or `music/` dirs. `AutoDownloadManager` consolidates
  `CONTENT_RESYNC`, `LIBRARY_CHANGED`, WebSocket `itemsAdded`, and warm resume
  (`onAppForegrounded()` via `autoDownloadForegroundObserver` after 30s away)
  into `scheduler.triggerSyncNow(wifiOnly, replace = true)`; retries cold-start
  library fetch failures, deduplicates against recent/in-flight recovery
  syncs, and resets its 15m throttle on post-optimistic server URL switch,
  reachability recovery, or exiting offline mode. `JellyfinWebSocketManager`
  binds to `ProcessLifecycleOwner` via
  `repeatOnLifecycle(Lifecycle.State.STARTED)`; reconnect/connectivity recovery
  calls `scheduleResync()`, and `JellyfinServerRepository` emits
  `RefreshTrigger.CONTENT_RESYNC`/`LIBRARY_CHANGED` on `MediaRefreshBus`.

- Upstream sync merges via `git merge --no-edit upstream/<branch>` (never rebase
or force-push) after checking for a clean tree on the default branch (`master`
or `main`) with no unpushed commits.
- During upstream merges, discard conflicts and newly added files in removed
feature paths or non-English `app/src/main/res/values-*/` directories (excluding
`values-night/`) via `git rm -f`, and retain empty merge commits
(`git commit --no-edit`) when only removed paths were touched.
- Ambiguous retained-code merge conflicts abort the merge (`git merge --abort`)
and notify the user via `notify-the-user` rather than guessing resolutions.

- Uses `media3-datasource-okhttp` with `ServerStreamHttp.kt` (preserving
`Jellyfin/` user-agent branding) for OkHttp streaming with URL-scoped
authentication.
- Audio streaming keeps only `jellyfinServerUrls` in `AudioStreamAddresses.kt`
and uses Jellyfin-only `ServerStreamAuth` in `AudioService.kt`.
- Full Gradle verification includes `ktfmtCheck`, `checkCancellationRethrow`,
`checkItemProjection`, `compileDebugKotlin`, unit tests, `:app:lintDebug`, and
`:app:testDebugScreenshotTestDefaultTestSuite`.
- Upstream syncs preserve fork customizations (`Color.Black`,
`isLandscapeWindow`) and discard non-English `app/src/main/res/values-*/`
(excluding `values-night/`).
