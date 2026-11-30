<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 146540 · **Generated:** 2026-11-30T12:45:28.557Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-11-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-11-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/46419589596 — dark (conclusion: `failure`), 2026-11-30 12:32 UTC
- Dark since: 2026-11-30 12:32 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.39 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting superseded pnpm-lockfile-verified-macOS-x64-2635f00a61effb25d09528161de7531fd346b8813173a291b2a801fd8341f830 (787 B, idle 8 h)
Deleting superseded pnpm-lockfile-verified-Windows-arm64-f8826878d2aee83ae8842b3dff618a7c8ccfee0afe39976841013f70ff4c7ed5 (782 B, idle 8 h)
Deleting superseded pnpm-lockfile-verified-macOS-arm64-2635f00a61effb25d09528161de7531fd346b8813173a291b2a801fd8341f830 (785 B, idle 8 h)
Deleting superseded orcad-qualified-template-v2-github-hosted-bba4b50b7cccf7f6a73084b1c5f8c1b0bb4a437d-3b687beb4e94dd2620d07a21a22155e5a6db55ac-20261130 (41947154 B, idle 8 h)
Deleting superseded native-modules-Linux-ubuntu-24.04-X64-node-nodev26.13.1-pnpm12.18.0-7899eff132a8826c4322d2cfeecb8e97a05d868217afa8d8bd0a4ddedff67278-e56533ed34489242b02635e4b71ae3b71e80e633317888cd93c16c5d35ad0ed3 (…
Removed 17 superseded main caches (0.04 GB)
Cache usage after sweep: 7.39 GB
##[error]Actions cache usage 7.39 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
