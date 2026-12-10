Torus Apps 1.3.0: Send to TV.

- Send to TV: on a phone or tablet, every app made for Android TV has a Send to TV button. Torus Apps finds TVs running Torus Apps on the same Wi-Fi and sends the app to the one you pick. The TV asks, you press Install with the remote, and it downloads from torusapps.com and is checked like any other install.
- Apps made mainly for the TV (Vidora TV, Swarm TV, Torus TV Browser) have Send to TV as their main button on a phone, with Download APK and "Install on this phone instead" under it. Other apps that also run on TV keep Install, with Send to TV and Download APK under it.
- Download APK saves the app file, checked against its fingerprint, to put on a TV with a USB stick or another app. Apps with a notice about the law ask for the same tick-box first, for sending and for downloading.
- No TV found? The Send to TV sheet shows the short codes: on the TV, type torusapps.com/<number> into the free Downloader app or any browser (torusapps.com/1 is Torus Apps itself, torusapps.com/tv lists every TV app).
- On a TV: Torus Apps listens for phones on the home Wi-Fi (Settings > Send to TV > Receive apps from your phone, on by default, TVs only). It only accepts apps in its own signed catalogue, only from devices on the home network, at most one request a second per device, and always asks on screen before installing. The remote starts on Install.
- Every Send to TV request, sent and received, is listed in Settings > What this app sends, marked Home Wi-Fi, not the internet. Nothing goes through the internet or torusapps.com.
- Code: core/TvLink.kt (finding TVs with DNS-SD _torusapps._tcp, the one-line JSON request over TCP, the TV's listener TvLinkService and TvBootReceiver), ui/SendToTv.kt (Send to TV sheet, Download APK, law tick-box, the TV's question). Catalogue fields tvcode and tvfirst (core/Catalogue.kt). New permissions, all low risk: FOREGROUND_SERVICE, FOREGROUND_SERVICE_SPECIAL_USE, USE_FULL_SCREEN_INTENT.
- Built-in catalogue refreshed (190 packages). New tests: send_to_tv_requests_are_checked, app_send_to_tv, app_send_to_tv_also, send_to_tv_sheet, send_to_tv_law, tv_ask (63 tests in all; Robolectric runs offline with -Drobolectric.offline=true -Drobolectric.dependency.dir=<folder holding android-all-instrumented-15-robolectric-13954326-i7.jar>).

Installs over the earlier version and keeps everything.
