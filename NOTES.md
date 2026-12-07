Torus Apps 1.1.8.

- Fix: "<App> is installed" kept appearing at the bottom of the screen every time Torus Apps opened, for updates that went on long ago. The same leftovers could also raise "updated" notifications when the daily check ran.
- Cause: an update that needed a tap, and was then installed another way, left Android's unanswered install open. Torus Apps picked it up again on every start and announced it as if it had just finished.
- Torus Apps now clears these leftovers quietly when it starts and after every update, and never announces an install it picked up from before it was opened.

Installs over 1.1.7 and keeps all your settings.
