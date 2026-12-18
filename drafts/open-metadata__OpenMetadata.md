<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16100 · **Generated:** 2026-12-18T06:41:44.184Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("monitor-slack-link", "UI Browser Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/50238455239 — dark (conclusion: `failure`), 2026-12-18 06:15 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (30485/30792)
Updating files: 100% (30792/30792)
Updating files: 100% (30792/30792), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
a56432fd6bb5ba2646f447642bbc0dc18df82089
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### UI Browser Tests (`.github/workflows/ui-browser-tests.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/50236684630 — dark (conclusion: `cancelled`), 2026-12-18 06:01 UTC
- Dark since: 2026-12-18 06:01 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 2)` → `Run browser tests`
- Likely cause: The job has exceeded the maximum execution time of 30m0s

<details><summary>End of the job log</summary>

```
     ✓ user owners: add one at a time, remove one, then the other  6619ms
     ✓ certification: add, replace, remove  2075ms
     ✓ announcement: create, edit, delete  8034ms
     ✓ scheduled announcement: create  3702ms
     ✓ header copy button copies the page URL  346ms
     ✓ delete: soft delete, restore, hard delete  6148ms
     ✓ no description editor; tags stay editable  319ms
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
