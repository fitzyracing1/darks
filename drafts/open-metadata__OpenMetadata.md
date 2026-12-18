<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16105 · **Generated:** 2026-12-18T12:38:32.097Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("monitor-slack-link", "UI Browser Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/50292841673 — dark (conclusion: `failure`), 2026-12-18 12:13 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (30508/30816)
Updating files: 100% (30816/30816)
Updating files: 100% (30816/30816), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
8b5c3cb0c03189417420431e91c80976a84a0100
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### UI Browser Tests (`.github/workflows/ui-browser-tests.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/50291065878 — dark (conclusion: `failure`), 2026-12-18 12:01 UTC
- Dark since: 2026-12-18 06:01 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 1)` → `Fail if tests failed`
- Likely cause: Tests  1 failed | 866 passed | 48 skipped (915)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 60.97% ( 61364/100638 )
Branches     : 43.76% ( 27854/63642 )
Functions    : 52.43% ( 15350/29273 )
Lines        : 61.34% ( 60117/98002 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
