<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 166446 · **Generated:** 2026-12-09T00:54:53.033Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Sweep idle branch caches", "Hourly macOS Dev Build")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Sweep idle branch caches (`.github/workflows/ci-branch-cache-sweep.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/48198638154 — dark (conclusion: `failure`), 2026-12-09 00:43 UTC
- Dark since: 2026-12-06 12:30 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 8.69 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #61211 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-b85b06ac0d2919a51d27700de0dc39dece36cd641462c7013d4377d6defd6081-0d716e94e742a68ca9c84c656a5f48306fc125abeeefc14ad11503db19…
Deleting closed PR #61156 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-b85b06ac0d2919a51d27700de0dc39dece36cd641462c7013d4377d6defd6081-0d716e94e742a68ca9c84c656a5f48306fc125abeeefc14ad11503db19…
Deleting closed PR #60974 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-b85b06ac0d2919a51d27700de0dc39dece36cd641462c7013d4377d6defd6081-0d716e94e742a68ca9c84c656a5f48306fc125abeeefc14ad11503db19…
Deleting closed PR #61177 pnpm-lockfile-verified-Linux-x64-e00af20c2e67b87d8a5ff796a5fd326aae3df2e746c8595cd40c8d2a3fef432c (619 B)
Deleting closed PR #60920 pnpm-lockfile-verified-Linux-x64-eff34361ad3420620eaf28fe1142cfb462c7f9f472f8fdfb94de53f7d2c57e0e (802 B)
Removed 27 closed PR caches (0.00 GB)
Cache usage after sweep: 8.69 GB
##[error]Actions cache usage 8.69 GB exceeds the 7 GB budget
```

</details>

### Hourly macOS Dev Build (`.github/workflows/hourly-mac-build.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/48192284071 — dark (conclusion: `failure`), 2026-12-09 00:02 UTC
- Dark since: 2026-12-08 23:01 UTC (first run of the current streak)
- Job / step: `release-javascript / bundle` → `Build and archive release JavaScript`
- Likely cause: at unwrapBindingResult (file:///home/runner/work/orca/orca/node_modules/.pnpm/rolldown@1.3.4/node_modules/rolldown/dist/shared/error-z4CTM_u3.mjs:78:128)

<details><summary>End of the job log</summary>

```
    at async CAC.<anonymous> (file:///home/runner/work/orca/orca/node_modules/.pnpm/electron-vite@6.0.0_@swc+core@1.16.22_electron@45.6.1_supports-color@7.2.0__supports-co_86f6c803ec92d185cd1767f49ee71564/node_modules/e…
Error: Electron Vite main build exited with code 1
    at ChildProcess.<anonymous> (file:///home/runner/work/orca/orca/config/scripts/development/launch/run-electron-vite-targets-in-parallel.mjs:32:16)
    at ChildProcess.emit (node:events:514:28)
    at ChildProcess._handle.onexit (node:internal/child_process:324:12)
[ELIFECYCLE] Command failed with exit code 1.
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
