---
topic: android-tv-compatibility
category: knowledge
tags: [knowledge, android-tv-compatibility]
updated_at: 2026-12-21T07:00:51.831598+00:00
compacted_at: 2026-12-20T07:32:40.631514+00:00
compacted_bullets: 25
compacted_chars: 4850
confidence: 0.95
---

# Knowledge: Android TV Compatibility

## Manifest, Features & SDK

- **Universal phone/tablet/TV APK**: When sharing one `Activity` across mobile
  and TV, declare `android.hardware.touchscreen` and `android.software.leanback`
  with `android:required="false"`, an `android:banner`, and a
  `CATEGORY_LEANBACK_LAUNCHER` intent filter.
- **Wi-Fi / Ethernet compatibility**: Requesting
  `android.permission.CHANGE_WIFI_MULTICAST_STATE` implicitly marks
  `android.hardware.wifi` as required in the merged manifest. Explicitly declare
  it with `android:required="false"` and guard `WifiManager` usage at runtime.
- **APK verification**: Before installing on Android 14 TV, inspect the compiled
  APK with `aapt2` (e.g., `aapt2 dump badging <apk>`) to confirm
  `minSdkVersion`, `LEANBACK_LAUNCHER`, DEX version compatibility, `.so`
  alignment, and `required="false"` for `touchscreen`, `leanback`, and `wifi`
  (e.g., `uses-feature-not-required: name='android.hardware.wifi'`). Unit-test
  in Robolectric via `PackageManager.getPackageInfo(...).reqFeatures` that
  `PackageManager.FEATURE_WIFI` lacks `FeatureInfo.FLAG_REQUIRED`.
- **API 34 `minSdk` & JDK 21**: On `minSdk` 34, JDK 21 `SequencedCollection`
  methods such as `List.removeFirst()` fail Android Lint (`NewApi`, requires API
  35); use `removeAt(0)` instead.

## Custom TV Launcher

- **Conditional home alias**: Never put `CATEGORY_HOME` / `CATEGORY_DEFAULT`
  directly on `MainActivity` in a universal APK. Use a disabled-by-default
  `<activity-alias>` (`android:enabled="false"`) targeting `MainActivity` and
  enable it via `PackageManager.setComponentEnabledSetting` only on TV devices.
- **Single-task navigation**: Use `launchMode="singleTask"` (typically with
  `stateNotNeeded="true"`) and handle `CATEGORY_HOME` in `onNewIntent` to pop
  `NavController` back to home instead of stacking duplicate instances.
- **No PiP in HOME tasks**: Child activities launched inside a TV HOME task
  (`Task type=home`, `topActivityType=2`) do not support Picture-in-Picture;
  `Activity.setPictureInPictureParams` throws `IllegalStateException` ("Current
  activity does not support picture-in-picture") in
  `ActivityClientController.ensureValidPictureInPictureActivityParams`. Wrap
  `setPictureInPictureParams` and `enterPictureInPictureMode` to catch and log
  `IllegalStateException` and `IllegalArgumentException`.
- **Android 11+ `<queries>` visibility**: On API 30+, declare `<queries>`
  intents for `CATEGORY_LEANBACK_LAUNCHER`, `CATEGORY_LAUNCHER`, and
  `CATEGORY_HOME`, plus explicit `<package>` entries for stock launchers (e.g.,
  `com.google.android.apps.tv.launcherx`) so disabled stock launchers remain
  visible for recovery checks.
- **Google TV stock launcher override**: `cmd package set-home-activity` alone
  is overridden by higher-priority stock `CATEGORY_HOME` intents:
  `com.google.android.apps.tv.launcherx` (`priority=2`, ~317 MB RSS across main
  and `:coreservices`) and `com.google.android.tungsten.setupwraith`
  (`priority=1`). Disable both with `adb shell pm disable-user --user 0 <pkg>`.
- **Zero-launcher safety guard**: Before disabling a custom `CATEGORY_HOME`
  `<activity-alias>`, verify via `PackageManager` that another enabled
  `CATEGORY_HOME` launcher exists; otherwise block disabling until stock
  launchers are restored with `adb shell pm enable <pkg>`.

## TV UI & Networking

- **Network transport tracking**: Track transport type (`ETHERNET`, `WIFI`,
  `OTHER`, `NONE`) in TV indicators instead of assuming Wi-Fi.
- **Hero carousels**: When focus pauses auto-advance, add D-pad-focusable
  Previous/Next controls beside the pager indicator. In Compose, avoid pairing
  `beyondViewportPageCount = 0` with `BoxWithConstraints` subcomposition to
  prevent cold page composition jank.
- **Compose tight `IconButton` bounds**: Override
  `LocalMinimumInteractiveComponentSize` to `Dp.Unspecified` inside the shared
  button composable itself (not just a parent top bar) so standalone call sites
  retain tight TV bounds.

## Google TV Debugging & Package Trimming

- **ADB over Ethernet**: TVs on Ethernet may omit Wireless Debugging; connect
  via ADB over TCP port 5555 directly and accept the on-screen "Allow USB
  debugging?" prompt on first connection.
- **Safe-to-disable stock packages**: On Google TV Streamer (media-streaming
  use only), disable unused packages via
  `adb shell pm disable-user --user 0 <pkg>`:
  - `com.google.android.videos`
  - `com.google.android.marvin.talkback`
  - `com.google.android.tv.remotecontrol.logging`
  - `com.android.providers.calendar`
  - `com.android.syncadapters.calendar`
  - `com.google.android.play.games`
  - `com.google.android.feedback`
  - `com.google.android.tv.feedbackconsent`
  - `com.google.android.healthconnect.controller`
  - `com.google.android.health.connect.backuprestore`

- Scaling base poster width by `0.75f` on a 960×540dp Android TV viewport
reduces portrait cards from ~167.8dp to ~125.9dp and landscape cards from
~257.7dp to ~194.8dp, preserving 3-poster-to-2-landscape span alignment while
fitting 6+ portrait or 4 landscape cards per row.
