<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 224908 · **Generated:** 2026-12-30T12:38:18.117Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/52750465796 — dark (conclusion: `failure`), 2026-12-30 12:31 UTC
- Dark since: 2026-12-30 12:31 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.22 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #69551 pnpm-lockfile-verified-Linux-x64-c3b2a9c1b583c953fc8934b4a9625d663d7431e4fccb4cf857246a710e7bee6e (802 B)
Deleting closed PR #69551 native-modules-Linux-ubuntu-22.04-X64-node-nodev24.24.0-pnpm12.18.0-f4b0b1b75c211675f5f17941cb940c097c1e2c8f7c015ed901513f987ec34537-8835e0ed93f15ab53dbe98362aec1eb7538acbde9cb6cfb525e897ac3a64…
Removed 92 closed PR caches (0.00 GB)
##[warning]7 live main caches (0.20 GB) share family unit-transforms
##[warning]10 live main caches (0.17 GB) share family bun-check-v1-Linux-ARM64-4
##[warning]9 live main caches (0.45 GB) share family orcad-qualified-template-v3-unsigned-node-github-hosted
Cache usage after sweep: 7.22 GB
##[error]Actions cache usage 7.22 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
