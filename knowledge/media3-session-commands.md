---
topic: media3-session-commands
category: knowledge
tags: [knowledge, media3-session-commands]
updated_at: 2027-01-01T07:01:03.186574+00:00
confidence: 0.95
---

# Knowledge: Media3-Session-Commands

- Android SystemUI and lock-screen media controls enable touch scrubbing on the
notification progress bar based on whether the platform `PlaybackState` includes
`ACTION_SEEK_TO`. Omitting `ACTION_SEEK_TO` while still reporting media duration
keeps the progress bar and timestamps visible for read-only progress display,
hides the draggable thumb, and disables touch scrubbing.
- In Jetpack Media3 (`MediaSession`), stripping
`Player.COMMAND_SEEK_IN_CURRENT_MEDIA_ITEM` only for
`session.isMediaNotificationController(controller)` and external controllers
(SystemUI, lock screen, Wear OS, Android Auto) in
`MediaSession.Callback.onConnect` and dynamically via
`mediaSession.setAvailableCommands(...)` causes `MediaSessionLegacyStub` to omit
`ACTION_SEEK_TO` from platform `PlaybackState` and reject incoming `onSeekTo`
calls (even on OEM skins that forward taps), without affecting in-app
`MediaController` or direct `ExoPlayer` seeking.

- `Player.Commands.Builder()` requires Robolectric when exercised in JVM unit
tests.
