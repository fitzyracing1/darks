<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 15989 · **Generated:** 2026-12-09T00:54:53.033Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- security-scan (`.github/workflows/security-scan.yml`): [issue #38522](https://github.com/open-metadata/OpenMetadata/issues/38522) "security-scan fails on ubuntu-latest (Ubuntu 26.04): E: Package 'wkhtmltopdf' has no installation candidate"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("monitor-slack-link", "UI Browser Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/48196146761 — dark (conclusion: `failure`), 2026-12-09 00:27 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (29796/30096)
Updating files: 100% (30096/30096)
Updating files: 100% (30096/30096), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
295c81dc40c70778e3a439d7c9b8eba67a1876f6
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### UI Browser Tests (`.github/workflows/ui-browser-tests.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/48192357738 — dark (conclusion: `failure`), 2026-12-09 00:02 UTC
- Dark since: 2026-12-09 00:02 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 4)` → `Fail if tests failed`
- Likely cause: Tests  1 failed | 564 passed | 37 skipped (602)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 50.32% ( 44916/89245 )
Branches     : 32.65% ( 17956/54988 )
Functions    : 41.45% ( 10714/25846 )
Lines        : 50.74% ( 44115/86933 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
