<!-- dark-draft: vitejs/vite -->
<!-- draft-state: ready -->
# Upstream issue draft: vitejs/vite

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/vitejs/vite/issues/new
- **Stars:** 84928 · **Generated:** 2026-12-23T12:39:44.453Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/vitejs/vite/actions/runs/51303001107 — dark (conclusion: `failure`), 2026-12-23 09:54 UTC
- Dark since: 2026-12-23 09:54 UTC (first run of the current streak)
- Job / step: `Build&Test: node-26, windows-latest` → `Test serve`
- Likely cause: Tests  1 failed | 1351 passed | 205 skipped (1557)

<details><summary>End of the job log</summary>

```
 Test Files  1 failed | 98 passed | 20 skipped (119)
    1106|         ),
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯
      Tests  1 failed | 1351 passed | 205 skipped (1557)
   Start at  09:57:55
   Duration  53.69s (tests 97%, import 1%, transform 1%, setup 1%)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining vite!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
