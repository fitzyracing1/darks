<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16027 · **Generated:** 2026-12-14T07:03:35.058Z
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

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49227414942 — dark (conclusion: `failure`), 2026-12-14 06:29 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (29912/30214)
Updating files: 100% (30214/30214)
Updating files: 100% (30214/30214), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
4073052fc15d75fdc22e68b565798a52c0694452
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### Postgresql PR Playwright E2E Tests (`.github/workflows/playwright-postgresql-e2e.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49228659864 — dark (conclusion: `cancelled`), 2026-12-14 06:38 UTC
- Dark since: 2026-12-13 02:46 UTC (first run of the current streak)
- Job / step: `playwright / prepare-ingestion-image` → `Pack ingestion image`
- Likely cause: Canceling since a higher priority waiting request for playwright-ci-postgresql-push-main exists

<details><summary>End of the job log</summary>

```
#61 resolving provenance for metadata file
#61 DONE 0.0s
 Image development-ingestion Built
time="2026-12-14T06:43:28Z" level=warning msg="/home/runner/work/OpenMetadata/OpenMetadata/docker/development/docker-compose-postgres.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avo…
/*stdin*\            : 99.30%   (  1.46 GiB =>   1.45 GiB, /home/runner/work/_temp/playwright-ingestion-cache/playwright-ingestion-image.tar.zst)
Created Playwright ingestion image at /home/runner/work/_temp/playwright-ingestion-cache/playwright-ingestion-image.tar.zst (1.5G)
Validated reusable Playwright ingestion image from 9f7a72efa726ca63c397583d93acc974a13c21d2
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
