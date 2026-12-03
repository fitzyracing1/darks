<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 151677 · **Generated:** 2026-12-03T01:11:12.118Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Sweep idle branch caches", "Hourly macOS Dev Build")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Sweep idle branch caches (`.github/workflows/ci-branch-cache-sweep.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/47007906141 — dark (conclusion: `failure`), 2026-12-03 01:00 UTC
- Dark since: 2026-12-01 01:02 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.20 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting superseded node-cache-Windows-x64-pnpm-41e326342cd473d23885208e93de39932297178436c6a6e397356d4e3d858366 (456413426 B, idle 14 h)
Deleting superseded native-modules-Windows-win11-vs2026-arm64-ARM64-node-nodev24.22.3-pnpm12.18.0-8c72e39381f85fc98f2dc6c0651c63a8f2f2efccbbed43db57c2a0bcb18b57b0-e56533ed34489242b02635e4b71ae3b71e80e633317888cd93c16c5d…
Deleting superseded native-modules-Windows-win22-X64-node-nodev24.22.3-pnpm12.18.0-8c72e39381f85fc98f2dc6c0651c63a8f2f2efccbbed43db57c2a0bcb18b57b0-e56533ed34489242b02635e4b71ae3b71e80e633317888cd93c16c5d35ad0ed3 (16794…
Deleting superseded native-modules-Linux-ubuntu-24.04-X64-node-nodev24.22.3-pnpm12.18.0-457c8cc509410821177e14f9d545ae53c2269a7f1086e9321fd7adb560f5fd2c-a6af4b57e2fd22b20418175a583ea7c58fc3209da7567ef1d731c675ee639e6a (…
Deleting superseded native-modules-macOS-macos15-ARM64-node-nodev24.23.0-pnpm12.18.0-457c8cc509410821177e14f9d545ae53c2269a7f1086e9321fd7adb560f5fd2c-a6af4b57e2fd22b20418175a583ea7c58fc3209da7567ef1d731c675ee639e6a (294…
Removed 5 superseded main caches (0.49 GB)
Cache usage after sweep: 7.20 GB
##[error]Actions cache usage 7.20 GB exceeds the 7 GB budget
```

</details>

### Hourly macOS Dev Build (`.github/workflows/hourly-mac-build.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/47000050348 — dark (conclusion: `failure`), 2026-12-03 00:03 UTC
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
