<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 154988 · **Generated:** 2026-12-04T06:48:52.586Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Sweep idle branch caches", "Hourly macOS Dev Build")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Sweep idle branch caches (`.github/workflows/ci-branch-cache-sweep.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/47282563028 — dark (conclusion: `failure`), 2026-12-04 06:35 UTC
- Dark since: 2026-12-03 21:30 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.70 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting superseded native-modules-macOS-macos15-ARM64-node-nodev24.23.0-pnpm12.18.0-54f797a5d25a978016ccc26abb370671744a967f79c4c5387e542149909179d2-9840ffb6edff0f510fced658ed1e6c646c70836ab9ae1abe01df97630378ffad (295…
Deleting superseded native-modules-macOS-macos15-ARM64-node-nodev24.23.0-pnpm12.18.0-54f797a5d25a978016ccc26abb370671744a967f79c4c5387e542149909179d2-450ab663e4795f94416b6d6608b53f574f0a1a97e15c57054646179b57bea700 (294…
Deleting superseded native-modules-macOS-macos15-ARM64-electron-nodev24.23.0-pnpm12.18.0-54f797a5d25a978016ccc26abb370671744a967f79c4c5387e542149909179d2-450ab663e4795f94416b6d6608b53f574f0a1a97e15c57054646179b57bea700 …
Deleting superseded native-modules-Windows-win25-vs2026-X64-electron-nodev24.23.0-pnpm12.18.0-97241aeb9d7a7908dd055a52fc79ba9c2b5b673e797ff1fa0e1dc04022441090-450ab663e4795f94416b6d6608b53f574f0a1a97e15c57054646179b57be…
Deleting superseded native-modules-Linux-ubuntu-22.04-X64-electron-nodev24.23.0-pnpm12.18.0-54f797a5d25a978016ccc26abb370671744a967f79c4c5387e542149909179d2-450ab663e4795f94416b6d6608b53f574f0a1a97e15c57054646179b57bea7…
Removed 34 superseded main caches (2.92 GB)
Cache usage after sweep: 7.70 GB
##[error]Actions cache usage 7.70 GB exceeds the 7 GB budget
```

</details>

### Hourly macOS Dev Build (`.github/workflows/hourly-mac-build.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/47278197440 — dark (conclusion: `failure`), 2026-12-04 06:01 UTC
- Dark since: 2026-12-04 06:01 UTC (first run of the current streak)
- Job / step: `release-javascript / bundle` → `Build and archive release JavaScript`
- Likely cause: [ELIFECYCLE] Command failed with exit code 1.

<details><summary>End of the job log</summary>

```
Projected web client manifest: 2150 files, 81.7 MiB
$ node config/scripts/build/mobile-web-app/build-mobile-web-app-bundle.mjs && node config/scripts/build/mobile-web-app/verify-mobile-web-app-bundle.mjs
[build-mobile-web-app-bundle] OK — 20 route(s), 87 chunk(s), 1420306 bytes before the first route, 213 asset(s), 18641118 bytes, buildId 485e553f6a0bc52e7073c048210de6d38cde8703511482861e1cc0a1e85b6c98 -> /home/runner/w…
[verify-packaged-mobile-web-bundle] OK — buildId 485e553f6a0bc52e7073c048210de6d38cde8703511482861e1cc0a1e85b6c98, 213 asset(s), 18641118 bytes
[verify-mobile-web-app-bundle] bundle excluding the approved fonts, locale catalogs and on-demand files is 12960903 bytes, over the Phase C eager budget of 12959744
[ELIFECYCLE] Command failed with exit code 1.
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
