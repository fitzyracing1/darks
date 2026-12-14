<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16029 · **Generated:** 2026-12-14T12:47:07.984Z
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

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49284418875 — dark (conclusion: `failure`), 2026-12-14 12:18 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (30040/30343)
Updating files: 100% (30343/30343)
Updating files: 100% (30343/30343), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
f7209de37e4f7cda97d0ce7b3d9cb4746e453a32
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### Postgresql PR Playwright E2E Tests (`.github/workflows/playwright-postgresql-e2e.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49283174898 — dark (conclusion: `cancelled`), 2026-12-14 12:11 UTC
- Dark since: 2026-12-13 02:46 UTC (first run of the current streak)
- Job / step: `playwright / playwright-ci (chromium-03, chromium-03.json, 3, chromium, false)` → `Setup Openmetadata Test Environment`
- Likely cause: Canceling since a higher priority waiting request for playwright-ci-postgresql-push-main exists

<details><summary>End of the job log</summary>

```
 Container ***_***ql Created
 Container ***_opensearch Starting
 Container ***_opensearch Started
 Container ***_***ql Starting
 Container ***_***ql Started
time="2026-12-14T12:19:20Z" level=warning msg="/home/runner/work/OpenMetadata/OpenMetadata/docker/***elopment/docker-compose-***.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid po…
time="2026-12-14T12:19:22Z" level=warning msg="/home/runner/work/OpenMetadata/OpenMetadata/docker/***elopment/docker-compose-***.yml: the attribute `version` is obsolete, it will be ignored, please remove it to avoid po…
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
