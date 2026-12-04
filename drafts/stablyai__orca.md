<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 156190 · **Generated:** 2026-12-04T18:40:59.978Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Sweep idle branch caches", "E2E")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Sweep idle branch caches (`.github/workflows/ci-branch-cache-sweep.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/47398395993 — dark (conclusion: `failure`), 2026-12-04 18:30 UTC
- Dark since: 2026-12-03 21:30 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.69 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Prepare all required actions
Getting action download info
Download action repository 'actions/github-script@v8' (SHA:ed597411d8f924073f98dfc5c65a23a2325f34cd)
Complete job name: sweep
Removed 0 idle branch caches (0.00 GB)
Removed 0 superseded main caches (0.00 GB)
Cache usage after sweep: 7.69 GB
##[error]Actions cache usage 7.69 GB exceeds the 7 GB budget
```

</details>

### E2E (`.github/workflows/e2e.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/47384067506 — dark (conclusion: `failure`), 2026-12-04 17:10 UTC
- Dark since: 2026-12-04 17:10 UTC (first run of the current streak)
- Job / step: `e2e` → `Run E2E tests`
- Likely cause: 3 failed

<details><summary>End of the job log</summary>

```
  3 failed
    [electron-headless] › tests/e2e/golden-journeys/golden-fresh-profile-terminal.spec.ts:225:9 › treatment › fresh profile opens a live Home terminal @golden
    [electron-headless] › tests/e2e/layout/rail-page-workbench.spec.ts:537:5 › Tasks switches provider controls within the same header and toolbar
    [electron-headless] › tests/e2e/workspaces/sidebar/card-title-rename.spec.ts:28:5 › double-click renames the active new-style card
  4 skipped
  46 passed (23.8m)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
