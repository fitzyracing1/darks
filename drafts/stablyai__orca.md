<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 149167 · **Generated:** 2026-12-01T18:49:02.622Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Sweep idle branch caches", "E2E")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Sweep idle branch caches (`.github/workflows/ci-branch-cache-sweep.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/46716952238 — dark (conclusion: `failure`), 2026-12-01 18:37 UTC
- Dark since: 2026-12-01 01:02 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.92 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting superseded headless-compiler-v1-linux-x64-v24.23.0-9e2305d33d3af8b11b785f60dca438b75ec358bdd5310417661600d7492cfddc (4854870 B, idle 8 h)
Deleting superseded node-cache-Windows-x64-pnpm-afdfb7d67b5579aad94f75f488a4cbc7c9c61b9efc41555d57e1f831f6ddf78a (456126604 B, idle 7 h)
Deleting superseded node-cache-Linux-x64-pnpm-b5f1ec0b6f73efbd3dece9c20b1c250fccc4f77b2b6602b119719784748661a3 (398860443 B, idle 7 h)
Deleting superseded orcad-qualified-template-v2-github-hosted-da9a65d59ea86ef1962a166d98a806f6254e9af3-99850a344bbf0ef87e77548f49781ef7fd12b5e1-20261201 (42048094 B, idle 8 h)
Deleting superseded orcad-qualified-template-v2-github-hosted-da9a65d59ea86ef1962a166d98a806f6254e9af3-d363d41b6f31840b566b9d810ef327acf83331e0-20261201 (42043444 B, idle 9 h)
Removed 13 superseded main caches (0.94 GB)
Cache usage after sweep: 7.92 GB
##[error]Actions cache usage 7.92 GB exceeds the 7 GB budget
```

</details>

### E2E (`.github/workflows/e2e.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/46700729166 — dark (conclusion: `failure`), 2026-12-01 17:14 UTC
- Dark since: 2026-12-01 17:14 UTC (first run of the current streak)
- Job / step: `e2e` → `Run E2E tests`
- Likely cause: 2 failed

<details><summary>End of the job log</summary>

```
  Consider running tests from slow files in parallel. See: https://playwright.dev/docs/test-parallel
  2 failed
    [electron-headless] › tests/e2e/golden-journeys/golden-fresh-profile-terminal.spec.ts:225:9 › treatment › fresh profile opens a live Home terminal @golden
    [electron-headless] › tests/e2e/workspaces/sidebar/card-title-rename.spec.ts:28:5 › double-click renames the active new-style card
  4 skipped
  47 passed (22.3m)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
