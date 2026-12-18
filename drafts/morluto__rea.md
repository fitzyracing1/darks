<!-- dark-draft: morluto/rea -->
<!-- draft-state: ready -->
# Upstream issue draft: morluto/rea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/morluto/rea/issues/new
- **Stars:** 503202 · **Generated:** 2026-12-18T06:41:44.184Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-18
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-18. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/morluto/rea/actions/runs/50231972199 — dark (conclusion: `failure`), 2026-12-18 05:24 UTC
- Dark since: 2026-12-18 05:24 UTC (first run of the current streak)
- Job / step: `Test shard (7/10)` → `Run built-dependent tests for fast feedback`
- Likely cause: Tests  1 failed | 2857 passed | 39 skipped (2897)

<details><summary>End of the job log</summary>

```
    409| );
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯
 Test Files  1 failed | 266 passed | 2 skipped (269)
      Tests  1 failed | 2857 passed | 39 skipped (2897)
   Start at  05:26:11
   Duration  479.16s (tests 78%, import 17%, transform 5%)
blob report written to /home/runner/work/rea/rea/.vitest/blob/blob-built-6-7-9.json
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
