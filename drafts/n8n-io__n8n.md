<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 213205 · **Generated:** 2026-12-06T00:56:59.879Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on master ("Security: Sync from Public", "Test: E2E Coverage Nightly", "Security: Sync Bundle Branches", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Security: Sync from Public (`.github/workflows/sec-sync-public-to-private.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47588239258 — dark (conclusion: `skipped`), 2026-12-06 00:31 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: E2E Coverage Nightly (`.github/workflows/test-e2e-coverage-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47465312615 — dark (conclusion: `failure`), 2026-12-05 02:04 UTC
- Dark since: 2026-12-05 02:04 UTC (first run of the current streak)
- Job / step: `E2E (coverage) / Shard 14` → `Run Tests`
- Likely cause: Safe-chain: error connecting to playgroundcdn.typescriptlang.org:443 [tunnel #525 playgroundcdn.typescriptlang.org:443 (direct)] - ETIMEDOUT ()

<details><summary>End of the job log</summary>

```
(Use `node --trace-deprecation ...` to show where the warning was created)
emit-spec-backend-lcovs: 16 dirs → 16 per-spec backend lcov(s) in coverage/by-spec (137890 seen → 67194 resolved (noPkg 13824, noJs 0, noMap 7226, other 49646))
[ELIFECYCLE] Command failed with exit code 1.
Error: ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL
  × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/
  │ quality/testing/playwright
Safe-chain: error connecting to playgroundcdn.typescriptlang.org:443 [tunnel #525 playgroundcdn.typescriptlang.org:443 (direct)] - ETIMEDOUT ()
##[error]Process completed with exit code 1.
```

</details>

### Security: Sync Bundle Branches (`.github/workflows/sec-sync-bundle-branches.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47471754129 — dark (conclusion: `skipped`), 2026-12-05 03:10 UTC
- Dark since: 2026-12-05 03:10 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: Benchmark Nightly (`.github/workflows/test-benchmark-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/47473852167 — dark (conclusion: `cancelled`), 2026-12-05 03:32 UTC
- Dark since: 2026-12-05 03:32 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
