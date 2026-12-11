<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16015 · **Generated:** 2026-12-11T12:47:31.333Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("monitor-slack-link", "Postgresql PR Playwright E2E Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/48780868741 — dark (conclusion: `failure`), 2026-12-11 12:16 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (29913/30215)
Updating files: 100% (30215/30215)
Updating files: 100% (30215/30215), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
2ddf166e40d16e54e882170c76b6b1cab5942ceb
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### Postgresql PR Playwright E2E Tests (`.github/workflows/playwright-postgresql-e2e.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/48781417594 — dark (conclusion: `cancelled`), 2026-12-11 12:20 UTC
- Dark since: 2026-12-11 12:20 UTC (first run of the current streak)
- Job / step: `playwright / playwright-ci (chromium-03, chromium-03.json, 3, chromium, false)` → `Run Playwright tests`
- Likely cause: Canceling since a higher priority waiting request for playwright-ci-postgresql-push-main exists

<details><summary>End of the job log</summary>

```
  ✓    4 [chromium] › playwright/e2e/Features/AIMode/IncidentGroups.spec.ts:389:3 › AI mode Incident Manager — changing grouped incidents › returns assigned incidents to Ack and clears their assignee (16.5s)
  ✓    8 [chromium] › playwright/e2e/Features/AppMode/AppModeCrossDevice.spec.ts:89:3 › AppMode — cross-***ice sync › Preference set in browser A is visible on a fresh login in browser B @Platform (20.6s)
  ✓   10 [chromium] › playwright/e2e/Features/BulkEditOperationBadges.spec.ts:74:3 › BulkEditEntity — OperationBadges and Search (all entity types) › Glossary bulk edit shows NO_CHANGE badge and OperationSummary on unmo…
  ✓    7 [chromium] › playwright/e2e/Features/AIMode/ProfileNotificationTab.spec.ts:448:1 › Alert with recent events check (34.2s)
  ✓   11 [chromium] › playwright/e2e/Features/BulkEditOperationBadges.spec.ts:96:3 › BulkEditEntity — OperationBadges and Search (all entity types) › Glossary bulk edit shows UPDATE badge and increments summary after ed…
  ✓   13 [chromium] › playwright/e2e/Features/BulkEditOperationBadges.spec.ts:191:3 › BulkEditEntity — OperationBadges and Search (all entity types) › Database service bulk edit shows NO_CHANGE badge and OperationSummar…
  ✓   12 [chromium] › playwright/e2e/Features/BulkEditOperationBadges.spec.ts:131:3 › BulkEditEntity — OperationBadges and Search (all entity types) › Glossary bulk edit Revert Changes restores all rows to NO_CHANGE (13…
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
