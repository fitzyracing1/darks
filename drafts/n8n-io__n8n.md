<!-- dark-draft: n8n-io/n8n -->
<!-- draft-state: ready -->
# Upstream issue draft: n8n-io/n8n

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/n8n-io/n8n/issues/new
- **Stars:** 215037 · **Generated:** 2026-12-23T12:39:44.453Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on master ("Security: Sync from Public", "CI: Master (Build, Test, Lint)")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Security: Sync from Public (`.github/workflows/sec-sync-public-to-private.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/51329596746 — dark (conclusion: `skipped`), 2026-12-23 12:14 UTC
- Dark since: 2026-10-13 15:19 UTC (first run of the current streak)
- Likely cause: run skipped

### CI: Master (Build, Test, Lint) (`.github/workflows/ci-master.yml`)

- Latest run on `master`: https://github.com/n8n-io/n8n/actions/runs/51326515186 — dark (conclusion: `failure`), 2026-12-23 11:58 UTC
- Dark since: 2026-12-23 11:56 UTC (first run of the current streak)
- Job / step: `Unit tests / Backend Unit Tests (remaining)` → `Test Unit (backend)`
- Likely cause: command (/home/runner/_work/n8n/n8n/packages/@n8n/api-types) /usr/local/bin/pnpm run test:unit exited (1)

<details><summary>End of the job log</summary>

```
 ✓ src/__tests__/data-table-file-cleanup.task.test.ts (2 tests) 2ms
 ✓ src/__tests__/data-table.module.test.ts (1 test) 2ms
 Test Files  21 passed (21)
      Tests  555 passed | 17 skipped (572)
   Start at  12:06:55
   Duration  22.76s (tests 56%, import 32%, transform 11%)
JUNIT report written to /home/runner/_work/n8n/n8n/packages/modules/data-table/backend/junit.xml
##[error]command (/home/runner/_work/n8n/n8n/packages/@n8n/api-types) /usr/local/bin/pnpm run test:unit exited (1)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining n8n!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
