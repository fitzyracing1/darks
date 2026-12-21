<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16138 · **Generated:** 2026-12-21T12:40:06.397Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- monitor-slack-link (`.github/workflows/monitor-slack-link.yml`): [issue #41232](https://github.com/open-metadata/OpenMetadata/issues/41232) "monitor-slack-link workflow fails on ubuntu-latest (Python 3.9 unavailable) and fails silently"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "UI Browser Tests" workflow failing on main since 2026-12-21
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **UI Browser Tests** workflow (`.github/workflows/ui-browser-tests.yml`) on `main` has been failing since 2026-12-21. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/50796072873 — dark (conclusion: `failure`), 2026-12-21 12:01 UTC
- Dark since: 2026-12-21 12:01 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 6)` → `Fail if tests failed`
- Likely cause: Tests  1 failed | 759 passed | 35 skipped (795)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 55.31% ( 54090/97788 )
Branches     : 36.58% ( 22377/61165 )
Functions    : 46.28% ( 13250/28626 )
Lines        : 55.69% ( 53041/95239 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
