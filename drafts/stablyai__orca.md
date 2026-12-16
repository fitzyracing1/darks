<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 186906 · **Generated:** 2026-12-16T06:40:59.346Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Hourly macOS Dev Build", "Computer-use e2e")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Hourly macOS Dev Build (`.github/workflows/hourly-mac-build.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/49731249238 — dark (conclusion: `failure`), 2026-12-16 06:01 UTC
- Dark since: 2026-12-16 06:01 UTC (first run of the current streak)
- Job / step: `release-javascript / bundle` → `Build and archive release JavaScript`
- Likely cause: [ELIFECYCLE] Command failed with exit code 1.

<details><summary>End of the job log</summary>

```
[production-test-seams] out/main: clean (167 JS file(s), 67 symbols checked)
Error: Electron Vite renderer build exited with code 1
    at ChildProcess.<anonymous> (file:///home/runner/work/orca/orca/config/scripts/development/launch/run-electron-vite-targets-in-parallel.mjs:32:16)
    at ChildProcess.emit (node:events:514:28)
    at ChildProcess._handle.onexit (node:internal/child_process:324:12)
[ELIFECYCLE] Command failed with exit code 1.
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

### Computer-use e2e (`.github/workflows/computer-e2e.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/49732578044 — dark (conclusion: `failure`), 2026-12-16 06:10 UTC
- Dark since: 2026-12-16 06:10 UTC (first run of the current streak)
- Job / step: `linux` → `Run pnpm run build:electron-vite:parallel`
- Likely cause: [ELIFECYCLE] Command failed with exit code 1.

<details><summary>End of the job log</summary>

```
✓ built in 21.53s
[production-test-seams] out/main: clean (167 JS file(s), 67 symbols checked)
Error: Electron Vite renderer build exited with code 1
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
