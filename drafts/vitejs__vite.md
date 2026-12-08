<!-- dark-draft: vitejs/vite -->
<!-- draft-state: ready -->
# Upstream issue draft: vitejs/vite

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/vitejs/vite/issues/new
- **Stars:** 84522 · **Generated:** 2026-12-08T00:53:55.442Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-07
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-07. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/vitejs/vite/actions/runs/47826628597 — dark (conclusion: `failure`), 2026-12-07 13:04 UTC
- Dark since: 2026-12-07 11:25 UTC (first run of the current streak)
- Job / step: `Build&Test: node-26, windows-latest` → `Test serve`
- Likely cause: Tests  1 failed | 1315 passed | 199 skipped (1515)

<details><summary>End of the job log</summary>

```
 ❯ playground/hmr-ssr/__tests__/hmr-ssr.spec.ts:872:3
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯
 Test Files  1 failed | 96 passed | 19 skipped (116)
      Tests  1 failed | 1315 passed | 199 skipped (1515)
   Start at  13:06:40
   Duration  51.58s (tests 95%, import 3%, setup 1%, transform 1%)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining vite!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
