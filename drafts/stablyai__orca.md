<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 176316 · **Generated:** 2026-12-12T06:49:45.236Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI runner demand", "Computer-use e2e")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI runner demand (`.github/workflows/ci-runner-demand.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/48931445222 — dark (conclusion: `failure`), 2026-12-12 04:34 UTC
- Dark since: 2026-12-12 04:34 UTC (first run of the current streak)
- Job / step: `report` → `Measure the previous complete 24 hours`
- Likely cause: Error: Actions API: 403

<details><summary>End of the job log</summary>

```
Error: Actions API: 403
    at api (file:///home/runner/work/orca/orca/config/scripts/ci/runner-capacity/ci-runner-demand.mjs:23:13)
    at process.processTicksAndRejections (node:internal/process/task_queues:104:5)
    at async collectRuns (file:///home/runner/work/orca/orca/config/scripts/ci/runner-capacity/ci-runner-demand.mjs:33:17)
    at async collectRunnerDemand (file:///home/runner/work/orca/orca/config/scripts/ci/runner-capacity/ci-runner-demand.mjs:61:19)
    at async file:///home/runner/work/orca/orca/config/scripts/ci/runner-capacity/ci-runner-demand.mjs:113:20
Node.js v24.23.0
##[error]Process completed with exit code 1.
```

</details>

### Computer-use e2e (`.github/workflows/computer-e2e.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/48940366285 — dark (conclusion: `failure`), 2026-12-12 06:13 UTC
- Dark since: 2026-12-12 06:13 UTC (first run of the current streak)
- Job / step: `windows` → `Run pnpm test:e2e:computer --reporter=verbose tests/e2e/desktop/computer-use/computer-windows.e2e.ts tests/e2e/desktop/computer-use/computer-windows-background.e2e.ts`
- Likely cause: Tests  1 failed | 13 passed (14)

<details><summary>End of the job log</summary>

```
       |                                                    ^
   Start at  06:15:20
    171|       const state = parseJsonOutput<{ result: ComputerSnapshotResult }…
    172|         (await runOrcaCli(['computer', 'get-app-state', '--app', app, …
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯
   Duration  184.22s (tests 100%)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
