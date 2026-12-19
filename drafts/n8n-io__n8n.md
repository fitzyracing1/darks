<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 214675 · **Generated:** 2026-12-19T18:34:09.980Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on master ("Security: Sync from Public", "Security: Sync Bundle Branches", "Test: Benchmark Nightly", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Security: Sync from Public (`.github/workflows/sec-sync-public-to-private.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/50521741437 — dark (conclusion: `skipped`), 2026-12-19 18:10 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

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
