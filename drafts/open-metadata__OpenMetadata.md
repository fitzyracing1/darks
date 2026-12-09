<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 15993 · **Generated:** 2026-12-09T06:53:56.685Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("monitor-slack-link", "UI Browser Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/48243086216 — dark (conclusion: `failure`), 2026-12-09 06:21 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (29834/30135)
Updating files: 100% (30135/30135)
Updating files: 100% (30135/30135), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
ddbb3b08da492c005049c3910364974b448b6319
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### UI Browser Tests (`.github/workflows/ui-browser-tests.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/48240578318 — dark (conclusion: `failure`), 2026-12-09 06:02 UTC
- Dark since: 2026-12-09 00:02 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 3)` → `Fail if tests failed`
- Likely cause: Tests  7 failed | 645 passed | 31 skipped (683)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 53.16% ( 46729/87890 )
Branches     : 35.91% ( 19777/55070 )
Functions    : 42.85% ( 10982/25623 )
Lines        : 53.53% ( 45853/85650 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
