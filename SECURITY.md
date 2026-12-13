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
