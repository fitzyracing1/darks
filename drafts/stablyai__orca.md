<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 167440 · **Generated:** 2026-12-09T06:53:56.685Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/48245916726 — dark (conclusion: `failure`), 2026-12-09 06:42 UTC
- Dark since: 2026-12-06 12:30 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 8.69 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #61180 native-modules-macOS-macos15-ARM64-electron-nodev24.22.3-pnpm12.18.0-b85b06ac0d2919a51d27700de0dc39dece36cd641462c7013d4377d6defd6081-0d716e94e742a68ca9c84c656a5f48306fc125abeeefc14ad11503db194…
Deleting closed PR #61180 native-modules-Linux-ubuntu-22.04-X64-node-nodev24.22.3-pnpm12.18.0-b85b06ac0d2919a51d27700de0dc39dece36cd641462c7013d4377d6defd6081-0d716e94e742a68ca9c84c656a5f48306fc125abeeefc14ad11503db194c…
Deleting closed PR #61180 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-b85b06ac0d2919a51d27700de0dc39dece36cd641462c7013d4377d6defd6081-0d716e94e742a68ca9c84c656a5f48306fc125abeeefc14ad11503db19…
Deleting closed PR #61186 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-b85b06ac0d2919a51d27700de0dc39dece36cd641462c7013d4377d6defd6081-0d716e94e742a68ca9c84c656a5f48306fc125abeeefc14ad11503db19…
Deleting closed PR #61207 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-b85b06ac0d2919a51d27700de0dc39dece36cd641462c7013d4377d6defd6081-0d716e94e742a68ca9c84c656a5f48306fc125abeeefc14ad11503db19…
Removed 66 closed PR caches (0.00 GB)
Cache usage after sweep: 8.69 GB
##[error]Actions cache usage 8.69 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
