# Contributing to Shizuku Auto Start

Thanks for wanting to improve **Shizuku Auto Start** — the open-source, no-root Android autostart and watchdog helper for Shizuku-compatible managers.

1. Fork the repository and create a branch from `main`.
2. Keep changes focused: this app intentionally does one job well — keeping Shizuku-compatible managers (**Shizuku Next**, **thedjchi/Shizuku**, **Shizuku+**, and other forks) alive and auto-restarting after screen lock/unlock on Android without root.
3. Run unit tests and verify the Android build before opening a pull request:
   ```bash
   ./gradlew testDebugUnitTest assembleDebug
   ```
4. Describe what you changed and, if it is behaviour-related, include how you tested it (phone model & OEM ROM such as Samsung One UI, Xiaomi HyperOS/MIUI, Vivo/iQOO Funtouch OS, Pixel; Android version; Shizuku manager and version).

Please do **not** add `INTERNET`/network permissions, analytics, ads, root-only hacks, or modifications to any Shizuku manager app itself — Shizuku Auto Start must remain an offline, read-only companion utility that strictly invokes exported public automation and watchdog entry points.

By contributing you agree that your changes are licensed under the project's
Apache License 2.0 (see [LICENSE](LICENSE)).
