<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 159878 · **Generated:** 2026-12-06T18:38:05.019Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/47685411316 — dark (conclusion: `failure`), 2026-12-06 18:27 UTC
- Dark since: 2026-12-06 12:30 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.44 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting superseded signpath-signed-pe-v1-47488968294-1 (64169673 B, idle 8 h)
Deleting superseded node-cache-Linux-x64-pnpm-ab09cb98fcad47debeaa0809b30a40aefd0f4e6330332a41a29a971c633c8603 (385912993 B, idle 8 h)
Removed 15 superseded main caches (0.52 GB)
Deleting closed PR #58538 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-dc6a2f0e13aa5b8a95936120053140c630dcfe87dc869aab68527368c7b1df5f-6b3dee0cb201812e1339d8e094a3d9c4b4443ac70b741a92ca1ab224cd…
Deleting closed PR #56949 native-modules-macOS-macos15-ARM64-electron-nodev24.23.0-pnpm12.18.0-dc6a2f0e13aa5b8a95936120053140c630dcfe87dc869aab68527368c7b1df5f-6b3dee0cb201812e1339d8e094a3d9c4b4443ac70b741a92ca1ab224cd4…
Removed 2 closed PR caches (0.00 GB)
Cache usage after sweep: 7.44 GB
##[error]Actions cache usage 7.44 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
