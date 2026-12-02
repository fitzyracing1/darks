<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 150771 · **Generated:** 2026-12-02T12:54:34.382Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Sweep idle branch caches", "Hourly macOS Dev Build")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Sweep idle branch caches (`.github/workflows/ci-branch-cache-sweep.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/46883650866 — dark (conclusion: `failure`), 2026-12-02 12:41 UTC
- Dark since: 2026-12-01 01:02 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 8.42 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting superseded orcad-qualified-template-v2-github-hosted-ea799d01fcd8611a28395293110e748f90e21307-263207b8aafb6d580635218669bee8fbbf4fed4e-20261202 (42286604 B, idle 8 h)
Deleting superseded native-modules-Linux-ubuntu-20.04-X64-node-nodev24.23.0-pnpm12.18.0-6cf186776fca318f5503eef157341c9a0e30dbc9357fc0e464517755dfb870c6-e56533ed34489242b02635e4b71ae3b71e80e633317888cd93c16c5d35ad0ed3 (…
Deleting superseded node-cache-macOS-arm64-pnpm-b5f1ec0b6f73efbd3dece9c20b1c250fccc4f77b2b6602b119719784748661a3 (600846626 B, idle 15 h)
Deleting superseded native-modules-Linux-ubuntu-26.04-X64-node-nodev24.23.0-pnpm12.18.0-6cf186776fca318f5503eef157341c9a0e30dbc9357fc0e464517755dfb870c6-e56533ed34489242b02635e4b71ae3b71e80e633317888cd93c16c5d35ad0ed3 (…
Deleting superseded native-modules-Linux-ubuntu-24.04-X64-node-nodev26.14.0-pnpm12.18.0-6cf186776fca318f5503eef157341c9a0e30dbc9357fc0e464517755dfb870c6-e56533ed34489242b02635e4b71ae3b71e80e633317888cd93c16c5d35ad0ed3 (…
Removed 13 superseded main caches (2.00 GB)
Cache usage after sweep: 8.42 GB
##[error]Actions cache usage 8.42 GB exceeds the 7 GB budget
```

</details>

### Hourly macOS Dev Build (`.github/workflows/hourly-mac-build.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/46877175282 — dark (conclusion: `failure`), 2026-12-02 12:02 UTC
- Dark since: 2026-12-02 12:02 UTC (first run of the current streak)
- Job / step: `build-hourly-mac` → `Publish hourly macOS artifacts`
- Likely cause: Final attempt failed. Child_process exited with error code 1

<details><summary>End of the job log</summary>

```
    at MacPackager.packMacTargets (/Users/runner/_work/orca/orca/node_modules/.pnpm/app-builder-lib@26.15.3_dmg-builder@26.15.3_electron-builder-squirrel-windows@26.15.3_supports-color@7.2.0/node_modules/app-builder-lib…
    at MacPackager.pack (/Users/runner/_work/orca/orca/node_modules/.pnpm/app-builder-lib@26.15.3_dmg-builder@26.15.3_electron-builder-squirrel-windows@26.15.3_supports-color@7.2.0/node_modules/app-builder-lib/src/macPa…
    at Packager.doBuild (/Users/runner/_work/orca/orca/node_modules/.pnpm/app-builder-lib@26.15.3_dmg-builder@26.15.3_electron-builder-squirrel-windows@26.15.3_supports-color@7.2.0/node_modules/app-builder-lib/src/packa…
    at executeFinally (/Users/runner/_work/orca/orca/node_modules/.pnpm/builder-util@26.15.3_supports-color@7.2.0/node_modules/builder-util/src/promise.ts:12:14)
    at Packager.build (/Users/runner/_work/orca/orca/node_modules/.pnpm/app-builder-lib@26.15.3_dmg-builder@26.15.3_electron-builder-squirrel-windows@26.15.3_supports-color@7.2.0/node_modules/app-builder-lib/src/package…
    at executeFinally (/Users/runner/_work/orca/orca/node_modules/.pnpm/builder-util@26.15.3_supports-color@7.2.0/node_modules/builder-util/src/promise.ts:12:14)
    at buildWithOverlappingNotarization (file:///Users/runner/_work/orca/orca/config/scripts/desktop-distribution/macos/build-mac-notarization-overlap.mjs:50:23)
##[error]Final attempt failed. Child_process exited with error code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
