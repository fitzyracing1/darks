<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16035 · **Generated:** 2026-12-15T18:42:40.101Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("monitor-slack-link", "UI Browser Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49612343627 — dark (conclusion: `failure`), 2026-12-15 18:14 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (30268/30573)
Updating files: 100% (30573/30573)
Updating files: 100% (30573/30573), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
bc5bbf117fc11db482c0363ce151439c2f1c2aea
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### UI Browser Tests (`.github/workflows/ui-browser-tests.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49609872182 — dark (conclusion: `failure`), 2026-12-15 18:02 UTC
- Dark since: 2026-12-15 18:02 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 2)` → `Fail if tests failed`
- Likely cause: Tests  1 failed | 932 passed | 19 skipped (952)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 59% ( 64734/109702 )
Branches     : 41.63% ( 29034/69741 )
Functions    : 51.14% ( 16408/32082 )
Lines        : 59.33% ( 63368/106801 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
