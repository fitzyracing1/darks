<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 213331 · **Generated:** 2026-12-07T00:56:25.347Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on master ("Security: Sync from Public", "Test: E2E Coverage Nightly", "Security: Sync Bundle Branches", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Security: Sync from Public (`.github/workflows/sec-sync-public-to-private.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47722988043 — dark (conclusion: `skipped`), 2026-12-07 00:31 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: E2E Coverage Nightly (`.github/workflows/test-e2e-coverage-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47596332313 — dark (conclusion: `failure`), 2026-12-06 02:04 UTC
- Dark since: 2026-12-05 02:04 UTC (first run of the current streak)
- Job / step: `Unit Coverage (frontend)` → `Run tests`
- Likely cause: command (/home/runner/_work/n8n/n8n/packages/modules/roles/frontend) /home/runner/setup-pnpm/pnpm run test exited (1)

<details><summary>End of the job log</summary>

```
 ✓ src/features/agents/n8nChatPage/useMergedChatHistory.test.ts (19 tests) 514ms
 ✓ src/features/ai/instanceAi/workflowSetup/composables/useWorkflowSetupActions.test.ts (17 tests) 45ms
 ✓ src/features/workflows/canvas/components/elements/nodes/CanvasNodeToolbar.test.ts (30 tests) 705ms
 ✓ src/experiments/buildManuallyByDefault/stores/buildManuallyByDefault.store.test.ts (53 tests) 99ms
 ✓ src/features/ai/assistant/chatPanel.store.test.ts (38 tests) 603ms
 ✓ src/features/ndv/parameters/components/ResourceLocator/ResourceLocatorDropdown.test.ts (20 tests) 210ms
   ✓ WorkflowSettings enterprise rows (19)
##[error]command (/home/runner/_work/n8n/n8n/packages/modules/roles/frontend) /home/runner/setup-pnpm/pnpm run test exited (1)
```

</details>

### Security: Sync Bundle Branches (`.github/workflows/sec-sync-bundle-branches.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47601954774 — dark (conclusion: `skipped`), 2026-12-06 03:11 UTC
- Dark since: 2026-12-05 03:10 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: Benchmark Nightly (`.github/workflows/test-benchmark-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47603803035 — dark (conclusion: `cancelled`), 2026-12-06 03:32 UTC
- Dark since: 2026-12-05 03:32 UTC (first run of the current streak)
- Likely cause: run cancelled

### Test: E2E Infrastructure (`.github/workflows/test-e2e-infrastructure-reusable.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47596166154 — dark (conclusion: `failure`), 2026-12-06 02:02 UTC
- Dark since: 2026-12-06 02:02 UTC (first run of the current streak)
- Job / step: `kafka / Shard 2` → `Run Tests`
- Likely cause: × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/

<details><summary>End of the job log</summary>

```
│ Profile  │ complete │ exec/s │     p50 │     p99 │ errors │ ev lag │ CPU │   RAM │ PG CPU │ pg tx/s │
├──────────┼──────────┼────────┼─────────┼─────────┼────────┼────────┼─────┼───────┼────────┼─────────┤
│ v2 eager │   100.0% │  116.5 │ 31149ms │ 31263ms │      0 │    2ms │ 43% │ 695MB │    18% │     419 │
[ELIFECYCLE] Command failed with exit code 1.
Error: ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL
  × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/
  │ quality/testing/playwright
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
