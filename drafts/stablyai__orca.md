<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 183952 · **Generated:** 2026-12-15T06:52:27.288Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Computer-use e2e" workflow failing on main since 2026-12-15
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Computer-use e2e** workflow (`.github/workflows/computer-e2e.yml`) on `main` has been failing since 2026-12-15. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/49477662245 — dark (conclusion: `failure`), 2026-12-15 06:15 UTC
- Dark since: 2026-12-15 06:15 UTC (first run of the current streak)
- Job / step: `windows` → `Run pnpm test:e2e:computer --reporter=verbose tests/e2e/desktop/computer-use/computer-windows.e2e.ts tests/e2e/desktop/computer-use/computer-windows-background.e2e.ts`
- Likely cause: Tests  1 failed | 13 passed (14)

<details><summary>End of the job log</summary>

```
   Duration  183.18s (tests 100%)
    170|       expect(await countMagentaPixelRatio(bounds)).toBeGreaterThan(0.9)
       |                                                    ^
    171|       const state = parseJsonOutput<{ result: ComputerSnapshotResult }…
    172|         (await runOrcaCli(['computer', 'get-app-state', '--app', app, …
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/1]⎯
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
