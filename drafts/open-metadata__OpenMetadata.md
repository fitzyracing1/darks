<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16154 · **Generated:** 2026-12-23T00:49:30.775Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "UI Browser Tests" workflow failing on main since 2026-12-22
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **UI Browser Tests** workflow (`.github/workflows/ui-browser-tests.yml`) on `main` has been failing since 2026-12-22. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/51203986246 — dark (conclusion: `failure`), 2026-12-23 00:03 UTC
- Dark since: 2026-12-22 12:01 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 2)` → `Fail if tests failed`
- Likely cause: Tests  1 failed | 755 passed | 14 skipped (770)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 58.98% ( 61486/104236 )
Branches     : 41.73% ( 27835/66699 )
Functions    : 50.56% ( 15288/30233 )
Lines        : 59.34% ( 60244/101523 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
