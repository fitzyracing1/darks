<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 147058 · **Generated:** 2026-11-30T18:42:55.068Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("E2E", "Main push lint")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### E2E (`.github/workflows/e2e.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/46470292983 — dark (conclusion: `failure`), 2026-11-30 17:10 UTC
- Dark since: 2026-11-30 17:10 UTC (first run of the current streak)
- Job / step: `e2e` → `Run E2E tests`
- Likely cause: 6 failed

<details><summary>End of the job log</summary>

```
    [electron-headless] › tests/e2e/layout/rail-page-workbench.spec.ts:253:7 › Tasks retains provider navigation and search at 1280px dark
    [electron-headless] › tests/e2e/layout/rail-page-workbench.spec.ts:253:7 › Tasks retains provider navigation and search at 560px light
    [electron-headless] › tests/e2e/layout/rail-page-workbench.spec.ts:336:5 › Tasks retains keyboard view selection, draft filtering and rail history
    [electron-headless] › tests/e2e/workspaces/sidebar/card-title-rename.spec.ts:28:5 › double-click renames the active new-style card
  4 skipped
  42 passed (23.3m)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

### Main push lint (`.github/workflows/main-push-lint.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/46485618730 — dark (conclusion: `failure`), 2026-11-30 18:33 UTC
- Dark since: 2026-11-30 18:33 UTC (first run of the current streak)
- Job / step: `lint` → `Lint files this push changed`
- Likely cause: File has too many lines (302). (src/main/native-chat/agent-session-journal/journal-sql-worker-entry.ts:322)

<details><summary>End of the job log</summary>

```
##[end-action id=__self.__actions_cache_2;outcome=skipped;conclusion=skipped;duration_ms=0]
##[start-action display=Restore Electron package archive without saving;id=__self.__actions_cache_3]
##[end-action id=__self.__actions_cache_3;outcome=skipped;conclusion=skipped;duration_ms=0]
##[start-action display=Prepare native runtime;id=__self.native-runtime]
##[end-action id=__self.native-runtime;outcome=skipped;conclusion=skipped;duration_ms=0]
Linting 2fda6c59c5..f31b0d26ab (the files this push changed): 6 changed candidate file(s), 6 named explicitly.
src/main/native-chat/agent-session-journal/journal-sql-worker-entry.ts:322:2 eslint(max-lines) File has too many lines (302).
##[error]File has too many lines (302).
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
