<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 151334 · **Generated:** 2026-12-02T18:51:00.767Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Sweep idle branch caches", "Hourly macOS Dev Build", "E2E")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Sweep idle branch caches (`.github/workflows/ci-branch-cache-sweep.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/46915851685 — dark (conclusion: `failure`), 2026-12-02 15:32 UTC
- Dark since: 2026-12-01 01:02 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.42 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting superseded orcad-windows-prebuild-v2-win32-arm64-5c26ce0ac707ab97a7c1171d6ba95c5cdbb6555d64fc320294cbcac7169c7881 (1246473 B, idle 6 h)
Deleting superseded node-cache-Windows-x64-pnpm-2cdfc52c55b4a4ecaf9cfa247700ba2043929c8fb927737700bddf117c19ed55 (456148929 B, idle 6 h)
Deleting superseded node-cache-Windows-x64-pnpm-539bebcce0306fca84b6a7c6bf0d3340fc7984041d96eaa4a746faa919785dc6 (455057327 B, idle 7 h)
Deleting superseded orcad-qualified-template-v2-github-hosted-0062d722ec54951de56167012a2dd7216223ed0b-f51b0ffce2f177ad9e9f6316216e2e982c183211-20261202 (42158988 B, idle 6 h)
Deleting superseded orcad-qualified-template-v2-github-hosted-0062d722ec54951de56167012a2dd7216223ed0b-3b65b7ee0941619cac61a7b6437f6d168e842677-20261202 (42303705 B, idle 8 h)
Removed 8 superseded main caches (1.01 GB)
Cache usage after sweep: 7.42 GB
##[error]Actions cache usage 7.42 GB exceeds the 7 GB budget
```

</details>

### Hourly macOS Dev Build (`.github/workflows/hourly-mac-build.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/46935425902 — dark (conclusion: `failure`), 2026-12-02 18:02 UTC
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

### E2E (`.github/workflows/e2e.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/46932400226 — dark (conclusion: `failure`), 2026-12-02 17:13 UTC
- Dark since: 2026-12-02 17:13 UTC (first run of the current streak)
- Job / step: `e2e` → `Run E2E tests`
- Likely cause: 4 failed

<details><summary>End of the job log</summary>

```
    [electron-headless] › tests/e2e/golden-journeys/golden-fresh-profile-terminal.spec.ts:225:9 › control › fresh profile opens a live Home terminal @golden
    [electron-headless] › tests/e2e/golden-journeys/golden-fresh-profile-terminal.spec.ts:225:9 › treatment › fresh profile opens a live Home terminal @golden
    [electron-headless] › tests/e2e/golden-journeys/golden-shell-after-agent-exit.spec.ts:30:5 › opens a clean live shell after an agent exits
    [electron-headless] › tests/e2e/workspaces/sidebar/card-title-rename.spec.ts:28:5 › double-click renames the active new-style card
  4 skipped
  45 passed (24.5m)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
