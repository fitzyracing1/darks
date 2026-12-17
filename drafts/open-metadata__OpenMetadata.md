<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16061 · **Generated:** 2026-12-17T00:49:18.339Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- security-scan (`.github/workflows/security-scan.yml`): [issue #38522](https://github.com/open-metadata/OpenMetadata/issues/38522) "security-scan fails on ubuntu-latest (Ubuntu 26.04): E: Package 'wkhtmltopdf' has no installation candidate", [issue #40486](https://github.com/open-metadata/OpenMetadata/issues/40486) "security-scan has not run Snyk since 2026-11-05: wkhtmltopdf is gone from ubuntu-latest (Ubuntu 26.04)"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("monitor-slack-link", "UI Browser Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49940814186 — dark (conclusion: `failure`), 2026-12-17 00:23 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (30338/30644)
Updating files: 100% (30644/30644)
Updating files: 100% (30644/30644), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
3c3778d2633aec82c56c40b5f5c0d26895ef1fae
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### UI Browser Tests (`.github/workflows/ui-browser-tests.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49937330117 — dark (conclusion: `failure`), 2026-12-17 00:01 UTC
- Dark since: 2026-12-16 18:01 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 5)` → `Fail if tests failed`
- Likely cause: Tests  2 failed | 857 passed | 44 skipped (903)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 57.35% ( 55966/97581 )
Branches     : 38.77% ( 23596/60849 )
Functions    : 48.81% ( 13964/28606 )
Lines        : 57.72% ( 54864/95042 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
