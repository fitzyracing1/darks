<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16150 · **Generated:** 2026-12-22T18:36:40.640Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "UI Browser Tests" workflow failing on main since 2026-12-22
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **UI Browser Tests** workflow (`.github/workflows/ui-browser-tests.yml`) on `main` has been failing since 2026-12-22. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/51130441871 — dark (conclusion: `failure`), 2026-12-22 18:01 UTC
- Dark since: 2026-12-22 12:01 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 4)` → `Fail if tests failed`
- Likely cause: Tests  1 failed | 704 passed | 33 skipped (738)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 55.97% ( 57752/103167 )
Branches     : 38.59% ( 25410/65837 )
Functions    : 47.46% ( 14409/30357 )
Lines        : 56.36% ( 56627/100459 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
