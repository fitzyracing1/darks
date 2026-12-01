<!-- dark-draft: t8y2/dbx -->
<!-- draft-state: ready -->
# Upstream issue draft: t8y2/dbx

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/t8y2/dbx/issues/new
- **Stars:** 32003 · **Generated:** 2026-12-01T07:00:37.107Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Deploy Docs", "Cache Keepalive")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Deploy Docs (`.github/workflows/docs.yml`)

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/46573071091 — dark (conclusion: `failure`), 2026-12-01 04:04 UTC
- Dark since: 2026-11-30 14:09 UTC (first run of the current streak)
- Job / step: `build` → `Run cd docs && pnpm install --frozen-lockfile && pnpm build`
- Likely cause: Documentation content verification failed:

<details><summary>End of the job log</summary>

```
# cancelled 0
# skipped 0
# todo 0
# duration_ms 70.544949
Documentation content verification failed:
- databaseSupport.ts: missing connection option cnosdb
 ELIFECYCLE  Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

### Cache Keepalive (`.github/workflows/cache-keepalive.yml`)

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/46556288650 — dark (conclusion: `cancelled`), 2026-12-01 01:48 UTC
- Dark since: 2026-12-01 01:48 UTC (first run of the current streak)
- Job / step: `rust-test-keepalive`
- Likely cause: The job has exceeded the maximum execution time of 1h0m0s

If this is already known or expected, feel free to close. Thanks for maintaining dbx!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
