<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16047 · **Generated:** 2026-12-16T12:38:08.964Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("monitor-slack-link", "Postgresql PR Playwright E2E Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49793834553 — dark (conclusion: `failure`), 2026-12-16 12:13 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (30285/30590)
Updating files: 100% (30590/30590)
Updating files: 100% (30590/30590), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
bb64515d32d9e2c51f6a9e40a48650266ec103fa
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### Postgresql PR Playwright E2E Tests (`.github/workflows/playwright-postgresql-e2e.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49790185829 — dark (conclusion: `failure`), 2026-12-16 11:52 UTC
- Dark since: 2026-12-16 10:44 UTC (first run of the current streak)
- Job / step: `playwright / playwright-ci (chromium-05, chromium-05.json, 3, chromium, false)` → `Run Playwright tests`
- Likely cause: 1 failed

<details><summary>End of the job log</summary>

```
    playwright/output/test-results/Pages-Lineage-LineageLarge-21e5b-e-it-processes-52-550-edges-Basic-retry1/trace.zip
    Usage:
        npx playwright show-trace playwright/output/test-results/Pages-Lineage-LineageLarge-21e5b-e-it-processes-52-550-edges-Basic-retry1/trace.zip
    ────────────────────────────────────────────────────────────────────────────────────────────────
  1 failed
    [Basic] › playwright/e2e/Pages/Lineage/LineageLargeResponse.spec.ts:142:7 › Lineage tab with a very large lineage response › keeps the page responsive while it processes 52,550 edges @basic @migrated-browser
  177 passed (19.4m)
##[error]1 failed
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
