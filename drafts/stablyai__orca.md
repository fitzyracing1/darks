<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 149467 · **Generated:** 2026-12-02T01:08:21.090Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/46783349213 — dark (conclusion: `failure`), 2026-12-02 00:58 UTC
- Dark since: 2026-12-01 01:02 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 9.37 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting refs/heads/brennanb2025/signin-raw-tail-prereq rust-native-macOS-ARM64-00aaa755885977dcc9d435ca958f6845d19e6315e9cd406826db8b09b1815967 (183386818 B, idle 9 h)
Deleting refs/heads/brennanb2025/signin-raw-tail-prereq rust-native-Linux-X64-00aaa755885977dcc9d435ca958f6845d19e6315e9cd406826db8b09b1815967 (235743475 B, idle 9 h)
Removed 3 idle branch caches (0.77 GB)
Deleting superseded native-modules-Linux-ubuntu-24.04-X64-node-nodev24.22.3-pnpm12.18.0-6cf186776fca318f5503eef157341c9a0e30dbc9357fc0e464517755dfb870c6-e56533ed34489242b02635e4b71ae3b71e80e633317888cd93c16c5d35ad0ed3 (…
Removed 1 superseded main caches (0.00 GB)
##[warning]12 live main caches (0.51 GB) share family orcad-qualified-template-v2-github-hosted
Cache usage after sweep: 9.37 GB
##[error]Actions cache usage 9.37 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
