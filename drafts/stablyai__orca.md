<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 168419 · **Generated:** 2026-12-09T12:47:44.899Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/48303548139 — dark (conclusion: `failure`), 2026-12-09 12:37 UTC
- Dark since: 2026-12-06 12:30 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 9.12 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #61271 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.23.0-pnpm12.18.0-b85b06ac0d2919a51d27700de0dc39dece36cd641462c7013d4377d6defd6081-0d716e94e742a68ca9c84c656a5f48306fc125abeeefc14ad11503db19…
Deleting closed PR #61761 pnpm-lockfile-verified-Linux-x64-f7d84469e4560d9664d1714f89d6bd37bf8123850bea40a37352c1386f67f900 (789 B)
Deleting closed PR #61783 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-d8b6c3c944085a28412c1756b6e5e89406f3f3f6ebdb3b38a9b100af33dc752c-8835e0ed93f15ab53dbe98362aec1eb7538acbde9cb6cfb525e897ac3a…
Deleting closed PR #61215 native-modules-macOS-macos15-ARM64-node-nodev24.23.0-pnpm12.18.0-b85b06ac0d2919a51d27700de0dc39dece36cd641462c7013d4377d6defd6081-0d716e94e742a68ca9c84c656a5f48306fc125abeeefc14ad11503db194cd01…
Deleting closed PR #61215 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.23.0-pnpm12.18.0-b85b06ac0d2919a51d27700de0dc39dece36cd641462c7013d4377d6defd6081-0d716e94e742a68ca9c84c656a5f48306fc125abeeefc14ad11503db19…
Removed 28 closed PR caches (0.00 GB)
Cache usage after sweep: 9.12 GB
##[error]Actions cache usage 9.12 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
