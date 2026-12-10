<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16008 · **Generated:** 2026-12-10T18:47:19.002Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("monitor-slack-link", "Postgresql PR Playwright E2E Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/48613646392 — dark (conclusion: `failure`), 2026-12-10 18:13 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (29937/30239)
Updating files: 100% (30239/30239)
Updating files: 100% (30239/30239), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
9683d5c1abebd27547042ee2ebdee0ebbf677f97
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### Postgresql PR Playwright E2E Tests (`.github/workflows/playwright-postgresql-e2e.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/48604939707 — dark (conclusion: `failure`), 2026-12-10 17:30 UTC
- Dark since: 2026-12-10 17:18 UTC (first run of the current streak)
- Job / step: `playwright / playwright-ci (import-export-01, import-export-01.json, 2, import-export, false)` → `Run Playwright tests`
- Likely cause: 1 failed

<details><summary>End of the job log</summary>

```
    playwright/output/test-results/Features-DataQuality-TestC-e5c50-export-import-validate-flow-ImportExport-retry1/trace.zip
    Usage:
        npx playwright show-trace playwright/output/test-results/Features-DataQuality-TestC-e5c50-export-import-validate-flow-ImportExport-retry1/trace.zip
    ────────────────────────────────────────────────────────────────────────────────────────────────
  1 failed
    [ImportExport] › playwright/e2e/Features/DataQuality/TestCaseImportExportE2eFlow.spec.ts:64:5 › Test Case Import/Export/Edit - End-to-End Flow with Admin › Admin: Complete export-import-validate flow @Observability:…
  80 passed (11.2m)
##[error]1 failed
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
