<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 207464 · **Generated:** 2026-12-23T18:36:51.411Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "E2E" workflow failing on main since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **E2E** workflow (`.github/workflows/e2e.yml`) on `main` has been failing since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/51390442755 — dark (conclusion: `failure`), 2026-12-23 17:08 UTC
- Dark since: 2026-12-23 17:08 UTC (first run of the current streak)
- Job / step: `build e2e app` → `Build E2E outputs`
- Likely cause: at unwrapBindingResult (file:///home/runner/work/orca/orca/node_modules/.pnpm/rolldown@1.5.1/node_modules/rolldown/dist/shared/error-CU4ae_tH.mjs:110:128)

<details><summary>End of the job log</summary>

```
    at async buildTargets (file:///home/runner/work/orca/orca/node_modules/.pnpm/electron-vite@6.0.0_@swc+core@1.16.22_electron@45.6.1_supports-color@7.2.0__supports-co_1da4c3f194a88ba9d8c07c5ac6338eba/node_modules/elec…
    at async CAC.<anonymous> (file:///home/runner/work/orca/orca/node_modules/.pnpm/electron-vite@6.0.0_@swc+core@1.16.22_electron@45.6.1_supports-color@7.2.0__supports-co_1da4c3f194a88ba9d8c07c5ac6338eba/node_modules/e…
Error: Electron Vite main build exited with code 1
    at ChildProcess.<anonymous> (file:///home/runner/work/orca/orca/config/scripts/development/launch/run-electron-vite-targets-in-parallel.mjs:32:16)
    at ChildProcess.emit (node:events:514:28)
    at ChildProcess._handle.onexit (node:internal/child_process:324:12)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
