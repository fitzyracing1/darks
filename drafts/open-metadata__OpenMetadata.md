<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16001 · **Generated:** 2026-12-10T06:53:06.895Z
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

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/48486747542 — dark (conclusion: `failure`), 2026-12-10 06:21 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (29995/30297)
Updating files: 100% (30297/30297)
Updating files: 100% (30297/30297), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
778be96454f0d6e42d105d0a4c66e7f6de4a26db
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### Postgresql PR Playwright E2E Tests (`.github/workflows/playwright-postgresql-e2e.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/48488863664 — dark (conclusion: `cancelled`), 2026-12-10 06:37 UTC
- Dark since: 2026-12-10 05:37 UTC (first run of the current streak)
- Job / step: `playwright / build` → `Build with Maven`
- Likely cause: Canceling since a higher priority waiting request for playwright-ci-postgresql-push-main exists

<details><summary>End of the job log</summary>

```
[INFO] dist//home/runner/work/OpenMetadata/OpenMetadata/openmetadata-ui/src/main/resources/ui/assets/pdf.worker.min-yatZIOMy.mjs.gz                                                            1343.59kb / gzip: 393.48kb
[INFO] dist//home/runner/work/OpenMetadata/OpenMetadata/openmetadata-ui/src/main/resources/ui/assets/vendor-e2e-lineage-BvFXX4Ar.js.gz                                                         1535.92kb / gzip: 470.33kb
[INFO] dist//home/runner/work/OpenMetadata/OpenMetadata/openmetadata-ui/src/main/resources/ui/jsons/connectionSchemas/connections/serviceConnection.json.gz                                    3943.12kb / gzip: 256.74kb
[INFO] dist//home/runner/work/OpenMetadata/OpenMetadata/openmetadata-ui/src/main/resources/ui/assets/app-e2e-runtime-k45HaRMa.js.gz                                                            13220.59kb / gzip: 3925.49kb
[INFO]
[INFO]
[INFO] [compress-brotli] Compressing 849 files with quality 11 on 4 workers…
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
