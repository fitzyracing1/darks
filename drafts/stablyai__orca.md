<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 211741 · **Generated:** 2026-12-25T06:43:14.180Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/51740469752 — dark (conclusion: `failure`), 2026-12-25 06:34 UTC
- Dark since: 2026-12-25 06:34 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.62 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #81462 native-modules-macOS-macos15-X64-node-nodev24.24.0-pnpm12.18.0-c0281fbd582976b993677e1fd5722d951daed327569eb274c063191bf588d206-908cfd09a4764b82f2a55663c3a41178a02a70d9053058272b80b90001c66bf1 …
Deleting closed PR #81462 native-modules-macOS-macos15-ARM64-electron-nodev24.24.0-pnpm12.18.0-c0281fbd582976b993677e1fd5722d951daed327569eb274c063191bf588d206-908cfd09a4764b82f2a55663c3a41178a02a70d9053058272b80b90001c…
Deleting closed PR #81462 pnpm-lockfile-verified-Linux-x64-69a2b58aa708e197634802112d0d79bc89d5574f85dbde1760290eb302385c50 (787 B)
Deleting closed PR #80364 pnpm-lockfile-verified-Linux-x64-c5e333b553881c5319b8aa15cddb487727af7d025bd6f406bf48bf64dcaa5884 (790 B)
Removed 8 closed PR caches (0.00 GB)
##[warning]9 live main caches (0.15 GB) share family bun-check-v1-Linux-ARM64-4
Cache usage after sweep: 7.62 GB
##[error]Actions cache usage 7.62 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
