---
topic: android-tv-compatibility
category: knowledge
tags: [knowledge, android-tv-compatibility]
updated_at: 2026-12-30T07:33:35.997297+00:00
compacted_at: 2026-12-30T07:33:35.997297+00:00
compacted_bullets: 30
compacted_chars: 6066
confidence: 0.95
---

# Knowledge: Android TV Compatibility

## Manifest, Features & SDK

- **Universal mobile/TV APK**: Declare `android.hardware.touchscreen` and
  `android.software.leanback` with `android:required="false"`, an
  `android:banner`, and a `CATEGORY_LEANBACK_LAUNCHER` intent filter.
- **Wi-Fi / Ethernet**: `CHANGE_WIFI_MULTICAST_STATE` implicitly marks
  `android.hardware.wifi` as required in the merged manifest; explicitly declare
  it `android:required="false"` and guard `WifiManager` usage at runtime.
- **APK verification**: Run `aapt2 dump badging <apk>` before installing on
  Android 14 TV to confirm `minSdkVersion`, `LEANBACK_LAUNCHER`, DEX version,
  `.so` alignment, and `required="false"` for `touchscreen`, `leanback`, and
  `wifi` (e.g., `uses-feature-not-required: name='android.hardware.wifi'`).
  Verify in Robolectric via `PackageManager.getPackageInfo(...).reqFeatures`
  that `FEATURE_WIFI` lacks `FeatureInfo.FLAG_REQUIRED`.
- **API 34 `minSdk` & JDK 21**: `SequencedCollection` methods like
  `List.removeFirst()` fail Lint (`NewApi`, requires API 35); use
  `removeAt(0)`.

## Custom TV Launcher

- **Conditional home alias**: Never place `CATEGORY_HOME` / `CATEGORY_DEFAULT`
  directly on `MainActivity` in a universal APK. Use a disabled-by-default
  `<activity-alias>` (`android:enabled="false"`) targeting `MainActivity`,
  enabled via `PackageManager.setComponentEnabledSetting` only on TVs. Keep its
  exact component name across refactors/merges so `PackageManager` preserves
  existing ADB default-launcher assignments without a chooser or blank screen.
  On Android 14 (SDK 34), `adb shell` cannot enable a disabled
  `<activity-alias>` in a third-party app; the user must enable it manually
  before running `cmd package set-home-activity --user 0 <component>`.
- **Single-task & Home intents**: Use `launchMode="singleTask"` (typically with
  `stateNotNeeded="true"`) and handle `CATEGORY_HOME` in `onNewIntent` to pop
  `NavController` back to home instead of stacking instances. Pair a monotonic
  trigger (e.g., `scrollToTopTrigger: Long`) with `lastHandledHomeTrigger` for
  `ACTION_MAIN`/`CATEGORY_HOME` or Home button intents so pressing Back to Home
  does not erroneously scroll to top.
- **No PiP in HOME tasks**: Child activities inside a TV HOME task
  (`Task type=home`, `topActivityType=2`) do not support PiP;
  `setPictureInPictureParams` throws `IllegalStateException` in
  `ActivityClientController.ensureValidPictureInPictureActivityParams`. Wrap
  `setPictureInPictureParams` and `enterPictureInPictureMode` to catch and log
  `IllegalStateException` and `IllegalArgumentException`.
- **Android 11+ `<queries>` visibility**: On API 30+, declare `<queries>`
  intents for `CATEGORY_LEANBACK_LAUNCHER`, `CATEGORY_LAUNCHER`, and
  `CATEGORY_HOME`, plus explicit `<package>` entries for stock launchers (e.g.,
  `com.google.android.apps.tv.launcherx`) so disabled stock launchers remain
  visible for recovery checks.
- **Stock launcher override & safety guard**: `cmd package set-home-activity`
  alone is overridden by higher-priority stock `CATEGORY_HOME` intents:
  `com.google.android.apps.tv.launcherx` (`priority=2`, ~267–317 MB RSS across
  main and `:coreservices`) and `com.google.android.tungsten.setupwraith`
  (`priority=1`, ~41 MB RSS). Disable both with
  `adb shell pm disable-user --user 0 <pkg>`, then verify with `HOME` intent
  resolution and `KEYCODE_HOME`. Before disabling a custom `CATEGORY_HOME`
  `<activity-alias>`, verify another enabled `CATEGORY_HOME` launcher exists via
  `PackageManager`; otherwise block disabling until stock launchers are restored
  with `adb shell pm enable <pkg>`.

## TV UI & Networking

- **Network transport tracking**: Track transport type (`ETHERNET`, `WIFI`,
  `OTHER`, `NONE`) in TV indicators instead of assuming Wi-Fi.
- **Hero carousels**: When focus pauses auto-advance, add D-pad-focusable
  Previous/Next controls beside the pager indicator. In Compose, avoid pairing
  `beyondViewportPageCount = 0` with `BoxWithConstraints` subcomposition to
  prevent cold page composition jank.
- **Tight Compose `IconButton` bounds**: Override
  `LocalMinimumInteractiveComponentSize` to `Dp.Unspecified` inside the shared
  button composable itself so standalone call sites retain tight TV bounds.
- **Card scaling (960×540dp viewport)**: Scaling base poster width by `0.75f`
  reduces portrait cards from ~167.8dp to ~125.9dp and landscape cards from
  ~257.7dp to ~194.8dp, keeping 3-poster-to-2-landscape alignment while fitting
  6+ portrait or 4 landscape cards per row.

## Google TV Debugging & Package Trimming

- **ADB connection**: On Ethernet (where Wireless Debugging may be omitted),
  connect via ADB over TCP port 5555 and accept the "Allow USB debugging?"
  prompt on first connection. When port 5555 is closed, pair first via Wireless
  debugging (`_adb-tls-connect._tcp`) using the TV's pairing port and 6-digit
  code before running `adb connect`.
- **Safe-to-disable packages (media-streaming only)** via
  `adb shell pm disable-user --user 0 <pkg>` (Google TV Streamer and Chromecast
  with Google TV `sabrina`):
  - `com.google.android.videos`
  - `com.google.android.marvin.talkback`
  - `com.google.android.tv.remotecontrol.logging` (~40 MB RSS on `sabrina`)
  - `com.android.providers.calendar` (~38 MB RSS on `sabrina`)
  - `com.android.syncadapters.calendar` (~55 MB RSS on `sabrina`)
  - `com.google.android.play.games`
  - `com.google.android.feedback`
  - `com.google.android.tv.feedbackconsent` (Streamer) /
    `com.android.tv.feedbackconsent` (`sabrina`)
  - `com.google.android.healthconnect.controller`
  - `com.google.android.health.connect.backuprestore`
  - `com.google.android.tvrecommendations` (`sabrina`)
- **Optional packages with trade-offs (`sabrina`, leave enabled unless
  unneeded)**:
  - `com.google.android.katniss` (~139 MB RSS, Assistant/voice search)
  - `com.google.android.apps.tv.dreamx` (~109 MB RSS, Ambient Mode/Google Home
    panel)
  - `com.google.android.apps.mediashell` (~56 MB RSS, Cast receiver)
