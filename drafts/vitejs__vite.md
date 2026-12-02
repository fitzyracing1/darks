<!-- dark-draft: vitejs/vite -->
<!-- draft-state: ready -->
# Upstream issue draft: vitejs/vite

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/vitejs/vite/issues/new
- **Stars:** 84302 · **Generated:** 2026-12-02T18:51:00.767Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-02
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-02. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/vitejs/vite/actions/runs/46843739050 — dark (conclusion: `failure`), 2026-12-02 08:42 UTC
- Dark since: 2026-12-02 08:17 UTC (first run of the current streak)
- Job / step: `Build&Test: node-26, windows-latest` → `Test serve`
- Likely cause: Tests  3 failed | 1311 passed | 199 skipped (1513)

<details><summary>End of the job log</summary>

```
 ❯ eval playground-temp-serve/hmr-ssr/hmrDep.js:13:5
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[3/3]⎯
 Test Files  1 failed | 96 passed | 19 skipped (116)
      Tests  3 failed | 1311 passed | 199 skipped (1513)
   Start at  08:43:46
   Duration  59.71s (tests 95%, import 3%, setup 1%, transform 1%)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining vite!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
