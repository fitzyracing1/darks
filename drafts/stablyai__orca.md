<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 162156 · **Generated:** 2026-12-07T12:45:08.988Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/47821147681 — dark (conclusion: `failure`), 2026-12-07 12:32 UTC
- Dark since: 2026-12-06 12:30 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 9.51 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting superseded orcad-windows-prebuild-v2-win32-x64-ac4ef658b9cfc15f2940d3c02e69523823dcca17abb7860f258b280cab7b4c90 (1295448 B, idle 6 h)
Deleting superseded pnpm-verification-v1-macOS-X64-12.18.0-81c461e2d2e989098ec172f443065e723bb63f1daaef90fad0b1adf01d159aa3 (821 B, idle 6 h)
Deleting superseded pnpm-lockfile-verified-macOS-x64-6e26d917de8436600b6ee2e013f88cf16041b94de830e2f258cef6ee41f545d7 (821 B, idle 6 h)
Removed 19 superseded main caches (0.45 GB)
Deleting closed PR #59049 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-dc6a2f0e13aa5b8a95936120053140c630dcfe87dc869aab68527368c7b1df5f-6b3dee0cb201812e1339d8e094a3d9c4b4443ac70b741a92ca1ab224cd…
Removed 1 closed PR caches (0.00 GB)
Cache usage after sweep: 9.51 GB
##[error]Actions cache usage 9.51 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
