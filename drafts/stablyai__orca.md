<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 182556 · **Generated:** 2026-12-14T18:42:08.876Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("E2E", "Hourly macOS Dev Build")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### E2E (`.github/workflows/e2e.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/49344651066 — dark (conclusion: `failure`), 2026-12-14 17:12 UTC
- Dark since: 2026-12-14 17:12 UTC (first run of the current streak)
- Job / step: `e2e` → `Run E2E tests`
- Likely cause: 1 failed

<details><summary>End of the job log</summary>

```
  Slow test file: [electron-headless] › tests/e2e/layout/window-tabs/pane-actions-quick-command-focus.spec.ts (7.4m)
  Consider running tests from slow files in parallel. See: https://playwright.dev/docs/test-parallel
  1 failed
    [electron-headless] › tests/e2e/remote/paired-runtime/terminal-replaced-typing.spec.ts:124:5 › typing reaches the new shell after a paired desktop reopens on a replaced server terminal
  4 skipped
  55 passed (28.2m)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

### Hourly macOS Dev Build (`.github/workflows/hourly-mac-build.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/49355146694 — dark (conclusion: `failure`), 2026-12-14 18:02 UTC
- Dark since: 2026-12-14 18:02 UTC (first run of the current streak)
- Job / step: `release-javascript / bundle` → `Build and archive release JavaScript`
- Likely cause: at unwrapBindingResult (file:///home/runner/work/orca/orca/node_modules/.pnpm/rolldown@1.4.0/node_modules/rolldown/dist/shared/error-DOmpHbYe.mjs:78:128)

<details><summary>End of the job log</summary>

```
    at async CAC.<anonymous> (file:///home/runner/work/orca/orca/node_modules/.pnpm/electron-vite@6.0.0_@swc+core@1.16.22_electron@45.6.1_supports-color@7.2.0__supports-co_acf2ec897f33a81365363eaeceaff10f/node_modules/e…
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
