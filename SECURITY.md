# Security Policy — Shizuku Auto Start

## Supported versions

Only the latest release of **Shizuku Auto Start** receives security fixes.

## Reporting a vulnerability

Please **do not** open a public issue for security problems. Instead use GitHub's
[private vulnerability reporting](../../security/advisories/new) on this repository and
include:

- a description of the issue and its impact,
- reproduction steps or a proof of concept,
- the app version (`versionName`) and Android version affected.

You can expect an acknowledgement within a few days. Please allow reasonable time for a
fix before public disclosure.

## Scope

**Shizuku Auto Start** is an offline, no-root Android utility: it requests **no `INTERNET`
or network permission**, collects no telemetry or analytics, and stores only its settings
(enable flag, watcher toggle, theme preference, and optional `START` intent auth token) in
the app's private `SharedPreferences`. Vulnerabilities in the Shizuku server or Wireless
Debugging daemon itself belong to the upstream Shizuku, Shizuku Next, thedjchi/Shizuku,
or Shizuku+ projects.

## Release APK Signing Verification

Official release APKs from `v1.6.4` onward are signed with the project's production release certificate:

- **SHA-256 fingerprint:** `56:58:D6:5E:CB:0B:C3:44:DA:9F:DF:59:94:77:25:8F:9B:1F:54:32:8B:AC:67:63:11:EF:47:D6:4B:DA:5A:7F`
- Every tagged GitHub Release also includes a `SHA256SUMS.txt` file for verifying APK integrity.
