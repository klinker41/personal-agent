---
topic: jellyfin-client
category: project
tags: [project, jellyfin-client]
updated_at: 2026-12-04T07:08:49.010992+00:00
confidence: 0.95
---

# Project: Jellyfin-Client

- Kotlin Android Jellyfin client (klinker41/jellyfin-client) built with Gradle
Kotlin DSL (app/build.gradle.kts), Robolectric tests, and JaCoCo XML coverage
reporting (app/build/reports/coverage/test/debug/report.xml).
- Persistence layer uses Room with KSP-generated DAOs (UserDataDao, ServerDao,
CustomHomeSectionDao, MusicQueueDao) and SQLite schema migrations in
data/database/DatabaseMigrations.kt.

- Android Kotlin app (`com.makd.afinity`, `targetSdk = 37`) integrating Media3,
Google Cast, Audiobookshelf progress sync, and mDNS local service discovery
(`CHANGE_WIFI_MULTICAST_STATE` and API 37+ `ACCESS_LOCAL_NETWORK`).
- Full Gradle verification suite runs `./gradlew ktfmtCheck
checkCancellationRethrow checkItemProjection compileDebugKotlin
testDebugUnitTest :app:lintDebug :app:testDebugScreenshotTestDefaultTestSuite`.

- Android Jellyfin client in /workspace/jellyfin-client, maintained as a fork
(https://github.com/klinker41/jellyfin-client, origin
git@github.com:klinker41/jellyfin-client.git on branch master) of upstream
MakD/AFinity (https://github.com/MakD/AFinity).
- Enforces strict upstream mergeability (documented in AGENTS.md): keep edits
and indentation changes in upstream files minimal/surgical and isolate custom
logic into standalone files so future merges from MakD/AFinity stay
conflict-free.
- Implements sub-screen NavigationBar and NavigationRail slide animations via a
standalone NavigationSuiteState.kt helper wired into Material 3
NavigationSuiteScaffold(state = ...) in MainNavigation.kt rather than wrapping
or re-indenting upstream NavHost composable blocks.
- Build and verification pipeline runs Gradle ktfmtFormat, static checks, unit
tests, and assembleDebug.

- Android client customized from AFinity (source package `com.makd.afinity`)
using Gradle 9.8.2 and AGP 9 (`android.newDsl=true`), defining three `:app`
build types that output `arm64-v8a` and `armeabi-v7a` ABI-split APKs: `debug`
(`xyz.klinker.jellyfin.debug`), `release` (`xyz.klinker.jellyfin`, R8 minified),
and `nightly` (`xyz.klinker.jellyfin.nightly`, inherits `release` with launcher
label 'Jellyfin Nightly' and `IS_NIGHTLY = true`).
- Defines custom static verification tasks in `app/build.gradle.kts` alongside
`ktfmtCheck` (`kotlinLangStyle()`): `checkCancellationRethrow` (ensures
`catch (e: Exception)` blocks rethrow `CancellationException`) and
`checkItemProjection` (ensures screens do not hold raw item copies in mutable
`UiState` without `ItemStore.project`).
- Jenkins CI job (`jellyfin-client` on `unraid-nas` at
`/mnt/user/docker/jenkins/home/jobs/jellyfin-client/config.xml`, executed on
`jenkins-android-agent`) runs `./gradlew --no-daemon ktfmtCheck
checkCancellationRethrow checkItemProjection lintDebug testDebugUnitTest
app:testDebugScreenshotTestDefaultTestSuite` and `./gradlew --no-daemon
assembleDebug assembleRelease
assembleNightly`, archiving only the `arm64-v8a` APKs for `release` and `nightly
`.

- Fork of `MakD/AFinity` (configured as `upstream` on default branch `master`,
Antigravity project ID `1b308a30-734d-4f96-9d7c-ebcc3699d0da`), verified via
`./gradlew ktfmtCheck checkCancellationRethrow checkItemProjection
compileDebugKotlin testDebugUnitTest`.
- Upstream commits from `MakD/AFinity` are automatically merged, validated, and
pushed every 12 hours by the `jellyfin-upstream-sync` sidecar in
`antigravity-plugin`, with Slack alerts sent only on failures or dirty/unpushed
local state.

- All UI changes must work across all screen sizes—including phones, foldables
(folded and unfolded), and tablets—across compact, medium, and expanded window
size classes without hard-coded phone-portrait assumptions (documented in
AGENTS.md).

- Repository klinker41/jellyfin-client is an Android Kotlin project that
enforces upstream mergeability guidelines (per AGENTS.md), avoiding broad
refactors to app/src/main/ and keeping test additions isolated under
app/src/test/.
- Core playback and casting classes include ui/player/PlayerViewModel.kt,
data/repository/playback/JellyfinPlaybackRepository.kt, player/mpv/MPVPlayer.kt,
player/AudioService.kt, and cast/CastManager.kt.
- Debug JaCoCo unit test coverage reports are generated with the
:app:createDebugUnitTestCoverageReport Gradle task.

- Fork of upstream `MakD/AFinity` (`upstream/master`); avoid repo-wide
formatting or lint cleanups on existing upstream `.kt` and `.xml` files to
minimize upstream merge conflicts.
- Kotlin formatting is enforced via `com.ncorti.ktfmt.gradle`
(`kotlinLangStyle()`) using `./gradlew ktfmtCheck` and gated locally by
`.githooks/pre-push` (`setup-git.sh` sets
`git config core.hooksPath .githooks`).
- Static analysis uses Android Lint plus
`com.slack.lint.compose:compose-lint-checks` in `app/build.gradle.kts` with
`baseline = file("lint-baseline.xml")`, `warningsAsErrors = true`, and
`abortOnError = true`, while disabling upstream/release churn checks
(`GradleDependency`, `NewerVersionAvailable`, `AndroidGradlePluginVersion`,
`MissingTranslation`, `ExtraTranslation`, `ImpliedQuantity`). Refresh the
baseline after upstream merges with `./gradlew :app:updateLintBaselineDebug`.
- CI verification runs `ktfmtCheck`, `checkCancellationRethrow`,
`checkItemProjection`, `compileDebugKotlin`, `testDebugUnitTest`, and
`:app:lintDebug`.

- Source repository is https://github.com/klinker41/jellyfin-client.git (master
branch), targeting Android SDK android-37.2 with build-tools/37.0.0 and JDK 21.
- Jenkins CI job (https://jenkins.klinker.computer/job/jellyfin-client/, config
at /mnt/user/docker/jenkins/home/jobs/jellyfin-client/config.xml on unraid-nas)
polls master every 15 minutes (H/15 * * * *) on unraid-server-android-agent,
runs testDebugUnitTest, testReleaseUnitTest, and assembleRelease, archives
release APKs (app/build/outputs/apk/release/*.apk) for the past 50 builds,
publishes JUnit test results, and sends Slack notifications on every failure.

- Android Jellyfin client fork (`klinker41/jellyfin-client`, package
`com.makd.afinity`, default branch `master`) built with Jetpack Compose, Room
(KSP), Dagger/Hilt, Coil, and DataStore, with GitHub Issues enabled on the fork
and Play Store alpha publishing replacing the upstream GitHub self-updater.
- Build verification enforces `ktfmtCheck` (also run via git pre-push hook;
formatted with `ktfmtFormat`), custom static Gradle tasks
(`checkCancellationRethrow`, `checkItemProjection`), `:app:lintDebug`,
unit/Robolectric tests (`testDebugUnitTest` using `kotlinx-coroutines-test`,
`mockk`, and `turbine`), and JaCoCo coverage
(`:app:createDebugUnitTestCoverageReport`).
- Compose Preview Screenshot Testing
(`:app:testDebugScreenshotTestDefaultTestSuite` /
`:app:updateDebugScreenshotTestDefaultTestSuite`) uses `ScreenshotPreviewHost`
and `ScreenshotPreviewAnnotations` to validate component and full-screen
responsive previews across phone (portrait/dark, landscape, 150% font scale),
unfolded foldable, and tablet (portrait/landscape) configurations.

- Jenkins CI builds assembleDebug, assembleRelease, and assembleNightly on
unraid-server-android-agent; because gradle.properties sets
org.gradle.parallel=true and org.gradle.jvmargs=-Xmx4096m, running both
R8-minified Release and Nightly variants in a single Gradle invocation can
exhaust JVM heap in :app:minifyNightlyWithR8 unless split into separate
invocations or given a larger heap.

- Fork of AFinity configured with applicationId `xyz.klinker.jellyfin` (with
`.debug` and `.nightly` build-type suffixes) while retaining the upstream Kotlin
namespace (`com.makd.afinity`) to preserve upstream mergeability; macrobenchmark
targets (`BaselineProfileGenerator`, `StartupBenchmark`) use
`xyz.klinker.jellyfin`.
- Isolates fork-specific string resources such as `@string/launcher_name`
(`Jellyfin` with `translatable="false"`, overridden via `resValue` to
`Jellyfin Nightly` in nightly builds) in
`app/src/main/res/values/fork_strings.xml` so launcher branding applies across
all locales without conflicting with upstream `strings.xml` or Weblate
translations.

- Offline media download and local persistence in `klinker41/jellyfin-client`
are handled by WorkManager workers in `data/workers/` (`MediaDownloadWorker`,
`AbsMediaDownloadWorker`),
`data/repository/download/JellyfinDownloadRepository.kt`, and Room DAOs wrapped
by `data/repository/impl/DatabaseRepositoryImpl.kt`.

- Manages dependencies in `gradle/libs.versions.toml` alongside the Gradle
wrapper and Android SDK packages, gated by `ktfmtCheck`, static checks, unit
tests, Android Lint, and screenshot tests.

- Publishes to Google Play under application ID `xyz.klinker.jellyfin`; the
in-app GitHub self-updater and `REQUEST_INSTALL_PACKAGES` permission were
removed for Play Store compliance while keeping the read-only release notes
viewer and cancelling legacy `update_check_worker` WorkManager jobs in
`AfinityApplication.kt`.
- Nightly Google Play `alpha` track publishing is automated via
`fastlane android publish_nightly` (setup documented in
`docs/PLAY_STORE_PUBLISHING.md`) and executed by the `jellyfin-client` Jenkins
job on `unraid-nas` when `PLAY_SERVICE_ACCOUNT_JSON` and `ANDROID_KEYSTORE_*`
environment variables are present, falling back to
`./gradlew --no-daemon bundleNightly` otherwise.

- Repository (klinker41/jellyfin-client) data layer centers on
JellyfinMediaRepository, AppDataRepository, and HomeSectionsRepository backed by
ItemStore caching and the Jellyfin SDK ApiClient, alongside
JellyfinMusicRepository, AudiobookshelfRepositoryImpl, JellyseerrRepositoryImpl,
JellyfinAdminRepository, and JellyfinServerAdminRepository.
- Repository unit tests should target a fake ApiClient or MockWebServer rather
than mockkConstructor coupling to Jellyfin SDK API classes, with coverage
measured via JaCoCo.

- Playback uses ExoPlayer exclusively after removing `libmpv`, its native
libraries, preferences, and player-engine selection logic (cutting the
`arm64-v8a` APK from 75.4 MiB to 33.0 MiB and estimated Play Store download from
~33.5 MiB to ~14.9 MiB).
- Typography loads `AppFont` families (`Google Sans Flex`, `Quicksand`,
`IBM Plex Sans`, `IBM Plex Sans Condensed`) on demand via GMSCore Downloadable
Fonts (`androidx.compose.ui:ui-text-google-fonts`), keeping only
`inter_bold_digits.ttf` bundled for ranked cards while `RemoteViews` audio
widgets use system `sans-serif`.
- Core library desugaring must remain enabled despite `minSdk = 35` to satisfy
Readium's AAR metadata requirement, and `slf4j-api` must stay on the runtime
classpath for startup initialization prior to `SdkLogBridge.install()`.

- Fork of MakD/AFinity (upstream/master) using master as the default branch.
- Intentionally omits libmpv/MPV player support (MpvDeviceCheckItem,
MpvConfigEditorDialog) and the in-app self-updater (UpdateAvailableDialog);
during upstream merges, keep these removed and strip any newly added localized
strings.xml entries for MPV or self-update.
- Gradle verification suite consists of ktfmtCheck, checkCancellationRethrow,
checkItemProjection, compileDebugKotlin, and testDebugUnitTest, with
fork-specific composeLintChecks and mockk dependencies in
gradle/libs.versions.toml.
- Preserves fork-specific Compose recomposition optimizations
(contentAlphaProvider in HeroCarousel.kt, rememberCardRowListState() and
isScrollingProvider in HomeScreen.kt) and newer Gradle wrapper versions when
syncing with upstream.

- AppPinnedNavigationDrawer (PinnedNavigationDrawer.kt and PinnedDrawerBlur.kt)
uses borderless Material 3 tonal elevation (surfaceContainerHigh blended at
DefaultPinnedDrawerTintAlpha = 0.66f over a frosted blur backdrop) while
horizontal rows scroll edge-to-edge behind the drawer via
LocalPinnedDrawerStartInset.

- The full verification suite (`AGENTS.md`) runs `ktfmtCheck` (`ktfmtFormat` for
formatting), custom Gradle checks `checkCancellationRethrow` and
`checkItemProjection`, `compileDebugKotlin`, `testDebugUnitTest`,
`:app:lintDebug`, and `:app:testDebugScreenshotTestDefaultTestSuite`.
- JVM unit and Robolectric tests under `app/src/test/java/com/makd/afinity/` use
shared test utilities such as `testutil/FakeApiClient.kt` to test repositories,
Room database migrations, Audiobookshelf download workers
(`AbsMediaDownloadWorker`), and ViewModels, with JaCoCo configured to include
Robolectric class execution.

- Navigation defaults in NavigationPreferenceDefaults.kt (com.makd.afinity)
enable the navigation drawer by default (DEFAULT_NAVIGATION_DRAWER_ENABLED =
true) with individual library menu entries (DrawerLibrariesMode.EACH, preserving
legacy libraries_in_drawer = true without individual_libraries_in_drawer as
DrawerLibrariesMode.SCREEN).
- The side_sheet_enabled preference defaults to true and opens side sheets in
both landscape orientation and unfolded foldable postures.
- Gradle verification runs ktfmtCheckMain (which also checks untracked Kotlin
files under main source sets and is enforced by a git pre-push ktfmtCheck hook),
ktfmtCheckTest, custom static checks (checkCancellationRethrow,
checkItemProjection), testDebugUnitTest, lintDebug, and
testDebugScreenshotTestDefaultTestSuite.

- AppModalNavigationDrawer wraps Material 3 ModalWideNavigationRail and hosts
AppNavigationDrawerContent inside the header slot (with zeroed
expandedHeaderTopPadding, contentPadding, and windowInsets, plus
statusBarsPadding() on the inner header) so the drawer renders full-bleed
without a 20.dp trailing seam.
- Visual UI components and UX fixes should expose stateless composable overloads
decoupled from Hilt ViewModels and include @ScreenshotWindowPreviews coverage in
app/src/screenshotTest, updating reference PNGs via
:app:updateDebugScreenshotTestDefaultTestSuite and verifying with
:app:testDebugScreenshotTestDefaultTestSuite.

- In unfolded/expanded layouts, the pinned floating navigation drawer
(`PinnedNavigationDrawer.kt`, `shouldHidePinnedDrawerForRoute`) stays visible
across authenticated sub-screens (movie/TV/season/person details, search,
settings) and hides only on pre-auth/onboarding and full-screen
player/reader/viewer routes.
- Pinned drawer clearance (`272.dp` via `LocalPinnedDrawerStartInset` and
`LocalPinnedDrawerWindowInset`) is applied automatically by `AfinityScreen`
(`insetContentForPinnedDrawer = true`) and `pinnedDrawerComposable`; screens
with full-bleed horizontal carousels opt out
(`insetContentForPinnedDrawer = false`) and use `LocalDetailEdgePadding` or
`PortraitDetailLayout(edgeToEdgeItems = true)` (`StartInsetLazyListScope`) so
rows scroll edge-to-edge without double-padding non-bleed items.
- Movie, TV show, and season detail sub-screens use edge-to-edge horizontal
scrolling rows and a blurred top app bar consistent with the home screen.
- The full Gradle verification suite consists of `ktfmtCheck`,
`checkCancellationRethrow`, `checkItemProjection`, `compileDebugKotlin`,
`testDebugUnitTest`, `:app:lintDebug`, and
`:app:testDebugScreenshotTestDefaultTestSuite`.

- When navigation drawer mode is enabled on unfolded foldables and tablets
(`windowWidth >= 600.dp && windowHeight >=
500.dp` via `shouldPinNavigationDrawer`), `AppPinnedNavigationDrawer` pins a `240.dp`-wide floating card inset `16.dp` from start/top/bottom safe insets with `24.dp
` rounded corners and a semi-transparent backdrop blur (`PinnedDrawerBlur.kt`).
- `LocalPinnedDrawerStartInset` (`256.dp` when pinned, `0.dp` otherwise) is
added to horizontal row `contentPadding` (including `CardRow` and
`DiscoverSection`) so carousels start to the right of the drawer at rest while
scrolling behind the blurred card into the outer `16.dp` margins.
- Full verification for UI changes runs `ktfmtCheck`, `:app:lintDebug`,
Robolectric/unit tests, and `:app:testDebugScreenshotTestDefaultTestSuite`.

- Build artifacts (`base.archivesName`) and R8 mapping archives
(`archive<Variant>Mapping`) in `app/build.gradle.kts` use the
`jellyfin-client-v<versionName>` prefix instead of the legacy `afinity-` prefix.
- Because `app/build.gradle.kts` toggles `splits.abi` globally via
`isBundleBuild` whenever a `bundle*` task is present in the Gradle invocation,
`:app:bundleNightly` (and other `bundle*` tasks) must be run in a separate
`./gradlew` invocation from `:app:assembleDebug`, lint, and test tasks.

- Application ID is xyz.klinker.jellyfin (Kotlin base package com.makd.afinity);
pushing to origin master triggers Jenkins to build the nightly APK.
- Nightly builds enable <profileable android:enabled="true" android:shell="true"
/> via app/src/nightly/AndroidManifest.xml, wire
androidx.compose.runtime:runtime-tracing strictly under nightlyImplementation,
and gate custom PerfTrace helpers (PerfTrace.kt) on BuildConfig.IS_NIGHTLY
alongside ReportDrawnWhen/ReportDrawnAfter markers (StartupDrawReporting.kt).
- Compose compiler stability and skippability reports are generated with
-PcomposeMetrics=true alongside app/compose_compiler_config.conf.
- Standard Gradle verification runs ktfmtFormat/ktfmtCheck, custom tasks
checkCancellationRethrow and checkItemProjection, compileDebugKotlin,
testDebugUnitTest, :app:lintDebug, and
:app:testDebugScreenshotTestDefaultTestSuite.

- TopAppBar progressive blur (Modifier.topBarBlurBackdrop in
TopBarProgressiveBlur.kt) extends 16.dp (DefaultTopBarBlurBottomExtension) below
the bar height in draw/clip space without altering TopAppBar layout height or
touch targets; visual top-bar updates require regenerating reference screenshots
via :app:updateDebugScreenshotTestDefaultTestSuite.
- Project verification runs ktfmtCheck (:app:ktfmtCheckMain),
checkCancellationRethrow, checkItemProjection, lintDebug, testDebugUnitTest, and
:app:testDebugScreenshotTestDefaultTestSuite; because the local pre-push hook
runs ktfmtCheck across untracked workspace files, isolated commits from a dirty
workspace should be pushed from a temporary clean detached git worktree.

- Maintains a fork synced with upstream/master, enforcing Slack Compose lint
rules (such as ComposeModifierMissing and ComposeParameterOrder) via
app/lint-baseline.xml (refreshed with ./gradlew :app:updateLintBaselineDebug)
and storing screenshot test reference PNGs under
app/src/screenshotTestDefaultDebug/reference/.

- Home screen horizontal rows (CardRow, MusicVideoCardRow, MediaRowSkeleton)
must scroll edge-to-edge: keep outer section Columns unpadded horizontally,
apply Modifier.padding(horizontal = CardDimensions.RowGutter) to
HomeSectionHeader, and pass contentPadding = CardDimensions.RowContentPadding
(16.dp) to the LazyRow.
- Full Gradle verification suite runs ktfmtCheck, checkCancellationRethrow,
checkItemProjection, compileDebugKotlin, testDebugUnitTest, :app:lintDebug, and
:app:testDebugScreenshotTestDefaultTestSuite (requiring reference image updates
when UI layouts intentionally change).

- HomeScreen uses a scroll-driven progressive gradient backdrop blur (0.dp
bottom to 20.dp top) paired with a 0.25f vertical surface scrim behind
AfinityTopAppBar via Modifier.topBarBlurSource and Modifier.topBarBlurBackdrop
(TopBarProgressiveBlur.kt), replacing the previous opaque top bar cut.
- rememberTopBarScrollProgress (TopBarScrollProgress.kt) maps Home LazyListState
scroll position to a 0f..1f ramp over 450.dp when the hero carousel is present
(clamped to hero height on shorter viewports) or 64.dp when the hero is hidden
or offline.

- Audio and podcast playback is coordinated across AudioMiniPlayerOverlay,
MusicPlaybackManager, AudioService, and PodcastProgressTracker;
resolvePodcastProgress treats positions below 10,000 ms as 0 ticks (clearing
episode resume progress), so stop(), pauseForCast(), and track transitions must
capture and report the outgoing playback position before clearMediaItems()
resets state to 0L.

- In TV mode (`LocalIsTelevision.current`), `shouldPinNavigationDrawer` in
`PinnedNavigationDrawer.kt` returns `false` so the navigation drawer starts
collapsed (accessible via the top-left menu button and
`AppModalNavigationDrawer`) while keeping `HeroCarousel` enabled without
modifying upstream `MainNavigation.kt`.
- TV mode defaults initial screen focus to the `HeroCarousel` Play button across
all four hero layouts (`HeroContentRich`, `HeroContentCentered`,
`HeroPeekContentRich`, and `HeroPeekContentCentered`) via
`rememberHeroPlayFocusRequester` guarded by `rememberSaveable`, and uses
`focusOutline` across media and detail cards for D-pad focus highlights.
- Full Gradle verification runs `ktfmtCheck`, `checkCancellationRethrow`,
`checkItemProjection`, `compileDebugKotlin`, `testDebugUnitTest`,
`:app:lintDebug`, and `:app:testDebugScreenshotTestDefaultTestSuite`.

- Podcast album pages reuse MusicAlbumScreen and MusicAlbumViewModel, using
PodcastProgressTracker.isPodcastAlbum(albumId) (with offline/legacy cache
fallbacks) to expose MusicAlbumUiState.isPodcast and route episode clicks to
PodcastEpisodeDetailScreen via Destination.createPodcastEpisodeDetailRoute
instead of starting immediate playback.
- Full Gradle verification suite runs ktfmtCheck (ktfmtFormat to format), custom
checks checkCancellationRethrow and checkItemProjection, compileDebugKotlin,
testDebugUnitTest, :app:lintDebug, and
:app:testDebugScreenshotTestDefaultTestSuite
(:app:updateDebugScreenshotTestDefaultTestSuite to update reference
screenshots).

- Offline auto-download (com.makd.afinity.data.autodownload) combines a 4-hour
periodic WorkManager sync (AutoDownloadScheduler / AutoDownloadWorker),
15-minute throttled foreground syncs in AutoDownloadManager (cold launch, server
reconnect, exiting Offline Mode, and session or library preference changes), and
immediate syncs on Jellyfin WebSocket mediaChangeManager.itemsAdded events
(debounced by 2s and bypassing the 15-minute throttle via
scheduler.triggerSyncNow(wifiOnly, replace = true) when online, authenticated,
permitted by canDownload, and auto-download libraries are enabled).
- Gradle verification suite includes ktfmtFormat/ktfmtCheck, custom static
checks checkCancellationRethrow and checkItemProjection, compileDebugKotlin,
testDebugUnitTest, :app:lintDebug, and
:app:testDebugScreenshotTestDefaultTestSuite.

- Product goal is to eventually replace Symphonium as a unified Android client
for both video and audio content (music, audiobooks, and podcasts).
- Continue Listening (JellyfinMediaRepository, PodcastHomeHelpers,
PodcastHomeSections) merges and deduplicates in-progress AudioBook and podcast
Audio items sorted by lastPlayedDate, querying Items with Filters=IsResumable
instead of /Items/Resume so libraries hidden by LatestItemsExcludes are still
included.
- Latest Podcasts is a configurable HomeRow backed by AppDataRepository that
caches and displays unplayed episodes from podcast libraries, preferring
episode-embedded artwork over podcast-wide show artwork when available.
- Podcast playback progress is tracked and synced via PodcastProgressTracker and
MusicProgressReporter.
- Full Gradle verification pipeline includes ktfmtCheck,
checkCancellationRethrow, checkItemProjection, compileDebugKotlin,
testDebugUnitTest, :app:lintDebug, and
:app:testDebugScreenshotTestDefaultTestSuite.

- Supports Android TV and D-pad/keyboard navigation directly on the shared
`MainActivity` and `PlayerActivity` architecture (`LEANBACK_LAUNCHER`,
`Context.isTelevision()` / `LocalIsTelevision`, pure-Compose focus
rings/outlines, and `PlayerRemoteKeyHandler`) rather than a separate TV
activity, preserving compatibility with future Kotlin Multiplatform and web
keyboard navigation goals.
- Uses `minSdk = 34` (lowered from 35 for Android TV device compatibility) with
API 35 features such as `PdfRenderer` text extraction in `BookPages.kt` guarded
by SDK version checks.

- Publishes signed release bundles (`:app:bundleRelease`) for application ID
`xyz.klinker.jellyfin` to the Google Play `alpha` track via
`fastlane android publish_release`, using `PLAY_RELEASE_STATUS` (`completed` by
default, or `draft` while in Play Console Draft state).
- Jenkins job (`/mnt/user/docker/jenkins/home/jobs/jellyfin-client/config.xml`
on `unraid-nas`) binds `PLAY_SERVICE_ACCOUNT_JSON`
(`google-play-service-account` in GCP project `562752253464`) and
`ANDROID_KEYSTORE_*` credentials to run `fastlane android publish_release`,
falling back to `./gradlew bundleRelease`.

- LibraryPlaybackSpeedStore persists playback speeds (0.5x–3.0x, defaulting to
1.0x) in DataStore per library using keys playback_speed_abs_<libraryId>
(falling back to mediaType) for Audiobookshelf and playback_speed_jf_<libraryId>
for Jellyfin audiobook and podcast libraries, while caching item-to-library
mappings for offline playback.
- Jellyfin podcast playback speed resolution uses
PodcastProgressTracker.resolvePodcastTrack() and persisted albumId-to-libraryId
mappings in AutoDownloadPreferences so multiple podcast libraries maintain
independent speeds online and offline without affecting regular music playback.
- AudioService.playResolved() re-applies persisted library playback speed after
ensurePlayerInitialized() so speeds survive player tearDown(), and
MusicCastRemote gates the Cast lyrics overlay with !playbackState.isPodcast.

- Auto-download architecture (com.makd.afinity.data.autodownload and
AutoDownloadWorker): AutoDownloadManager, AutoDownloadPolicy,
AutoDownloadPreferences, AutoDownloadScheduler, and PlayedItemEventBus manage
per-(serverId, userId) library auto-downloads for unplayed and in-progress items
with a 6-hour retry cooldown on failed downloads.
- Auto-download scoping and playback cleanup: Tracks per-library auto-managed
item IDs separately so manual downloads remain untouched, caches podcast album
IDs for offline podcast tracking (mapping Music libraries for podcasts/music and
Books libraries for audiobooks), and automatically deletes auto-managed
downloads upon playback completion via PlayedItemEventBus hooks in
PodcastProgressTracker and JellyfinAudiobookReporter.
- Gradle verification suite runs ktfmtCheck (formatted via ktfmtFormat), custom
checks checkCancellationRethrow and checkItemProjection, compileDebugKotlin,
testDebugUnitTest, :app:lintDebug, and
:app:testDebugScreenshotTestDefaultTestSuite.

- Home screen Latest Audiobooks and Latest Podcasts shelves sort items
newest-first via sortedByRecency() in PodcastHomeHelpers.kt (using premiereDate
and dateCreated on AfinityTrack and AfinityAudiobook) inside AppDataRepository
(applyBookShelves, applyPodcastShelves, and refreshPlaybackSections).
- Selecting a podcast episode on the home screen navigates to
PodcastEpisodeDetailScreen (PodcastEpisodeDetailViewModel) instead of starting
playback immediately, using ItemStore.project with offline DB fallback and
exposing watched, favorite, and download controls.

- Podcast episodes (stored as Jellyfin Audio items) bypass SessionApi playback
start/progress/stop calls in MusicProgressReporter and CastManager; instead,
PodcastProgressTracker syncs resume state via UserDataApi using
syncPeriodicIfDue and an allowCompletion flag so periodic syncs and pauses near
the end of an episode do not mark it played prematurely.
- WebSocket UserDataChanged events directly drive Continue Listening and Latest
Podcasts visibility in HomeViewModel as well as played-item download deletion
(isMarkedPlayedEvent) in AutoDownloadManager, so podcast and audiobook progress
reporting in PlaybackRepository and JellyfinPlaybackRepository must avoid
emitting transient Played = true or zeroed PlaybackPositionTicks states during
active playback and pause.

- Uses a flat, zero-shadow UI design across dark and light themes: card
elevation shadows and the AppPinnedNavigationDrawer drop shadow are removed
outright without replacement borders/outlines for visual consistency and to
eliminate ShadowCircularRRectOp GPU overhead.
- PinnedDrawerBlur renders on a 0.25x downscaled layer, and
TopBarProgressiveBlur uses a single-pass 0.25x 20dp blur masked with a
smoothstep vertical alpha gradient (holding 1.0 alpha across the top 55% and
feathering to 0.0 at 100%) over full-res content, locking unfolded 2076x2152
scrolling at 120Hz with zero jank.
- HeroCarousel and PortraitDetailLayout avoid offscreen alpha = 0.99f +
BlendMode.DstIn saveLayers, HeroTone decodes downsampled 160x90 bitmaps, and
UserImageStore downsamples and caches user avatars as 256px JPEGs using unique
temp files.
- SessionManager uses optimistic startup session restoration (skipping initial
refreshUserPolicy) with asynchronous server address validation on sessionScope,
refreshing user policy once after validation and persisting updated credentials
when a server URL switches.
- CastManager offloads Dagger instantiation and Google Play Services
availability checks onto Dispatchers.IO before switching to
Dispatchers.Main.immediate for CastContext.getSharedInstance, which enforces
main-thread invocation.
- The repository's git pre-push hook runs ktfmtCheckMain across the workspace
and blocks pushes if unrelated untracked WIP Kotlin files are unformatted.

- PlayerViewModel handles container and decode PlaybackExceptions (such as
ERROR_CODE_PARSING_CONTAINER_UNSUPPORTED) via retryWithTranscodeFallback(),
setting forceTranscodeFallback = true and reloading media with enableDirectPlay
= false.
- Full Gradle verification suite runs ktfmtCheck, static checks,
compileDebugKotlin, testDebugUnitTest, :app:lintDebug, and
:app:testDebugScreenshotTestDefaultTestSuite.

- App (`com.makd.afinity`) retains
`android.permission.CHANGE_WIFI_MULTICAST_STATE` for mDNS discovery in
`LocalServiceDiscovery.kt` (which guards `WifiManager` access) while explicitly
setting `<uses-feature android:name="android.hardware.wifi"
android:required="false" />`, guarded by `AppManifestFeaturesRobolectricTest `.
- Full Gradle verification pipeline runs `./gradlew ktfmtCheck
checkCancellationRethrow checkItemProjection compileDebugKotlin
testDebugUnitTest :app:lintDebug :app:testDebugScreenshotTestDefaultTestSuite
:app:assembleDebug`.

- Play Store package `xyz.klinker.jellyfin` is published from Jenkins via
`fastlane android publish_release`, which builds `:app:bundleRelease`, uses
`app.versionName` from `gradle.properties` unmodified, and computes version
codes as `app.versionCode * 10000 + BUILD_NUMBER` (staying above existing Play
track version codes).
- Fastlane `publish_release` reads comma-separated `PLAY_TRACKS` (defaulting to
`internal,alpha` via `PlayReleaseHelper.parse_tracks`, replacing `PLAY_TRACK`),
uploading the `.aab` to the first track and promoting the release to remaining
tracks with status controlled by `PLAY_RELEASE_STATUS` (default `completed`, or
`draft` before initial Play review approval).
- Foreground service declarations: `FOREGROUND_SERVICE_MEDIA_PLAYBACK` is used
by Media3 `AudioService` for background Jellyfin and Audiobookshelf audio
playback, and `FOREGROUND_SERVICE_DATA_SYNC` is used by WorkManager workers
`MediaDownloadWorker` and `AbsMediaDownloadWorker` for user-initiated offline
media downloads.

- PlayerViewModel (ui/player/PlayerViewModel.kt) handles playback source
resolution across local offline files, DirectPlay, and automatic Transcode
fallback (retryWithTranscodeFallback / forceTranscodeFallback on decode errors),
using atomic StateFlow.update mutations for _uiState across Main and
Dispatchers.IO coroutines.
- Repository enforces ktfmtCheck via a Git pre-push hook and runs CI unit test
builds on Jenkins via unraid-server-android-agent on unraid-nas (192.168.1.95).

- In AudioService.kt, both ABS_AUDIO_ATTRIBUTES (audiobooks/podcasts) and
MUSIC_AUDIO_ATTRIBUTES intentionally use C.AUDIO_CONTENT_TYPE_MUSIC (alongside
MOVIE in PlayerViewModel and MUSIC in ThemeMusicPlayer) so media playback ducks
rather than pauses on incoming notifications.

- In TV mode (com.makd.afinity), HomeScreen directs initial focus to the first
available content row below HeroCarousel via HomeTvFocus.kt and
LocalCardRowInitialFocusRequester (prioritizing continue
watching/reading/listening, then next up, then library rows while waiting for
initial row loads) and scrolls the LazyColumn to (0, 0) when focus moves to
HeroCarousel.
- Detail screens (ItemDetailScreen.kt, DetailPrimaryButton.kt,
PlaybackSelectionButton.kt) and playback side sheets immediately move focus to
the primary Play button in TV mode, covered by TvFocusNavigationRobolectricTest.
- Focused TV UI elements use an animated scale-up indication (FocusIndication.kt
with TraversableNode handling for nested focusables, paired with
CardDimensions.kt and clip ordering adjustments) instead of focus outlines.

- Successful online playback syncs in `JellyfinPlaybackRepository` (non-music
`reportPlaybackProgress` and `reportPlaybackStop`) and `PodcastProgressTracker`
call `UserDataDao.updateSyncedPlaybackState` (`toBeSynced = 0`, preserving
already-played state) so `UserDataSyncWorker` cannot overwrite newer server
progress with stale offline `userdata` rows.
- `JellyfinAudiobookLoader` and `PodcastEpisodeDetailViewModel` overlay unsynced
local `userdata` (`toBeSynced = true`) onto online responses, and
`MusicTrackEntity.toAfinityTrack` preserves local `playbackPositionTicks` and
`played` state for downloaded podcasts.
- `JellyfinAudiobookReporter` schedules `UserDataSyncScheduler` when progress or
stop calls fail offline and retries `reportPlaybackStart` after offline starts
or pauses >= 15 minutes.

- Codebase is a single-module Android app (`:app`, package `com.makd.afinity`,
~250k LOC across ~1,070 Kotlin files) forked from `MakD/AFinity`, where major
multi-module or Kotlin Multiplatform restructures permanently break upstream
mergeability.
- Kotlin Multiplatform adoption is blocked across layers by heavy coupling to
Android `R.*` resources, Hilt (`@HiltViewModel`), `Timber`, and
`android.content.Context`, while pervasive `java.*` usage (`UUID`, `java.time`,
`java.io`, `java.net`) can be retained on JVM Desktop (Linux) but requires a
data-layer rewrite (`kotlin.uuid`, `kotlinx-datetime`, Okio) for Web (Wasm/JS).

- TV launcher UI components in `com.makd.afinity.tvlauncher.ui` (such as
`TvAppsRowSection.kt` and `TvAppActionsDialog`) use `LocalIsTelevision` and
`rememberTvInitialFocusRequester` for TV D-pad focus management, which must be
provided alongside `InputMode.Keyboard` in Robolectric TV UI tests
(`TvLauncherUiRobolectricTest`).
- The full Gradle verification suite runs `ktfmtCheck`,
`checkCancellationRethrow`, `checkItemProjection`, `compileDebugKotlin`,
`testDebugUnitTest`, `:app:lintDebug`, and
`:app:testDebugScreenshotTestDefaultTestSuite`.

- Optional TV launcher mode is isolated under
`app/src/main/java/com/makd/afinity/tvlauncher/` (`TvLauncherManager`,
`TvLauncherStatus`, `TvInstalledAppsRepository`, `TvAppArtworkCache`,
`TvLauncherViewModel`, and `ui/` composables) backed by a disabled-by-default
`.TvLauncherAlias` `<activity-alias>` in `AndroidManifest.xml` and lazy
`TvLauncherManager` injection on non-TV devices.
- When TV launcher mode is active, TV Settings shows the `adb` command to set
the default home activity, the Home screen adds an installed apps row (excluding
`com.makd.afinity` and evicting `TvAppArtworkCache` entries on `LauncherApps`
callbacks), login/unauthenticated screens render `TvLauncherFallbackPanel`
(respecting `LocalPinnedDrawerStartInset`), and `TvLauncherManager.disableAlias`
blocks turning off the alias if no other enabled `CATEGORY_HOME` launcher
exists.
- Full Gradle verification runs `ktfmtCheck`, `checkCancellationRethrow`,
`checkItemProjection`, `compileDebugKotlin`, `testDebugUnitTest` (using
`@RunWith(RobolectricTestRunner::class)` for `PackageManager` and Compose UI
tests), `:app:lintDebug`, and `:app:testDebugScreenshotTestDefaultTestSuite`.

- Single-module Android monolith (`:app` plus `:benchmark`) whose build times
are primarily bottlenecked by low-parallelism phases (KSP for Hilt/Room,
`kotlinc` + Compose compiler, Android Lint, and R8).
- `gradle.properties` sets `org.gradle.jvmargs=-Xmx12g
-Dfile.encoding=UTF-8`, `kotlin.daemon.jvm.options=-Xmx6g`, `org.gradle.workers.max=10`, and `org.gradle.caching=true
` (without configuration cache).
- `.github/workflows/ci.yml` writes runner-safe Gradle limits (`-Xmx4096m`,
`kotlin.daemon.jvm.options=-Xmx2g`, `org.gradle.workers.max=4`) to
`$GRADLE_USER_HOME/gradle.properties` for `ubuntu-latest`, while Jenkins
(`unraid-nas`) and `fastlane/Fastfile` pass only `--no-daemon` and inherit
heap/worker settings from `gradle.properties`.

- TV player overlay and scrubbing helpers live in `PlayerTvOverlay.kt`:
`PlayerSeekBarDpadController` handles accumulated D-pad Left/Right scrubbing
with Trickplay preview and Center/debounce/focus-exit seek commit,
`PlayerOverlayBackdrop` provides unfocusable focus-trapping scrims with
Back/Escape dismissal, and `rememberPlayerOverlayInitialFocusRequester` manages
initial focus and restoration across player popups.
- `PlayerViewModel` derives `showPlayButton` from
`showControls && !isControlsLocked` across transient buffering states, updates
`_playbackProgress` optimistically on `PlayerEvent.SeekRelative`, and suppresses
`startControlsAutoHide()` while any overlay panel is open.

- TV mode (`LocalIsTelevision.current`) forces `rememberTopBarBlurState`
progress to `0f` in `TopBarProgressiveBlur.kt`, disabling top app bar blur,
graphics layer recording, and scrims across `HomeScreen` and detail screens.
- `HeroCarousel` on `HomeScreen` uses `tvHeroPinBringIntoViewToTop`
(`BringIntoViewModifierNode` in `HomeTvFocus.kt`) to pin `BringIntoView`
requests from any hero button to `(0, 0)`, while `CardRow` and
`SpotlightCarousel` apply `Modifier.tvFocusFirstOnEnter` (`TvFocus.kt`) to
always focus the first item when entering a section.
- `FocusIndication.kt` (`drawFocusHighlight`) renders focus highlights in the
draw phase without layout-layer scaling—using a top-down white sheen (`0.24f` to
`0.08f` alpha), a `3.dp` high-contrast border with a dark outer halo, and a
hoisted `DefaultFocusShape`.

- Offline playback progress is persisted in Room userdata with toBeSynced = true
(scoped by userId, itemId, and serverId via DatabaseRepository.getUserData);
JellyfinMediaRepository overlays pending toBeSynced local userdata onto
server-fetched Continue Listening podcast episodes and audiobooks via
withPendingUserData and includes offline-started downloaded tracks.
- Authoritative detail loads (PodcastEpisodeDetailViewModel,
AudiobookDetailViewModel), PodcastProgressTracker, and UserDataSyncWorker
publish resolved playback progress back into ItemStore so stale server payloads
cannot overwrite local resume positions.
- UserDataDao.markUserDataSyncedIfUnchanged and
UserDataSyncWorker.clearSyncedSnapshot use atomic compare-and-clear updates with
three-state handling so concurrent online syncs modifying or clearing toBeSynced
mid-upload do not trigger stale ItemStore patches or redundant worker retries.

- In TV mode (`LocalIsTelevision.current`), `AfinityTopAppBar` uses a `60.dp`
height (vs `48.dp` on mobile), `40.dp` `AfinityBackButton`, and
`LocalMinimumInteractiveComponentSize = Dp.Unspecified` so scaled focus outlines
on top bar buttons do not clip.
- TV `HomeScreen` gates top app bar focus so D-pad navigation only enters top
bar actions from the topmost home list row, and restores focus to the home list
via `rememberHomeTvFocusPlan` and `HomeTvReturnFocusEffect` when returning to
Home.

- On `HomeScreen`, the scroll-to-top `FloatingActionButton` is never composed or
drawn in TV mode (`shouldShowHomeScrollToTop` in `HomeTvFocus.kt` requires
`!isTelevision && firstVisibleItemIndex > 3`) so it cannot grab D-pad focus or
break row navigation.

- TV launcher Home screen app pinning (`com.makd.afinity.tvlauncher`) persists
ordered pinned package names in `AppPreferences` DataStore
(`tv_launcher_pinned_apps` via `TvPinnedAppsStore`, empty by default), resolves
`pinnedApps` against installed apps in pin order in `TvLauncherViewModel`, and
renders only pinned apps plus a trailing `TvAllAppsTile` in `TvAppsRowSection`
with long-click Pin/Unpin actions in `TvLauncherAppsDialog`.
- Gradle verification enforces `ktfmtCheck`, `checkCancellationRethrow`,
`checkItemProjection`, `compileDebugKotlin`, `testDebugUnitTest`,
`:app:lintDebug` (including `ComposeViewModelForwarding`, requiring shared
composables to accept state and callbacks rather than forwarded `ViewModel`
instances), and `:app:testDebugScreenshotTestDefaultTestSuite`.

- Top bar actions (`AfinityTopAppBar`, `TvLauncherTopBarActions`) avoid setting
`canFocus = true` unconditionally when `LocalTopBarButtonsFocusable` is enabled
so Compose's `Focusability.SystemDefined` touch-mode gating remains active, and
`FocusIndication` (`FocusScaleIndicationNode`, `FocusScaleNode`) suppresses TV
focus scale, border, halo, and sheen visuals during `InputMode.Touch` on non-TV
devices.

- AudioService uses two distinct playback engines: ActiveEngine.MUSIC
(MusicQueueManager, PodcastProgressTracker, MusicPlayerScreen) for music and
podcasts, and ActiveEngine.ABS (AudiobookshelfPlayer,
JellyfinAudiobookStarter/JellyfinAudiobookReporter, AudiobookshelfPlayerScreen)
for Audiobookshelf and Jellyfin audiobooks.
- Home screen Continue Listening (ContinueListeningQueue,
ContinueListeningNavigationEffect, ContinueListeningQueueSheet) coordinates
cross-engine autoplay and an interactive Up Next queue (drag-to-reorder,
swipe-to-remove, clear, and jump-to-item with live progress saving) across mixed
Jellyfin audiobooks and podcasts while leaving Audiobookshelf's shelf separate
and clearing on unrelated playback.

- App source lives under package com.makd.afinity, with offline media managed by
JellyfinDownloadRepository and DatabaseRepositoryImpl and playback/casting
handled by PlayerActivity and PlayerViewModel.
- Downloaded shows and music share on-disk shows/ and music/ directories across
users on the same server, requiring cross-user reference checks before recursive
directory deletion.

- In TV and non-touch keyboard modes (`PlayerTvOverlay.kt`,
`PlayerControls.kt`), the video player `SeekBar` omits `.focusOutline` and
instead animates (`150ms`) track and chapter-marker opacities
(`rememberSeekBarVisualStyle`) while growing `TvSeekBarThumb` from `10.dp` to
`20.dp` inside a fixed `20.dp` container on focus or active seek, preserving
standard `SliderDefaults` in touch mode.

- Non-live video player seekbar (`PlayerControls.kt` / `SeekBarTimestamps.kt`)
stacks `SeekBarTimestamps` (current position at start, total or toggled
`-remaining` time at end) above a full-width Material 3 `Slider` inside a
`Column` (`8.dp` horizontal padding, `2.dp` vertical spacing), while live
channels retain the inline live bar and `LIVE` badge.
- `seekBarAnchor` is reported on the outer seekbar `Column` so
`TrickplayPreview` clears the timestamp row, and `overlayBottomPadding` is
`116.dp` while controls are visible so skip and sleep-timer prompts clear the
stacked seekbar.
- The clickable end timestamp (`onToggleRemainingTime`) uses
`focusProperties { canFocus = false }` so Android TV D-pad up-navigation moves
directly from the seekbar to the center controls.
- Compose screenshot test baselines are updated via
`:app:updateDebugScreenshotTestDefaultTestSuite`, and the full verification
suite includes `ktfmtCheck`, static checks, unit/Robolectric tests, `lintDebug`,
and screenshot tests.

- Tapping items in Continue Listening on the Home screen (online and offline)
and the Audiobookshelf tab starts or resumes playback immediately instead of
navigating to the details screen.
- AUDIOBOOKSHELF_PLAYER_ROUTE and createAudiobookshelfPlayerRoute
(Destination.kt, MainNavigation.kt) support an optional autoPlay navigation
argument (defaulting to false for mini-player taps); when autoPlay is true,
AudiobookshelfPlayerViewModel.startPlayback resumes a matching already-loaded
paused local or Audiobookshelf cast session immediately.
- MusicPlayerViewModel.playOrResumeTrack handles direct podcast playback by
resuming an already-loaded paused local or cast track without restarting the
queue, or starting the playback service with a new single-item queue, checking
castManager.castState.value.isMusicCasting synchronously.

- TV hero carousel (`HeroCarouselTv.kt`, `HeroCarousel.kt`) caps TV mode height
to `2f / 3f` (`HeroTvHeightFraction` via `resolveHeroHeightFraction`) while
preserving `HeroFadeHeight` bottom fade and `HeroBottomOverlap` into the content
row below, keeping `HeroContentRich` action buttons clear of the overlap.
- TV hero carousel wraps pager indicators in `HeroTvPagerControls` (with
`resolveNextHeroPage` and `animateHeroPageStep`) for `HeroContentRich` and
landscape `HeroCardCarousel` to provide D-pad-focusable Previous/Next manual
slide controls when focus pauses auto-advance.
- TV launcher network indicator tracks `NetworkTransport` (`ETHERNET`, `WIFI`,
`OTHER`, `NONE`) across `NetworkTransport.kt`, `NetworkConnectivityMonitor.kt`,
`TvLauncherViewModel.kt`, and `TvLauncherTopBarActions.kt`, rendering
`ic_ethernet.xml` for wired TV connections.
- TV focus indication uses `ValueAnimator` in `FocusOutlinePulseController` to
drive a pulsing white focus outline (`drawFocusHighlight`) alongside a more
transparent highlight overlay.
- Standard Gradle verification suite includes `ktfmtCheck`,
`checkCancellationRethrow`, `checkItemProjection`, `compileDebugKotlin`,
`testDebugUnitTest`, `:app:lintDebug`, and
`:app:testDebugScreenshotTestDefaultTestSuite`.

- TV Launcher activity alias is
xyz.klinker.jellyfin/com.makd.afinity.TvLauncherAlias; in-app TV Launcher
settings instructions document re-enabling both
com.google.android.apps.tv.launcherx and com.google.android.tungsten.setupwraith
before disabling Jellyfin as the launcher so the TV is not left without a
fallback HOME activity.
- TV Home button reset is coordinated via CardRowInitialTargetHandle
(LocalCardRowInitialTargetHandle) in TvFocus.kt/CardRow.kt and
HomeTvFocusState.resetToInitialPosition / HomeTvResetToInitialEffect in
HomeTvFocus.kt: it no-ops when isAtInitialPosition is true (item 0 of the target
row is already focused and visible), focuses item 0 directly when the target row
is visible so PivotBringIntoViewSpec animates smoothly, or clears focus and
calls animateScrollToItem to the recorded settled initial scroll position (or
resolveHomeTvResetScrollTarget) when returning from off-screen (falling back to
(0, 0) + listFocusRequester when target is null).
- HomeTvResetToInitialEffect guards its settled-position LaunchedEffect with if
(tvFocus.isTelevision) so non-TV devices do not observe
lazyListState.isScrollInProgress.

- Uses application ID xyz.klinker.jellyfin (code namespace com.makd.afinity) and
supports Android TV Home launcher mode via com.makd.afinity.TvLauncherAlias.
- PlayerActivity routes all setPictureInPictureParams and
enterPictureInPictureMode calls through PlayerPipHelper
(safeSetPictureInPictureParams and safeEnterPictureInPictureMode), catching and
logging IllegalStateException and IllegalArgumentException so playback does not
crash when hosted inside the TV HOME launcher task.
- PlayerWrapperViewModel initializes _isLoading to true so frame 1 of
PlayerScreenWrapper renders the loading state instead of briefly flashing
'Failed to load media'.
- Full Gradle verification suite includes ktfmtCheck, checkCancellationRethrow,
checkItemProjection, compileDebugKotlin, testDebugUnitTest, :app:lintDebug, and
:app:testDebugScreenshotTestDefaultTestSuite.
- Pushing to origin/master triggers Jenkins to deploy updates to the Google Play
Store, allowing the TV to receive updates automatically without manual
sideloading.

- Android package ID is xyz.klinker.jellyfin; the main branch is master with a
ktfmtCheck pre-push hook.
- Full Gradle verification suite consists of ktfmtCheck (formatted via
ktfmtFormat), custom static checks, compileDebugKotlin, testDebugUnitTest,
:app:lintDebug, and :app:testDebugScreenshotTestDefaultTestSuite.
- TV scrolling and focus optimizations span FocusIndication.kt
(FocusScaleIndicationNode with lazy focusProgress animation and paced focus
outline pulsing), HomeTvFocus.kt (HomeTvHeroFocusScrollBridge guarded by
tvFocus.isTelevision), MediaBadges.kt (CardIconBadge honoring incoming size
constraints), and a shared measureMetadataOverflowRow helper used by
MetadataOverflowRow.kt and CardRatingPainters.kt, covered by
FocusIndicationRobolectricTest and CardScrollingComponentsRobolectricTest.

- Repository at `/workspace/jellyfin-client` is a fork of `MakD/AFinity`
(`upstream` remote, default branch `master`), synced via an automated workflow
with a zero-agent pre-filter that merges into `master`, runs `ktfmtFormat`,
static checks, compilation, and unit tests (including Robolectric ViewModel
tests), pushes to `origin`, and notifies Slack only on failure.
- In `ItemDetailScreen.kt`, the fork's composable signatures thread individual
state fields (such as `localTrailers` and `versionPositions`) as explicit
parameters rather than referencing `uiState` directly, so upstream UI changes
using `uiState` must be adapted during merges.

- Robolectric Compose unit tests use
`androidx.compose.ui.test.junit4.v2.createComposeRule` rather than the
deprecated `androidx.compose.ui.test.junit4.createComposeRule`, with
`TvFocusNavigationRobolectricTest` configured using
`ComposeUiTestConfig(inputMode = InputMode.Keyboard)`.
- Full Gradle verification includes `ktfmtCheck`, static checks, unit tests,
`:app:lintDebug`, and screenshot tests.

- Updated Gradle to 9.9.3, AGP to 9.5.3, ktfmt to 0.29.0, and MockK to 1.14.13,
and ran ktfmtFormat (commit d62a3367 pushed to master).

- Android Lint findings introduced by upstream merges are absorbed into
app/lint-baseline.xml (which also prunes stale entries) via ./gradlew
:app:updateLintBaselineDebug, and intentional upstream UI changes refresh
screenshot baselines via :app:updateDebugScreenshotTestDefaultTestSuite.
- CI builds run on Jenkins (jenkins and jenkins-android-agent on unraid-nas),
polling master on an H/15 * * * * schedule.

- Android package ID is xyz.klinker.jellyfin.
- Scroll performance optimizations replace Material 3 Card with
MediaCardContainer (explicit Material 3 ripple() and .background(containerColor,
shape).clip(shape)), replace per-card Row/Text/Icon subtrees with a single-node
MediaMetadataRow (Layout + drawBehind, cached hoisted TextMeasurer, hoisted
vector painters, and MetadataRowSemanticsElement via SemanticsModifierNode in
CardRatingPainters.kt), optimize card AsyncImage usage, and pause focus-pulse
animations while scrolling.
- Includes a wildcard Baseline Profile for Play Store release builds (verified
with :app:mergeReleaseArtProfile and :app:compileReleaseArtProfile) so updates
receive immediate install-time AOT optimization instead of waiting for overnight
bg-dexopt.
- Full Gradle verification suite runs ktfmtCheck, checkCancellationRethrow,
checkItemProjection, compileDebugKotlin, testDebugUnitTest, :app:lintDebug, and
:app:testDebugScreenshotTestDefaultTestSuite.

- Fork of upstream MakD/AFinity tracking upstream/master into origin/master;
full Gradle verification covers ktfmtCheck, static checks, compilation, unit
tests, Android Lint (tracked via app/lint-baseline.xml), and screenshot tests.
- Key fork customizations that must be preserved across upstream merges include
podcast episode callbacks (onPodcastEpisodeClick in MainNavigation.kt), Android
TV focus modifiers on top bar controls (LocalTopBarButtonsFocusable,
focusOutline(CircleShape), and MutableInteractionSource in AfinityTopAppBar.kt)
and TV launcher support in LoginScreen.kt, adaptive/blur detail screen handling
(widthSizeClass, rememberDetailTopBarBlurState, ReportDrawnAfterFirstFrame in
ItemDetailScreen.kt), and pinned drawer/card row spacing
(LocalPinnedDrawerStartInset and CardDimensions.RowContentPadding) on request
section skeletons (DiscoverSectionSkeleton, GenresSectionSkeleton in
RequestsSections.kt).
- Upstream Destination.createFilteredMediaRoute uses android.net.Uri.encode, so
JVM unit tests like DestinationRouteTest must mock android.net.Uri.encode.

- TV and grid card rendering uses a unified `MetadataRowNode` (with
`invalidateDraw()`), `FocusScaleNode` (which pauses the focus pulse animation
while scrolling, covered by `FocusIndicationRobolectricTest`),
`CardRatingPainters`, and Baseline Profile rules for scroll performance.
- Full debug verification suite runs `ktfmtFormat`/`ktfmtCheck`, static checks,
unit tests, `:app:lintDebug`, and screenshot tests.

- Fork tracks MakD/AFinity via upstream/master and merges into origin/master.
- In AfinityTopAppBar.kt, local customizations preserve pinned navigation drawer
insets (LocalPinnedDrawerStartInset) and TV LocalMinimumInteractiveComponentSize
(Dp.Unspecified) overrides in both AfinityTopBar and AfinityTopBarButton so
standalone AfinityBackButton/AfinityTopBarButton call sites outside
AfinityTopBar keep tight TV bounds.
- Full Gradle verification runs ktfmtCheck, checkCancellationRethrow,
checkItemProjection, compileDebugKotlin, testDebugUnitTest, :app:lintDebug, and
:app:testDebugScreenshotTestDefaultTestSuite; upstream lint findings (such as
Weblate StringFormatCount issues) can be baselined into app/lint-baseline.xml
via :app:updateLintBaselineDebug.

- `TvLauncherAppsDialogContent`
(`app/src/main/java/com/makd/afinity/tvlauncher/ui/TvAppsRowSection.kt`) uses
`rememberTvInitialFocusRequester(enabled =
apps.isNotEmpty())` inside its `Dialog` content bound to index `0` of the `LazyVerticalGrid` (`itemsIndexed
`) so Android TV initial focus starts on the first app tile instead of the Close
button (skipped when `LocalIsTelevision` is false).
- Full Gradle verification suite runs `./gradlew ktfmtCheck
checkCancellationRethrow checkItemProjection compileDebugKotlin
testDebugUnitTest :app:lintDebug
:app:testDebugScreenshotTestDefaultTestSuite` (with `ktfmtFormat ` for
formatting); Robolectric TV launcher focus tests live in
`TvLauncherUiRobolectricTest.kt` using
`createComposeRule(ComposeUiTestConfig(inputMode = InputMode.Keyboard))`.

- Forks upstream MakD/AFinity (default branch master on both origin and
upstream), preserving custom Android TV focus and inset customizations in
AfinityTopAppBar.kt and HomeScreen.kt across upstream merges.
- Uses an automated upstream sync workflow with a zero-agent pre-filter that
merges upstream/master only on a clean master branch with no unpushed local
commits, validates with the Gradle suite (formatting, compilation, unit tests,
Android Lint, and UI screenshot tests such as FullScreenSearchScreenshotTestKt),
pushes to origin, and notifies Slack only on failure.
