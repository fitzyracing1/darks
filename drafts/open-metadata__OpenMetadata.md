<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16182 · **Generated:** 2026-12-27T18:35:37.214Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "UI Browser Tests" workflow failing on main since 2026-12-27
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **UI Browser Tests** workflow (`.github/workflows/ui-browser-tests.yml`) on `main` has been failing since 2026-12-27. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/52105423389 — dark (conclusion: `failure`), 2026-12-27 12:01 UTC
- Dark since: 2026-12-27 00:03 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 5)` → `Fail if tests failed`
- Likely cause: Tests  1 failed | 850 passed | 29 skipped (880)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 53.68% ( 62568/116546 )
Branches     : 36.37% ( 26756/73547 )
Functions    : 45.38% ( 15383/33897 )
Lines        : 54.01% ( 61270/113431 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
