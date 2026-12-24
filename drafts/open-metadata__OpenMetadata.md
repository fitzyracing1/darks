<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16166 · **Generated:** 2026-12-24T00:50:04.555Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "UI Browser Tests" workflow failing on main since 2026-12-24
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **UI Browser Tests** workflow (`.github/workflows/ui-browser-tests.yml`) on `main` has been failing since 2026-12-24. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/51469113633 — dark (conclusion: `failure`), 2026-12-24 00:02 UTC
- Dark since: 2026-12-24 00:02 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 4)` → `Fail if tests failed`
- Likely cause: Tests  1 failed | 710 passed | 33 skipped (744)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 56.31% ( 58711/104256 )
Branches     : 38.93% ( 25945/66641 )
Functions    : 47.93% ( 14706/30680 )
Lines        : 56.69% ( 57564/101529 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
