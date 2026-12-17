<!-- dark-draft: prisma/prisma-cli -->
<!-- draft-state: ready -->
# Upstream issue draft: prisma/prisma-cli

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/prisma/prisma-cli/issues/new
- **Stars:** 26 · **Generated:** 2026-12-17T12:38:58.365Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Test" workflow failing on main since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Test** workflow (`.github/workflows/test.yml`) on `main` has been failing since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/prisma/prisma-cli/actions/runs/50036015196 — dark (conclusion: `failure`), 2026-12-17 10:53 UTC
- Dark since: 2026-12-17 10:50 UTC (first run of the current streak)
- Job / step: `test (windows-latest)` → `Run CLI tests`
- Likely cause: [ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL] @prisma/cli@8.0.0-rc.44 test: 'pnpm run build && vitest run'

<details><summary>End of the job log</summary>

```
 Test Files  1 failed | 83 passed | 1 skipped (85)
      Tests  1 failed | 1923 passed | 16 skipped (1940)
   Start at  10:54:39
   Duration  48.16s (transform 4.85s, setup 0ms, import 61.55s, tests 60.83s, environment 7ms)
D:\a\prisma-cli\prisma-cli\packages\cli:
[ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL] @prisma/cli@8.0.0-rc.44 test: `pnpm run build && vitest run`
Exit status 1
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining prisma-cli!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
