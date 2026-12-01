<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 212658 · **Generated:** 2026-12-01T07:00:37.107Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 6 workflows dark on master ("Security: Sync from Public", "Test: Benchmark Nightly", "Test: E2E Infrastructure", +3 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Security: Sync from Public (`.github/workflows/sec-sync-public-to-private.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/46590483940 — dark (conclusion: `skipped`), 2026-12-01 06:26 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: Benchmark Nightly (`.github/workflows/test-benchmark-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/46570542012 — dark (conclusion: `failure`), 2026-12-01 03:43 UTC
- Dark since: 2026-12-01 01:44 UTC (first run of the current streak)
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

### Test: E2E Infrastructure (`.github/workflows/test-e2e-infrastructure-reusable.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/46558216973 — dark (conclusion: `failure`), 2026-12-01 02:04 UTC
- Dark since: 2026-12-01 02:04 UTC (first run of the current streak)
- Job / step: `kafka / Shard 2` → `Run Tests`
- Likely cause: × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/

<details><summary>End of the job log</summary>

```
│ Profile  │ complete │ exec/s │     p50 │     p99 │ errors │ ev lag │ CPU │   RAM │ PG CPU │ pg tx/s │
├──────────┼──────────┼────────┼─────────┼─────────┼────────┼────────┼─────┼───────┼────────┼─────────┤
│ v2 eager │   100.0% │  103.8 │ 35524ms │ 35718ms │      0 │    1ms │ 55% │ 751MB │    23% │     399 │
[ELIFECYCLE] Command failed with exit code 1.
Error: ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL
  × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/
  │ quality/testing/playwright
##[error]Process completed with exit code 1.
```

</details>

### Test: E2E Coverage Nightly (`.github/workflows/test-e2e-coverage-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/46558532967 — dark (conclusion: `failure`), 2026-12-01 02:06 UTC
- Dark since: 2026-12-01 02:06 UTC (first run of the current streak)
- Job / step: `Unit Coverage (backend + nodes)` → `Run tests`
- Likely cause: command (/home/runner/_work/n8n/n8n/packages/nodes-base) /home/runner/setup-pnpm/pnpm run test:unit exited (1)

<details><summary>End of the job log</summary>

```
 ✓ src/modules/inbox/__tests__/inbox.service.test.ts (45 tests) 24ms
 ✓ src/modules/instance-ai/eval/__tests__/llm-completion-mock.test.ts (27 tests) 22ms
 ✓ src/modules/agents/integrations/__tests__/integration-message-context.service.test.ts (36 tests) 16ms
 ✓ src/modules/apps/bindings/__tests__/app-workflow.adapter.test.ts (45 tests) 34ms
 ✓ src/workflows/publication/__tests__/workflow-publication-status.service.test.ts (41 tests) 56ms
 ✓ src/modules/apps/bindings/__tests__/app-agent.adapter.test.ts (27 tests) 67ms
 ✓ src/modules/chat-hub/__tests__/chat-hub-agent.service.test.ts (35 tests) 15ms
##[error]command (/home/runner/_work/n8n/n8n/packages/nodes-base) /home/runner/setup-pnpm/pnpm run test:unit exited (1)
```

</details>

### Test: E2E on -pc image (`.github/workflows/test-e2e-pc-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/46560200923 — dark (conclusion: `failure`), 2026-12-01 02:19 UTC
- Dark since: 2026-12-01 02:19 UTC (first run of the current streak)
- Job / step: `E2E on the pc twin / Shard 2` → `Run Tests`
- Likely cause: × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/

<details><summary>End of the job log</summary>

```
  Finalizing uploading artifacts to Currents...
================================================================
🏁 Done!
[ELIFECYCLE] Command failed with exit code 1.
Error: ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL
  × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/
  │ quality/testing/playwright
##[error]Process completed with exit code 1.
```

</details>

### Security: Sync Bundle Branches (`.github/workflows/sec-sync-bundle-branches.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/46567216792 — dark (conclusion: `skipped`), 2026-12-01 03:15 UTC
- Dark since: 2026-12-01 03:15 UTC (first run of the current streak)
- Likely cause: run skipped

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
