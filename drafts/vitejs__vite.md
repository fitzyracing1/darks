<!-- dark-draft: vitejs/vite -->
<!-- draft-state: ready -->
# Upstream issue draft: vitejs/vite

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/vitejs/vite/issues/new
- **Stars:** 85003 · **Generated:** 2026-12-24T12:38:57.998Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-24
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-24. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/vitejs/vite/actions/runs/51571636374 — dark (conclusion: `failure`), 2026-12-24 11:04 UTC
- Dark since: 2026-12-24 05:07 UTC (first run of the current streak)
- Job / step: `Build&Test: node-22, ubuntu-latest` → `Test serve`
- Likely cause: Tests  1 failed | 1393 passed | 203 skipped (1597)

<details><summary>End of the job log</summary>

```
    132|     expect(await page.textContent('.bare')).toBe('source bare')
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯
 Test Files  1 failed | 100 passed | 20 skipped (121)
      Tests  1 failed | 1393 passed | 203 skipped (1597)
   Start at  11:05:42
   Duration  48.00s (tests 97%, setup 1%, transform 1%)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining vite!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
