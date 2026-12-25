<!-- dark-draft: rocketride-org/rocketride-server -->
<!-- draft-state: ready -->
# Upstream issue draft: rocketride-org/rocketride-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rocketride-org/rocketride-server/issues/new
- **Stars:** 19803 · **Generated:** 2026-12-25T00:48:58.062Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on develop since 2026-12-24
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `develop` has been failing since 2026-12-24. Here is what I saw, in case it's useful:

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/51661685185 — dark (conclusion: `failure`), 2026-12-24 20:28 UTC
- Dark since: 2026-12-24 20:14 UTC (first run of the current streak)
- Job / step: `Build / Windows Server 2022` → `Build everything (compiles the engine when none was cached)`
- Likely cause: Error: Download failed: HTTP 403

<details><summary>End of the job log</summary>

```
    at process.processTicksAndRejections (node:internal/process/task_queues:104:5)
    at async downloadFile (D:\a\rocketride-server\rocketride-server\scripts\lib\download.js:98:2)
    at async D:\a\rocketride-server\rocketride-server\packages\java\scripts\tasks.js:204:25
    at async withLock (D:\a\rocketride-server\rocketride-server\scripts\lib\state.js:112:10)
    at async Object.run (D:\a\rocketride-server\rocketride-server\packages\java\scripts\tasks.js:203:4)
    at async Task.task [as taskFn] (D:\a\rocketride-server\rocketride-server\scripts\lib\action-runner.js:156:20)
    at async Task.run (D:\a\rocketride-server\rocketride-server\node_modules\.pnpm\listr2@9.0.5\node_modules\listr2\dist\index.cjs:1936:5)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rocketride-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
