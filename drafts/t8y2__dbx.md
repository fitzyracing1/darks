<!-- dark-draft: t8y2/dbx -->
<!-- draft-state: ready -->
# Upstream issue draft: t8y2/dbx

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/t8y2/dbx/issues/new
- **Stars:** 32710 · **Generated:** 2026-12-08T18:40:28.576Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-07
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-07. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/48116955713 — dark (conclusion: `failure`), 2026-12-08 17:19 UTC
- Dark since: 2026-12-07 16:51 UTC (first run of the current streak)
- Job / step: `frontend-checks` → `Lint frontend`
- Likely cause: Found 62 warnings and 0 errors.

<details><summary>End of the job log</summary>

```
##[warning]apps/desktop/src/lib/sql/sqlFormatter.ts:1100:16: Unexpected control characters
##[warning]apps/desktop/src/components/admin/__tests__/ProcessListPanel.spec.ts:1243:49: Optional chain expressions can return undefined by design: using a non-null assertion is unsafe and wrong.
##[warning]apps/desktop/src/components/admin/__tests__/ProcessListPanel.spec.ts:1278:51: Optional chain expressions can return undefined by design: using a non-null assertion is unsafe and wrong.
Found 62 warnings and 0 errors.
Exceeded maximum number of warnings. Found 62.
Finished in 305ms on 4419 files with 127 rules using 4 threads.
 ELIFECYCLE  Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dbx!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
