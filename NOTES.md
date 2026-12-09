Torus Apps 1.2.0

- Works on Android TV and Google TV: shows in the TV's app list (TV banner), needs no touch screen, and every button, card and row has a clear ring when the remote is on it (ui/Theme.kt FocusRing + stronger focus ripple).
- On a TV the Home banner leads with the TV apps (apps made for this device come first on every device).
- Install unknown apps: falls back to the TV's Security or Settings page when a TV has no per-app screen (openInstallSettings in ui/Parts.kt).
- Built-in catalogue refreshed (179 packages) so Vidora TV and the other new apps are visible to Android.
- New TvScreensTest: home, app page, updates and settings at 1080p TV size, driven with arrow keys (57 tests).

Installs over the earlier version and keeps everything.
