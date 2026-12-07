<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 15973 · **Generated:** 2026-12-07T18:41:48.851Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("monitor-slack-link", "UI Browser Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/47887916119 — dark (conclusion: `failure`), 2026-12-07 18:12 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (29733/30033)
Updating files: 100% (30033/30033)
Updating files: 100% (30033/30033), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
2c72f9f350d25d3563119d1cac47d8fe104073fd
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### UI Browser Tests (`.github/workflows/ui-browser-tests.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/47885789833 — dark (conclusion: `failure`), 2026-12-07 18:01 UTC
- Dark since: 2026-12-07 18:01 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 2)` → `Fail if tests failed`
- Likely cause: Tests  1 failed | 671 passed | 19 skipped (691)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 53.96% ( 50204/93028 )
Branches     : 36.14% ( 20965/58010 )
Functions    : 44.32% ( 11903/26852 )
Lines        : 54.31% ( 49229/90628 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
