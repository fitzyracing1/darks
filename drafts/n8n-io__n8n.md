<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 213060 · **Generated:** 2026-12-04T06:48:52.586Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on master ("Security: Sync from Public", "Test: E2E Infrastructure", "Test: E2E Coverage Nightly", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Security: Sync from Public (`.github/workflows/sec-sync-public-to-private.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47280380771 — dark (conclusion: `skipped`), 2026-12-04 06:19 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: E2E Infrastructure (`.github/workflows/test-e2e-infrastructure-reusable.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47248558913 — dark (conclusion: `failure`), 2026-12-04 02:03 UTC
- Dark since: 2026-12-04 02:03 UTC (first run of the current streak)
- Job / step: `kafka / Shard 2` → `Run Tests`
- Likely cause: × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/

<details><summary>End of the job log</summary>

```
│ Profile  │ complete │ exec/s │     p50 │     p99 │ errors │ ev lag │ CPU │   RAM │ PG CPU │ pg tx/s │
├──────────┼──────────┼────────┼─────────┼─────────┼────────┼────────┼─────┼───────┼────────┼─────────┤
│ v2 eager │   100.0% │  103.9 │ 34450ms │ 35317ms │      0 │    1ms │ 57% │ 737MB │    25% │     392 │
[ELIFECYCLE] Command failed with exit code 1.
Error: ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL
  × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/
  │ quality/testing/playwright
##[error]Process completed with exit code 1.
```

</details>

### Test: E2E Coverage Nightly (`.github/workflows/test-e2e-coverage-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47248855662 — dark (conclusion: `failure`), 2026-12-04 02:05 UTC
- Dark since: 2026-12-04 02:05 UTC (first run of the current streak)
- Job / step: `Unit Coverage (frontend)` → `Run tests`
- Likely cause: command (/home/runner/_work/n8n/n8n/packages/modules/roles/frontend) /home/runner/setup-pnpm/pnpm run test exited (1)

<details><summary>End of the job log</summary>

```
 ✓ src/experiments/trialIntroModal/useTrialCountdown.test.ts (5 tests) 9ms
 ✓ src/features/workflows/components/WorkflowExtractionNameModal.test.ts (2 tests) 112ms
 ✓ src/features/ai/instanceAi/__tests__/instanceAiMcp.telemetry.test.ts (4 tests) 6ms
 ✓ src/features/ai/chatHub/composables/useChatHubMarkdownOptions.test.ts (5 tests) 17ms
 ✓ src/app/stores/workflowDocument/useWorkflowDocumentExpression.test.ts (2 tests) 12ms
 ✓ src/features/agents/utils/validationIssues.test.ts (5 tests) 8ms
 ✓ src/app/dev/render-tracker.test.ts (3 tests) 14ms
##[error]command (/home/runner/_work/n8n/n8n/packages/modules/roles/frontend) /home/runner/setup-pnpm/pnpm run test exited (1)
```

</details>

### Security: Sync Bundle Branches (`.github/workflows/sec-sync-bundle-branches.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47257368587 — dark (conclusion: `skipped`), 2026-12-04 03:12 UTC
- Dark since: 2026-12-04 03:12 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: Benchmark Nightly (`.github/workflows/test-benchmark-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47260166938 — dark (conclusion: `cancelled`), 2026-12-04 03:34 UTC
- Dark since: 2026-12-04 03:34 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
