<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 214401 · **Generated:** 2026-12-17T06:42:03.659Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on master ("Security: Sync from Public", "Test: Encryption Rollout", "Test: E2E Coverage Nightly", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Security: Sync from Public (`.github/workflows/sec-sync-public-to-private.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/49990672696 — dark (conclusion: `skipped`), 2026-12-17 06:17 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: Encryption Rollout (`.github/workflows/encryption-upgrade-test.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/49903776505 — dark (conclusion: `failure`), 2026-12-16 21:01 UTC
- Dark since: 2026-12-16 21:01 UTC (first run of the current streak)
- Job / step: `upgrade cycle (sqlite)` → `Setup and build the image under test`
- Likely cause: ERROR: target runners: failed to solve: failed to fetch oauth token: [redacted] status from GET request to https://auth.docker.io/token?scope=repository%3Alibrary%2Fpython%3Apull&service=registry.docker.io: 401 Unauthor…

<details><summary>End of the job log</summary>

```
  58 |     COPY --from=uv-downloader /usr/local/bin/uv /usr/local/bin/uv
  59 |     WORKDIR /app/task-runner-python
--------------------
ERROR: target runners: failed to solve: failed to fetch oauth token: [redacted] status from GET request to https://auth.docker.io/token?scope=repository%3Alibrary%2Fpython%3Apull&service=registry.docker.io: 401 Unauthor…
[ELIFECYCLE] Command failed with exit code 1.
ℹ Safe-chain: Some package versions were suppressed during package metadata resolution due to minimum package age.
  To disable this check, use: --safe-chain-skip-minimum-package-age
##[error]Process completed with exit code 1.
```

</details>

### Test: E2E Coverage Nightly (`.github/workflows/test-e2e-coverage-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/49956058626 — dark (conclusion: `failure`), 2026-12-17 02:04 UTC
- Dark since: 2026-12-17 02:04 UTC (first run of the current streak)
- Job / step: `E2E (coverage) / Shard 5` → `Run Tests`
- Likely cause: × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/

<details><summary>End of the job log</summary>

```
emit-spec-lcovs: 10 dirs, 10 with .spec, 10 with raw → 10 per-spec lcov(s) in coverage/by-spec
$ tsx scripts/emit-spec-backend-lcovs.ts
emit-spec-backend-lcovs: 14 dirs → 14 per-spec backend lcov(s) in coverage/by-spec (124582 seen → 59350 resolved (noPkg 13014, noJs 0, noMap 6060, other 46158))
[ELIFECYCLE] Command failed with exit code 1.
Error: ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL
  × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/
  │ quality/testing/playwright
##[error]Process completed with exit code 1.
```

</details>

### Security: Sync Bundle Branches (`.github/workflows/sec-sync-bundle-branches.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/49965283894 — dark (conclusion: `skipped`), 2026-12-17 03:09 UTC
- Dark since: 2026-12-17 03:09 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: Benchmark Nightly (`.github/workflows/test-benchmark-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/49968445301 — dark (conclusion: `cancelled`), 2026-12-17 03:32 UTC
- Dark since: 2026-12-17 03:32 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
