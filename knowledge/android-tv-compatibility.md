---
topic: android-tv-compatibility
category: knowledge
tags: [knowledge, android-tv-compatibility]
updated_at: 2026-12-04T07:50:04.354522+00:00
compacted_at: 2026-12-04T07:50:04.354522+00:00
confidence: 0.95
---

# Knowledge: Android TV Compatibility

## Manifest, Features & SDK

- **Universal phone/tablet/TV APK**: Sharing one `Activity` across mobile and
  Android TV requires optional `<uses-feature>` entries for
  `android.hardware.touchscreen` and `android.software.leanback`
  (`android:required="false"`), an `android:banner`, and a
  `CATEGORY_LEANBACK_LAUNCHER` intent filter.
- **Wi-Fi feature & Ethernet compatibility**: Requesting
  `android.permission.CHANGE_WIFI_MULTICAST_STATE` implicitly injects a
  required `android.hardware.wifi` feature into the merged manifest. Explicitly
  declare `<uses-feature>` for `android.hardware.wifi` with
  `android:required="false"` and guard `WifiManager` usage at runtime so
  Ethernet-only devices remain compatible.
- **Verifying optional features**: Inspect merged manifests via
  `aapt2 dump badging <apk>` (expecting
  `uses-feature-not-required: name='android.hardware.wifi'`) and unit-test in
  Robolectric via `PackageManager.getPackageInfo(...).reqFeatures` to ensure
  `PackageManager.FEATURE_WIFI` lacks `FeatureInfo.FLAG_REQUIRED`.
- **API 34 `minSdk` & JDK 21**: Lowering `minSdk` from 35 to 34 causes JDK 21
  `SequencedCollection` methods like `List.removeFirst()` to fail Android Lint
  (`NewApi`, requires API 35); use `removeAt(0)` instead on API 34 targets.

## Custom TV Launcher

- **Conditional home alias**: In a universal APK, do not attach `CATEGORY_HOME`
  and `CATEGORY_DEFAULT` directly to `MainActivity` or phones and tablets will
  prompt to use the app as their home screen. Declare a disabled-by-default
  `<activity-alias>` (`android:enabled="false"`) targeting `MainActivity` and
  toggle it via `PackageManager.setComponentEnabledSetting` only on TV devices.
- **Single-task navigation**: Home launchers require `launchMode="singleTask"`
  (typically with `stateNotNeeded="true"`) and `onNewIntent` handling for
  `CATEGORY_HOME` to pop `NavController` back to the home destination rather
  than stacking duplicate activity instances on Home button presses.
- **No Picture-in-Picture in HOME tasks**: When a TV app acts as the Home
  launcher (`Task type=home`, `topActivityType=2`), child activities launched
  into that HOME task do not support PiP; `Activity.setPictureInPictureParams`
  throws `IllegalStateException` ("Current activity does not support
  picture-in-picture") from
  `ActivityClientController.ensureValidPictureInPictureActivityParams`.
  Defensively wrap `setPictureInPictureParams` and `enterPictureInPictureMode`
  to catch and log `IllegalStateException` and `IllegalArgumentException` in
  activities that may run in a TV HOME task or other PiP-restricted windowing
  contexts.
- **Android 11+ `<queries>` visibility**: On API 30+, declare `<queries>`
  intents for `CATEGORY_LEANBACK_LAUNCHER`, `CATEGORY_LAUNCHER`, and
  `CATEGORY_HOME` to discover installed apps and active launchers, plus
  explicit `<package>` entries for stock launcher packages (e.g.,
  `com.google.android.apps.tv.launcherx`) so disabled stock launchers remain
  visible when checking recovery options.
- **Google TV stock launcher override**: On Google TV devices (e.g., Google TV
  Streamer), `cmd package set-home-activity` alone is overridden because stock
  packages declare higher `CATEGORY_HOME` intent priorities:
  `com.google.android.apps.tv.launcherx` (`priority=2`, ~317 MB RSS across main
  and `:coreservices`) and `com.google.android.tungsten.setupwraith`
  (`priority=1`). Disable both with `adb shell pm disable-user --user 0 <pkg>`
  so `CATEGORY_HOME` and `KEYCODE_HOME` resolve to the third-party launcher.
- **Zero-launcher safety guard**: Before disabling a custom `CATEGORY_HOME`
  `<activity-alias>`, check `PackageManager` for at least one other enabled
  `CATEGORY_HOME` launcher. If stock launchers were disabled via
  `pm disable-user`, block disabling the alias until stock launchers are
  re-enabled with `adb shell pm enable <pkg>` so the TV is not left with zero
  launchers.

## TV UI & Networking

- **Network transport tracking**: Track transport type (`ETHERNET`, `WIFI`,
  `OTHER`, `NONE`) in TV network indicators instead of assuming Wi-Fi, since TV
  devices commonly use wired Ethernet.
- **Hero carousels**: When a TV hero carousel pauses auto-advance on focus,
  pair the pager indicator with D-pad-focusable Previous/Next controls so users
  can still advance slides manually. In Jetpack Compose, avoid combining
  `beyondViewportPageCount = 0` with `BoxWithConstraints` subcomposition, as it
  causes cold page composition jank during slide advances.
- **Compose tight `IconButton` bounds**: When overriding
  `LocalMinimumInteractiveComponentSize` to `Dp.Unspecified` for tight
  `IconButton` bounds on Android TV, wrap the shared button composable itself
  (not only a parent container like a top app bar) so standalone button call
  sites outside the container retain tight TV bounds.

## Google TV Debugging & Package Trimming

- **ADB over Ethernet**: Android TV devices on Ethernet may not expose Wireless
  Debugging in Settings; use standard ADB over TCP port 5555 directly (requires
  accepting the on-screen "Allow USB debugging?" prompt on first connection).
- **Safe-to-disable stock packages**: On Google TV Streamer (when only using
  media streaming apps), these unused stock packages can be disabled via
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
