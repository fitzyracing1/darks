<!-- dark-draft: t8y2/dbx -->
<!-- draft-state: ready -->
# Upstream issue draft: t8y2/dbx

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/t8y2/dbx/issues/new
- **Stars:** 32208 · **Generated:** 2026-12-02T18:51:00.767Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-02
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-02. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/46934024509 — dark (conclusion: `failure`), 2026-12-02 17:37 UTC
- Dark since: 2026-12-02 03:57 UTC (first run of the current streak)
- Job / step: `frontend-test (2/2)` → `Run frontend test shard`
- Likely cause: AssertionError: expected [ 'en', 'es', 'fr', 'it', 'ja', …(4) ] to deeply equal [ 'en', 'es', 'it', 'ja', 'ko', …(3) ] (apps/desktop/src/docs-export/__tests__/exportTranslate.spec.ts:6)

<details><summary>End of the job log</summary>

```
      7|   });
      8|
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[2/2]⎯
 Test Files  2 failed | 1197 passed | 1 skipped (1200)
      Tests  2 failed | 15869 passed | 1 skipped (15872)
   Start at  17:38:41
   Duration  399.44s (transform 96.48s, setup 0ms, import 568.05s, tests 618.88s, environment 162.38s)
##[error]AssertionError: expected 4 to be 3 // Object.is equality
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dbx!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
