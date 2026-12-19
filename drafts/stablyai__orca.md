<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 196349 · **Generated:** 2026-12-19T18:34:09.980Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "E2E" workflow failing on main since 2026-12-19
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **E2E** workflow (`.github/workflows/e2e.yml`) on `main` has been failing since 2026-12-19. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/50515177241 — dark (conclusion: `failure`), 2026-12-19 17:07 UTC
- Dark since: 2026-12-19 17:07 UTC (first run of the current streak)
- Job / step: `e2e` → `Run E2E tests`
- Likely cause: 1 failed

<details><summary>End of the job log</summary>

```
  Slow test file: [electron-headless] › tests/e2e/layout/window-tabs/pane-actions-quick-command-focus.spec.ts (7.3m)
  Consider running tests from slow files in parallel. See: https://playwright.dev/docs/test-parallel
  1 failed
    [electron-headless] › tests/e2e/golden-journeys/golden-shell-after-agent-exit.spec.ts:30:1 › opens a clean live shell after an agent exits
  4 skipped
  56 passed (27.4m)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
