<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 216032 · **Generated:** 2026-12-30T12:38:18.117Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on master ("Security: Sync from Public", "Build: Benchmark Image")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Security: Sync from Public (`.github/workflows/sec-sync-public-to-private.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/52747756939 — dark (conclusion: `skipped`), 2026-12-30 12:14 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

### Build: Benchmark Image (`.github/workflows/build-benchmark-image.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/52744880785 — dark (conclusion: `failure`), 2026-12-30 11:56 UTC
- Dark since: 2026-12-30 11:56 UTC (first run of the current streak)
- Job / step: `build` → `Build`
- Likely cause: buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c pnpm install --frozen-lockfile" did not complete successfully: exit code: 1

<details><summary>End of the job log</summary>

```
  45 | >>> RUN pnpm install --frozen-lockfile
  46 |
  47 |     # TS config files
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c pnpm install --frozen-lockfile" did not complete successfully: exit code: 1
builder-d86f418d-1c01-42c1-ad0f-77b902942427/builder-d86f418d-1c01-42c1-ad0f-77b9029424270/jnwugt6odxc34xkuyhqlzx377
Build summary disabled
##[error]buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c pnpm install --frozen-lockfile" did not complete successfully: exit code: 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
