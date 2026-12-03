<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 212928 · **Generated:** 2026-12-03T07:01:36.520Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on master ("Security: Sync from Public", "Test: Benchmark Nightly", "Test: E2E Coverage Nightly", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Security: Sync from Public (`.github/workflows/sec-sync-public-to-private.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47050058608 — dark (conclusion: `skipped`), 2026-12-03 06:26 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: Benchmark Nightly (`.github/workflows/test-benchmark-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47029531833 — dark (conclusion: `failure`), 2026-12-03 03:41 UTC
- Dark since: 2026-12-03 01:46 UTC (first run of the current streak)
- Job / step: `build` → `Run the benchmark`
- Likely cause: Error: Benchmarks failed for setups: sqlite, sqlite-ledger

<details><summary>End of the job log</summary>

```
Error: Benchmarks failed for setups: sqlite, sqlite-ledger
    at runBenchmarksOnVm (file:///home/runner/work/n8n/n8n/packages/quality/efficiency/scale/benchmark/scripts/run-in-cloud.mjs:102:9)
    at process.processTicksAndRejections (node:internal/process/task_queues:104:5)
    at async runInCloud (file:///home/runner/work/n8n/n8n/packages/quality/efficiency/scale/benchmark/scripts/run-in-cloud.mjs:51:2)
    at async main (file:///home/runner/work/n8n/n8n/packages/quality/efficiency/scale/benchmark/scripts/run.mjs:32:3)
[ELIFECYCLE] Command failed with exit code 1.
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

### Test: E2E Coverage Nightly (`.github/workflows/test-e2e-coverage-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47017257142 — dark (conclusion: `failure`), 2026-12-03 02:08 UTC
- Dark since: 2026-12-03 02:08 UTC (first run of the current streak)
- Job / step: `Unit Coverage (frontend)` → `Run tests`
- Likely cause: command (/home/runner/_work/n8n/n8n/packages/modules/roles/frontend) /home/runner/setup-pnpm/pnpm run test exited (1)

<details><summary>End of the job log</summary>

```
 ✓ src/app/composables/usePushConnection/handlers/executionFinished.test.ts (40 tests) 604ms
 ✓ src/features/settings/sso/views/SettingsSso.test.ts (34 tests) 6313ms
   ✓ SettingsSso View (34)
     ✓ OIDC (4)
       ✓ allows user to save OIDC config 386ms
       ✓ includes the RP-initiated logout setting in the saved OIDC config 376ms
       ✓ shows error message to user when OIDC config save fails 367ms
##[error]command (/home/runner/_work/n8n/n8n/packages/modules/roles/frontend) /home/runner/setup-pnpm/pnpm run test exited (1)
```

</details>

### Test: E2E on -pc image (`.github/workflows/test-e2e-pc-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47018978697 — dark (conclusion: `failure`), 2026-12-03 02:21 UTC
- Dark since: 2026-12-03 02:21 UTC (first run of the current streak)
- Job / step: `E2E on the pc twin / Shard 9` → `Run Tests`
- Likely cause: × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/

<details><summary>End of the job log</summary>

```
[a11y] 0 distinct rules violated across 1 scans - report: a11y-report/index.html
[a11y] score bucket=instance-ai scans=1 rules=0 elements=0 score=0 critical=0 serious=0 moderate=0 minor=0
[a11y] Sent 3 metrics for 1 buckets
[ELIFECYCLE] Command failed with exit code 1.
Error: ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL
  × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/
  │ quality/testing/playwright
##[error]Process completed with exit code 1.
```

</details>

### Security: Sync Bundle Branches (`.github/workflows/sec-sync-bundle-branches.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47026168973 — dark (conclusion: `skipped`), 2026-12-03 03:15 UTC
- Dark since: 2026-12-03 03:15 UTC (first run of the current streak)
- Likely cause: run skipped

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
