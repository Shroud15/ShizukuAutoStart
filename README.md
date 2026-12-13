# Shizuku Auto Start

**No-root Android companion app that auto-restarts and keeps Shizuku alive after every screen lock and unlock** — a lightweight autostart & watchdog helper for **Shizuku Next**, **thedjchi/Shizuku**, **Shizuku+ (Shizuku Plus)**, and compatible forks.

<p align="center">
  <img src="docs/screenshots/00-banner.png" width="100%" alt="Shizuku Auto Start — no-root Android autostart and watchdog helper that keeps Shizuku, Shizuku Next, and Shizuku+ running after screen lock and unlock" />
</p>

[![Latest Release](https://img.shields.io/github/v/release/Shroud15/ShizukuAutoStart?label=release&color=blue)](https://github.com/Shroud15/ShizukuAutoStart/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Shroud15/ShizukuAutoStart/total?color=brightgreen)](https://github.com/Shroud15/ShizukuAutoStart/releases)
[![Build](https://github.com/Shroud15/ShizukuAutoStart/actions/workflows/build.yml/badge.svg)](https://github.com/Shroud15/ShizukuAutoStart/actions/workflows/build.yml)
[![Website](https://img.shields.io/badge/website-shroud15.github.io-5B7CFF.svg)](https://shroud15.github.io/ShizukuAutoStart/)
[![Obtainium](https://img.shields.io/badge/Obtainium-Get%20App-8B5CF6.svg)](https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%7B%22id%22%3A%22com.helper.shizukuautostart%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FShroud15%2FShizukuAutoStart%22%2C%22author%22%3A%22Shroud15%22%2C%22name%22%3A%22Shizuku%20Auto%20Start%22%7D)
![Platform: Android 8.0+](https://img.shields.io/badge/platform-Android%208.0%E2%80%9316%2B-green.svg)
![No Root Required](https://img.shields.io/badge/root-not%20required-teal.svg)
![Offline: Zero Internet Permission](https://img.shields.io/badge/internet%20permission-none-informational.svg)
![Kotlin](https://img.shields.io/badge/Kotlin-1.9.22-purple.svg)
[![License: Apache-2.0](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](LICENSE)

**Shizuku Auto Start** is a free, open-source (FOSS), standalone Android utility built to fix one of the most common non-root Shizuku headaches: **Shizuku stopping or dying whenever your phone screen locks or turns off**. It requires **no root**, **no PC after initial Shizuku pairing**, and **no complex Tasker, MacroDroid, Automate, or Termux scripts**.

It does **not** modify your Shizuku app and does **not** replace Shizuku — it discovers every installed Shizuku-compatible manager at runtime and automatically asks it to restart (and optionally wakes its built-in watchdog) until the Shizuku service (`Shizuku.pingBinder()`) is running again.

Works with **[Shizuku Next](https://github.com/rushiranpise/Shizuku-Next)**, **[thedjchi/Shizuku](https://github.com/thedjchi/Shizuku)**, **[Shizuku+ (Shizuku Plus)](https://github.com/thejaustin/ShizukuPlus)**, **[Original Shizuku](https://github.com/RikkaApps/Shizuku)**, **[Sui](https://github.com/RikkaApps/Sui)** (Magisk / KernelSU module), and future or renamed forks.

> **Not affiliated with the official Shizuku project or any fork.** Shizuku is created by RikkaApps; forks such as Shizuku Next, thedjchi/Shizuku, and Shizuku+ are independent community projects. Shizuku Auto Start is a read-only companion utility.

---

## Key Features

- **Automatic Shizuku restart on unlock** — listens to both `ACTION_USER_PRESENT` (PIN/pattern/biometric lock screen) and `ACTION_SCREEN_ON` when no keyguard is active (fixes **Swipe / None lock screen** devices).
- **Persistent retry loop until alive** — retries every **10 s → 15 s → 20 s → 30 s** while unlocked until `Shizuku.pingBinder()` confirms the server is up; automatically pauses while the screen is off (no wakelock) to save battery.
- **Instant crash & binder-death recovery** — listens to `Shizuku.OnBinderDeadListener` and `SHIZUKU_CHANGED` broadcasts so if Shizuku stops while you are using your phone, recovery begins immediately.
- **Universal Shizuku fork discovery** — detects installed managers at runtime via the standard binder-request protocol (`rikka.shizuku.intent.action.REQUEST_BINDER`) and probes exported start/watchdog receivers instead of hard-coding a single package ID.
- **Built-in Watchdog / Watcher integration** — supports token-free `WATCHDOG_ON` wake-ups on every retry, a one-tap **Wake the watcher now** button, and optional **Auth token** support for token-gated `.START` intents.
- **Survives reboots & app updates** — automatically restarts its lightweight helper service on `BOOT_COMPLETED` and `MY_PACKAGE_REPLACED`.
- **Material 3 (Material You) Expressive UI** — dynamic colors on Android 12+, light/dark theme toggle, animated live status lamp, one-tap **Disable Battery Restrictions**, and an in-app **How to use** guide.
- **100% offline & privacy-first** — requests **no `INTERNET` permission**, contains no ads or analytics, and stores settings strictly in local private `SharedPreferences`.

---

## Screenshots

| Main screen (Dark — Material You) | Automation, watchdog & auth token |
|:---:|:---:|
| <img src="docs/screenshots/main.png" width="280" alt="Shizuku Auto Start main screen showing live Shizuku service status running and detected Shizuku-Next manager" /> | <img src="docs/screenshots/automation-and-token.png" width="280" alt="Shizuku Auto Start automation toggle, watchdog watcher controls, and optional Shizuku Next START auth token card" /> |
| **Light theme** | **Built-in How to use guide** |
| <img src="docs/screenshots/light-theme.png" width="280" alt="Shizuku Auto Start Material 3 Expressive light theme interface on Android" /> | <img src="docs/screenshots/how-to-use.png" width="280" alt="Shizuku Auto Start built-in How to use setup guide dialog" /> |

---

## Why Shizuku Keeps Stopping After Screen Lock or Screen Off

On many non-rooted Android devices (especially **Android 11–16** and aggressive OEM skins like **Samsung One UI**, **Xiaomi HyperOS / MIUI**, **Vivo / iQOO Funtouch OS & OriginOS**, **Oppo ColorOS**, **OnePlus OxygenOS**, and **Realme UI**), the Shizuku server (`shizuku_server`) often dies while the phone is locked or idle:

- Wireless Debugging / Wi-Fi ADB sockets and background processes are suspended or terminated during screen-off and **Doze mode**.
- Built-in fork watchdogs (such as in **Shizuku Next** or **thedjchi/Shizuku**) can give up after a limited number of failed restarts, leaving Shizuku stopped until you manually open the app and tap **Start**.
- On devices with **Swipe** or **None** lock screens (no secure keyguard), Android may never emit `ACTION_USER_PRESENT`, so unlock-based triggers never run at all.

**Result:** After locking and unlocking your phone, apps relying on Shizuku report *"Shizuku is not running"* until you manually restart the manager.

---

## How Shizuku Auto Start Keeps Shizuku Running

Shizuku Auto Start runs a low-priority foreground service (`specialUse`, ongoing notification, **no wakelock**) that monitors device unlock and Shizuku binder health:

1. **Unlock detection:** Watches `ACTION_USER_PRESENT` (normal secure unlock) and `ACTION_SCREEN_ON` when no keyguard is active (Swipe/None lock screens).
2. **Continuous backoff recovery:** Whenever you unlock — or whenever the Shizuku binder dies while unlocked — it asks every detected manager to start and retries **every 10 s → 15 s → 20 s → 30 s, indefinitely**, until `Shizuku.pingBinder()` responds.
3. **Battery-friendly pause:** Immediately pauses retries on `ACTION_SCREEN_OFF` and resumes on the next unlock.
4. **Auto-resume after reboot:** `BootReceiver` restarts the helper service automatically after device boot (`BOOT_COMPLETED`) and app updates (`MY_PACKAGE_REPLACED`).

The interface uses **Material 3 (Material You) Expressive** design: large tonal cards, spring-driven entrance and button press animations, a morphing running/stopped status card, an animated retry indicator, a compact lit green/red status lamp (tap to view live state), light/dark theme switching, and a **Disable Battery Restrictions** button that automatically hides once battery exemption is granted.

---

## Watchdog & Watcher Options

Shizuku forks such as **Shizuku Next** ship their own internal watchdog. Some users want Shizuku Auto Start to wake that watchdog alongside its own restart attempts, while others prefer Shizuku Auto Start to handle restarts directly. Both modes are supported:

- **Also wake Shizuku's watchdog on each retry (no token needed)** — when enabled, each retry sends the manager's token-free `WATCHDOG_ON` broadcast so the fork's own watchdog also probes and revives the server. When disabled, Shizuku Auto Start still sends restart signals and keeps retrying without poking the fork's watchdog.
- **Wake the watcher now** — immediately triggers a single watchdog wake-up broadcast on demand.

The **Watcher** section is displayed dynamically only when an installed Shizuku manager exports a watchdog receiver.

---

## Supported Shizuku Managers & Forks

Managers are discovered dynamically through Android's `PackageManager` by querying apps that implement the standard Shizuku binder-request protocol (`rikka.shizuku.intent.action.REQUEST_BINDER`), plus known package IDs. Each detected manager is then probed for the start and watchdog broadcast receivers it actually exports.

| Shizuku Manager / Fork | Automatic Restart After Unlock | How It Works |
|---|---|---|
| **[Shizuku Next](https://github.com/rushiranpise/Shizuku-Next)** & **[thedjchi/Shizuku](https://github.com/thedjchi/Shizuku)** forks (`<package>.START`, `WATCHDOG_ON`) | **Yes (Full auto-restart)** | Uses token-free `WATCHDOG_ON` out of the box; also triggers `<package>.START` when an auth token is saved |
| **[Shizuku+ (Shizuku Plus)](https://github.com/thejaustin/ShizukuPlus)** (`af.shizuku.plus.api`) & Compat Hub | **Yes (When exported)** | Triggers any exported start/watchdog action; otherwise uses its built-in watchdog + standard binder request |
| **[Original Shizuku](https://github.com/RikkaApps/Shizuku)** (`moe.shizuku.privileged.api`) | **Manual tap required** | **Not possible silently for any third-party app.** Original Shizuku has no exported start broadcast and only starts on boot or from its own UI. Shizuku Auto Start still sends the standard binder request, keeps monitoring, and posts a one-tap *Open the Shizuku app* notification |
| **[Sui](https://github.com/RikkaApps/Sui)** (Magisk / KernelSU module) | **Not needed (Auto-detected)** | Sui provides the Shizuku binder directly at the system level; Shizuku Auto Start detects it as running |
| **Any future or renamed Shizuku fork** | **Yes** | Automatically discovered on the next unlock if it implements `REQUEST_BINDER` or standard `<package>.START` / `WATCHDOG_ON` / `AUTO_START` receivers |

Switching between forks (for example from Original Shizuku to Shizuku Next or Shizuku+) requires no reconfiguration — the helper re-scans on the next unlock.

---

## How It Asks Shizuku to Start (No App Modification)

Shizuku Auto Start never patches or hooks your Shizuku manager; it strictly invokes exported automation entry points:

| Signal / Broadcast | Auth Token Required? | When Sent |
|---|---|---|
| `rikka.shizuku.intent.action.REQUEST_BINDER` | No | Always, to every detected Shizuku manager |
| Discovered watchdog / auto-start actions (e.g. `<package>.WATCHDOG_ON`, `AUTO_START`) | No | On every retry (when the Watcher option is enabled for watchdog actions) |
| Discovered `<package>.START` | Yes (when gated by the fork) | Only when an auth token is saved, preventing spurious *"authentication failed"* notifications |

> **Auth token tip:** The token field is optional and only required if your fork gates its bare `START` intent behind a token (for example, **Shizuku Next → Automation / Intents**). Leave it blank otherwise.

---

## Requirements & Installation

### Requirements
- **Android 8.0 (API 26) or newer** (tested up to Android 16 / SDK 36).
- Any **Shizuku-compatible manager** (recommended: **Shizuku Next**, **thedjchi/Shizuku**, or **Shizuku+** for full hands-free auto-restart) or the **Sui** module.
- **Notification permission** on Android 13+ (for the ongoing foreground service notification).
- **Battery optimization exemption** via the in-app **Disable Battery Restrictions** button.

### Download & Install APK

1. Download the latest production-signed release APK (`ShizukuAutoStart-v1.6.4-release.apk`) from **[GitHub Releases](https://github.com/Shroud15/ShizukuAutoStart/releases/latest)** — or add it with one tap in **[Obtainium](https://apps.obtainium.imranr.dev/redirect?r=obtainium%3A%2F%2Fapp%2F%7B%22id%22%3A%22com.helper.shizukuautostart%22%2C%22url%22%3A%22https%3A%2F%2Fgithub.com%2FShroud15%2FShizukuAutoStart%22%2C%22author%22%3A%22Shroud15%22%2C%22name%22%3A%22Shizuku%20Auto%20Start%22%7D)** for automatic updates.
2. Install the APK directly on your device, or via ADB:

```bash
adb install -r ShizukuAutoStart-v1.6.4-release.apk
```

> **Release signing (`v1.6.4+`):** Official release APKs are signed with the project's production release certificate (`SHA-256: 56:58:D6:5E:CB:0B:C3:44:DA:9F:DF:59:94:77:25:8F:9B:1F:54:32:8B:AC:67:63:11:EF:47:D6:4B:DA:5A:7F`) and shipped with `SHA256SUMS.txt`. If upgrading from the older debug-signed `v1.6.3`, uninstall `v1.6.3` once before installing `v1.6.4`.

### Quick Setup

1. Open **Shizuku Auto Start**.
2. Keep **Auto restart after unlock** enabled.
3. Confirm your installed manager appears under **Detected Shizuku apps**.
4. *(Optional)* If using **Shizuku Next** with token-protected `START` intents, copy the token from **Shizuku Next → Intents**, paste it into **Auth token**, and tap **Save token**.
5. Tap **Disable Battery Restrictions** once and allow it so Android's battery manager doesn't kill the helper service. The button disappears automatically once granted.

---

## OEM Tips, Troubleshooting & FAQ

### Recommended OEM Battery Settings (Samsung, Xiaomi, Vivo, Oppo/OnePlus)
To prevent Android OEM task killers from stopping either **Shizuku Auto Start** or your Shizuku manager in the background:

- **Samsung (One UI):** Set Battery usage to **Unrestricted** for both Shizuku Auto Start and your Shizuku manager, add them to **Never sleeping apps**, and optionally lock your Shizuku app in Recents (*Keep open*).
- **Xiaomi / Redmi / POCO (HyperOS / MIUI):** Set Battery saver to **No restrictions**, enable **Autostart** in App Info, and lock the app in Recents.
- **Vivo / iQOO (Funtouch OS / OriginOS):** Tap **Disable Battery Restrictions** in the app and allow **High background power usage** / **Autostart**.
- **Oppo / OnePlus / Realme (ColorOS / OxygenOS / Realme UI):** Enable **Allow background activity** and **Allow auto-launch** in App Info.

### Frequently Asked Questions

- **Does Shizuku Auto Start work without root or a PC?**
  Yes. It is a 100% rootless Android app designed specifically for Wireless Debugging / Wi-Fi ADB Shizuku setups. You only need to pair your Shizuku manager once as usual.
- **Can this replace Tasker, MacroDroid, Automate, or Termux scripts for restarting Shizuku?**
  Yes. Instead of maintaining custom intent macros, shell scripts, or polling loops, Shizuku Auto Start handles unlock detection, binder-death listening, watchdog triggers, and backoff retries natively with minimal battery use.
- **Why doesn't Original Shizuku (RikkaApps) restart automatically without tapping?**
  Upstream Original Shizuku does not export an automation `START` or `WATCHDOG_ON` receiver, so no third-party app can silently start it without root. Shizuku Auto Start still monitors it and shows a one-tap notification to open Shizuku. For fully automatic hands-free restarts, use a compatible fork such as **Shizuku Next** or **Shizuku+**.
- **Nothing happens after I unlock my phone (Swipe or None lock screen).**
  Some launchers and non-secure lock screens never broadcast `ACTION_USER_PRESENT`; Shizuku Auto Start also listens to `ACTION_SCREEN_ON` when unlocked. Check the ongoing notification — it shows the live state and countdown to the next retry.
- **Retries stop after the phone sits idle.**
  Your OEM battery manager killed the background service. Tap **Disable Battery Restrictions** inside the app and check the OEM settings above.
- **Shizuku still doesn't come back on Shizuku Next.**
  Check if Shizuku Next requires an auth token on its **Intents** screen, paste it into the **Auth token** card, and make sure your device's Wireless Debugging / TCP mode configuration in Shizuku Next can start cleanly.
- **I don't see the status notification.**
  Grant the **Notifications** permission to Shizuku Auto Start in Android App Info (required on Android 13+).

---

## Build from Source

The project uses **AGP 8.11.0**, **Kotlin 1.9.22**, `compileSdk 36`, `targetSdk 34`, `minSdk 26`, and **Java 17**.

```bash
./gradlew testDebugUnitTest  # Run unit tests (action classifier & signal selection)
./gradlew assembleDebug      # app/build/outputs/apk/debug/app-debug.apk
./gradlew assembleRelease    # app/build/outputs/apk/release/app-release.apk
```

`assembleRelease` always produces an installable APK: it signs with a private release keystore when `RELEASE_STORE_FILE`, `RELEASE_STORE_PASSWORD`, `RELEASE_KEY_ALIAS`, and `RELEASE_KEY_PASSWORD` Gradle properties are set (for example in `~/.gradle/gradle.properties` or GitHub Actions secrets), and falls back to the debug keystore otherwise. Never commit a private keystore to the repository.

On Termux or on-device Android toolchains without the wrapper, an installed `gradle` (8.14+) works identically. The [GitHub Actions CI workflow](.github/workflows/build.yml) runs unit tests and builds both APKs on every push and pull request to `main`, signs production release APKs when signing secrets are configured, and attaches `ShizukuAutoStart-v<version>-release.apk`, `ShizukuAutoStart-v<version>-debug.apk`, and `ShizukuAutoStart-v<version>-SHA256SUMS.txt` to releases on `v*` tags.

---

## Project Structure

```text
app/
  src/main/AndroidManifest.xml
  src/main/java/com/helper/shizukuautostart/
    App.kt                Applies saved light/dark theme and Material You dynamic colors
    MainActivity.kt       Material 3 Expressive UI, live binder status, watcher & token controls
    RestartService.kt     Foreground service: unlock & binder-death listeners + retry loop
    ShizukuManagers.kt    Runtime discovery of Shizuku managers and exported start/watchdog actions
    StatusButtonView.kt   Compact lit green/red status lamp custom view
    BootReceiver.kt       Restarts the helper service after reboot or app update
  src/main/res/layout/    activity_main.xml (Material 3 Expressive layout)
  src/main/res/values*/   Localized strings and day/night Material 3 themes
  src/main/res/drawable/  Adaptive launcher icon and vector icons
  src/test/java/...       Unit tests for Shizuku fork action discovery and token gating
.github/
  ISSUE_TEMPLATE/         Bug report and feature request templates
  workflows/build.yml     CI workflow: unit tests + signed debug/release APKs & SHA-256 checksums
  workflows/pages.yml     GitHub Pages workflow for the project landing site
fastlane/                 Fastlane metadata (descriptions, changelogs, icon, featureGraphic, screenshots)
site/                     Static GitHub Pages landing site (SEO, Open Graph, JSON-LD, sitemap)
docs/screenshots/         README hero banner and real-device screenshots
```

---

## Privacy & Security

Shizuku Auto Start is completely local and offline:
- **Zero `INTERNET` permission** in `AndroidManifest.xml`
- **No analytics, no tracking, no ads**
- **No encrypted Google Play dependency metadata** (`dependenciesInfo` disabled in `app/build.gradle`)
- All configuration (enabled switch, watcher preference, optional auth token, theme choice) stays strictly in the app's private `SharedPreferences`.

For signing certificate verification and vulnerability reporting, see [SECURITY.md](SECURITY.md).

---

## Community, Contributing & Changelog

- Share your OEM compatibility experience or ask setup questions in **[GitHub Discussions](https://github.com/Shroud15/ShizukuAutoStart/discussions)**.
- Visit the project landing page at **[shroud15.github.io/ShizukuAutoStart](https://shroud15.github.io/ShizukuAutoStart/)**.
- See [CHANGELOG.md](CHANGELOG.md) for the full version history.
- See [CONTRIBUTING.md](CONTRIBUTING.md) before opening a pull request.

## License

Licensed under the **Apache License 2.0** — see [LICENSE](LICENSE) for the full text.
