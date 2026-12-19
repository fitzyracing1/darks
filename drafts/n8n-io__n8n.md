<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 214623 · **Generated:** 2026-12-19T06:41:04.461Z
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

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/50453199832 — dark (conclusion: `skipped`), 2026-12-19 06:14 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: E2E Coverage Nightly (`.github/workflows/test-e2e-coverage-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/50429173112 — dark (conclusion: `failure`), 2026-12-19 02:03 UTC
- Dark since: 2026-12-19 02:03 UTC (first run of the current streak)
- Job / step: `E2E (coverage) / Shard 9` → `Run Tests`
- Likely cause: × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/quality/testing/playwright

<details><summary>End of the job log</summary>

```
└────────────┴────────────┴────────────┴────────────┴────────────┘
✅ Per-shard lcov written (9406 files, 56888 backend entries)
emit-spec-lcovs: 12 dirs, 12 with .spec, 12 with raw → 12 per-spec lcov(s) in coverage/by-spec
emit-spec-backend-lcovs: 15 dirs → 15 per-spec backend lcov(s) in coverage/by-spec (113137 seen → 54462 resolved (noPkg 10716, noJs 0, noMap 6056, other 41903))
[ELIFECYCLE] Command failed with exit code 1.
Error: ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL
  × "pnpm recursive run" failed in /home/runner/_work/n8n/n8n/packages/quality/testing/playwright
##[error]Process completed with exit code 1.
```

</details>

### Security: Sync Bundle Branches (`.github/workflows/sec-sync-bundle-branches.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/50435874153 — dark (conclusion: `skipped`), 2026-12-19 03:09 UTC
- Dark since: 2026-12-19 03:09 UTC (first run of the current streak)
- Likely cause: run skipped

### Test: Benchmark Nightly (`.github/workflows/test-benchmark-nightly.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/50438175644 — dark (conclusion: `cancelled`), 2026-12-19 03:32 UTC
- Dark since: 2026-12-19 03:32 UTC (first run of the current streak)
- Likely cause: run cancelled

### Build: Benchmark Image (`.github/workflows/build-benchmark-image.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/50450438354 — dark (conclusion: `failure`), 2026-12-19 05:44 UTC
- Dark since: 2026-12-19 05:44 UTC (first run of the current streak)
- Job / step: `build` → `Build`
- Likely cause: buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c pnpm install --frozen-lockfile" did not complete successfully: exit code: 1

<details><summary>End of the job log</summary>

```
  45 | >>> RUN pnpm install --frozen-lockfile
  46 |
  47 |     # TS config files
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c pnpm install --frozen-lockfile" did not complete successfully: exit code: 1
builder-9238e332-7aed-4153-9346-3b1e5e993971/builder-9238e332-7aed-4153-9346-3b1e5e9939710/bcygw09y8stokbhucnosf0yoa
Build summary disabled
##[error]buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c pnpm install --frozen-lockfile" did not complete successfully: exit code: 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
