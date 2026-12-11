<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 213799 · **Generated:** 2026-12-11T06:53:18.257Z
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

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/48727855567 — dark (conclusion: `skipped`), 2026-12-11 06:23 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: E2E Coverage Nightly (`.github/workflows/test-e2e-coverage-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/48695399458 — dark (conclusion: `failure`), 2026-12-11 02:05 UTC
- Dark since: 2026-12-11 02:05 UTC (first run of the current streak)
- Job / step: `E2E (coverage) / Shard 17` → `Run Tests`
- Likely cause: × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/

<details><summary>End of the job log</summary>

```
(node:15459) [DEP0205] DeprecationWarning: `module.register()` is deprecated. Use `module.registerHooks()` instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
emit-spec-backend-lcovs: 14 dirs → 14 per-spec backend lcov(s) in coverage/by-spec (121011 seen → 58124 resolved (noPkg 12501, noJs 0, noMap 6508, other 43878))
[ELIFECYCLE] Command failed with exit code 1.
Error: ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL
  × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/
  │ quality/testing/playwright
##[error]Process completed with exit code 1.
```

</details>

### Security: Sync Bundle Branches (`.github/workflows/sec-sync-bundle-branches.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/48704287537 — dark (conclusion: `skipped`), 2026-12-11 03:14 UTC
- Dark since: 2026-12-11 03:14 UTC (first run of the current streak)
- Likely cause: run skipped

### Docker Build Smoke Test (`.github/workflows/docker-build-smoke.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/48704557330 — dark (conclusion: `failure`), 2026-12-11 03:16 UTC
- Dark since: 2026-12-11 03:16 UTC (first run of the current streak)
- Job / step: `Docker Build (no cache, amd64)` → `Build full chain (no cache)`
- Likely cause: [ELIFECYCLE] Command failed with exit code 1.

<details><summary>End of the job log</summary>

```
#51 3.655   * run "fc-cache -f" in order to update the font cache
#51 3.655   *
#51 4.141 (6/9) Installing libpng (1.6.59-r0)
#51 4.382 (7/9) Installing freetype (2.14.3-r0)
[ELIFECYCLE] Command failed with exit code 1.
#51 5.163 (8/9) Installing fontconfig (2ℹ Safe-chain: Some package versions were suppressed during package metadata resolution due to minimum package age.
  To disable this check, use: --safe-chain-skip-minimum-package-age
##[error]Process completed with exit code 1.
```

</details>

### Test: Benchmark Nightly (`.github/workflows/test-benchmark-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/48707441917 — dark (conclusion: `cancelled`), 2026-12-11 03:39 UTC
- Dark since: 2026-12-11 03:39 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
