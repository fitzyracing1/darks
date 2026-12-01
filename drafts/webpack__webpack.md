<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66022 · **Generated:** 2026-12-01T12:54:35.103Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Github Actions", "Fuzz")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Github Actions (`.github/workflows/test.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/46593167270 — dark (conclusion: `cancelled`), 2026-12-01 06:47 UTC
- Dark since: 2026-12-01 03:23 UTC (first run of the current streak)
- Job / step: `runtimes (deno)` → `Run yarn test:deno --maxWorkers=100% --ci`
- Likely cause: The job has exceeded the maximum execution time of 45m0s

<details><summary>End of the job log</summary>

```
      at ext:deno_node/internal/child_process.ts:1:9728
RUNTIME-FILE-START /home/runner/work/webpack/webpack/test/unitCases/javascript/invariants-shard-1.unittest.js
PASS test/WatchTestCases.longtest.js (338.514 s, 668 MB heap size)
error: Uncaught (in worker "") Module not found "file:///tmp/webpack-deno-worker-5835-399.cjs".
PASS test/unitCases/javascript/invariants-shard-3.unittest.js (460.003 s, 167 MB heap size)
PASS test/unitCases/javascript/invariants-shard-1.unittest.js (1019.027 s, 145 MB heap size)
PASS test/unitCases/javascript/invariants-shard-2.unittest.js (1541.579 s, 143 MB heap size)
##[error]The operation was canceled.
```

</details>

### Fuzz (`.github/workflows/fuzz.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/46570106960 — dark (conclusion: `failure`), 2026-12-01 03:39 UTC
- Dark since: 2026-12-01 03:39 UTC (first run of the current streak)
- Job / step: `fuzz (css)` → `Fuzz css`
- Likely cause: Tests:       1 failed, 1 total

<details><summary>End of the job log</summary>

```
Test Suites: 1 failed, 1 total
Tests:       1 failed, 1 total
Snapshots:   0 total
Time:        14.973 s
Ran all test suites matching unitCases/css/fuzz.
error Command failed with exit code 1.
info Visit https://yarnpkg.com/en/docs/cli/run for documentation about this command.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webpack!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
