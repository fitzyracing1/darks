<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 216787 · **Generated:** 2026-12-27T18:35:37.214Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("E2E", "Sweep idle branch caches")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### E2E (`.github/workflows/e2e.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/52142564416 — dark (conclusion: `failure`), 2026-12-27 17:07 UTC
- Dark since: 2026-12-27 17:07 UTC (first run of the current streak)
- Job / step: `e2e` → `Run E2E tests`
- Likely cause: 1 failed

<details><summary>End of the job log</summary>

```
  Slow test file: [electron-headless] › tests/e2e/golden-journeys/golden-chat-image-notes.spec.ts (6.2m)
  Consider running tests from slow files in parallel. See: https://playwright.dev/docs/test-parallel
  1 failed
    [electron-headless] › tests/e2e/golden-journeys/golden-chat-image-notes.spec.ts:605:1 › @golden the notes list is never in a frame read from a chat video
  4 skipped
  61 passed (36.6m)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

### Sweep idle branch caches (`.github/workflows/ci-branch-cache-sweep.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/52152314429 — dark (conclusion: `failure`), 2026-12-27 18:26 UTC
- Dark since: 2026-12-27 18:26 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.49 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #86876 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.24.0-pnpm12.18.0-233faa39b36a20ed62d1f3ef577b2b2218783a745f9070241b245c4be04fc9c2-b469c369922fdb77e5852c16c58db4fecdd59e17697ba107fac03c4c3e…
Deleting closed PR #86895 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.24.0-pnpm12.18.0-233faa39b36a20ed62d1f3ef577b2b2218783a745f9070241b245c4be04fc9c2-b469c369922fdb77e5852c16c58db4fecdd59e17697ba107fac03c4c3e…
Deleting closed PR #86355 pnpm-lockfile-verified-Linux-arm64-31680c2335b1e95e17bd30062e149a4df896f2600b0f51f9f638b23bd36c9565 (648 B)
Deleting closed PR #86355 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.24.0-pnpm12.18.0-233faa39b36a20ed62d1f3ef577b2b2218783a745f9070241b245c4be04fc9c2-b469c369922fdb77e5852c16c58db4fecdd59e17697ba107fac03c4c3e…
Removed 58 closed PR caches (0.00 GB)
##[warning]8 live main caches (0.13 GB) share family bun-check-v1-Linux-ARM64-4
Cache usage after sweep: 7.49 GB
##[error]Actions cache usage 7.49 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
