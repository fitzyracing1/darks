<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 163242 · **Generated:** 2026-12-08T00:53:55.442Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/47956267686 — dark (conclusion: `failure`), 2026-12-08 00:43 UTC
- Dark since: 2026-12-06 12:30 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 8.89 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #59685 native-modules-Linux-ubuntu-22.04-X64-node-nodev24.23.0-pnpm12.18.0-fbf9fb18923f38f0da3dac2cb8bfec07ac4c23deb6678130d70393c3e12d001c-6b3dee0cb201812e1339d8e094a3d9c4b4443ac70b741a92ca1ab224cd4d…
Deleting closed PR #59657 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.23.0-pnpm12.18.0-fbf9fb18923f38f0da3dac2cb8bfec07ac4c23deb6678130d70393c3e12d001c-6b3dee0cb201812e1339d8e094a3d9c4b4443ac70b741a92ca1ab224cd…
Deleting closed PR #59071 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-dc6a2f0e13aa5b8a95936120053140c630dcfe87dc869aab68527368c7b1df5f-6b3dee0cb201812e1339d8e094a3d9c4b4443ac70b741a92ca1ab224cd…
Deleting closed PR #56823 native-modules-Linux-ubuntu-22.04-X64-node-nodev24.22.3-pnpm12.18.0-dc6a2f0e13aa5b8a95936120053140c630dcfe87dc869aab68527368c7b1df5f-6b3dee0cb201812e1339d8e094a3d9c4b4443ac70b741a92ca1ab224cd4d…
Deleting closed PR #56823 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-dc6a2f0e13aa5b8a95936120053140c630dcfe87dc869aab68527368c7b1df5f-6b3dee0cb201812e1339d8e094a3d9c4b4443ac70b741a92ca1ab224cd…
Removed 11 closed PR caches (0.00 GB)
Cache usage after sweep: 8.89 GB
##[error]Actions cache usage 8.89 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
