<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 192786 · **Generated:** 2026-12-18T06:41:44.184Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Computer-use e2e" workflow failing on main since 2026-12-18
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Computer-use e2e** workflow (`.github/workflows/computer-e2e.yml`) on `main` has been failing since 2026-12-18. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/50237881471 — dark (conclusion: `failure`), 2026-12-18 06:10 UTC
- Dark since: 2026-12-18 06:10 UTC (first run of the current streak)
- Job / step: `windows` → `Run pnpm test:e2e:computer --reporter=verbose tests/e2e/desktop/computer-use/computer-windows.e2e.ts tests/e2e/desktop/computer-use/computer-windows-background.e2e.ts`
- Likely cause: Tests  1 failed | 14 passed (15)

<details><summary>End of the job log</summary>

```
    172|         (await runOrcaCli(['computer', 'get-app-state', '--app', app, …
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯
 Test Files  1 failed | 1 passed (2)
      Tests  1 failed | 14 passed (15)
   Start at  06:12:50
   Duration  124.54s (tests 100%)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
