<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 147939 · **Generated:** 2026-12-01T07:00:37.107Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/46593344103 — dark (conclusion: `failure`), 2026-12-01 06:48 UTC
- Dark since: 2026-12-01 01:02 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 8.21 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting superseded node-cache-Windows-x64-pnpm-4e57502454b9f342be04d5445112cf7e3e99634140d968da10e99d2f921f738c (456229285 B, idle 7 h)
Deleting superseded orcad-windows-prebuild-v2-win32-arm64-be0d4cc4c4bbb04e5170260ecc424d85bce7951663b9edc3b7a9d26eefc1441a (1242538 B, idle 9 h)
Deleting superseded orcad-qualified-template-v2-github-hosted-945da04cfa1b8ea12225fba23f5b67863d88b608-de8fd0724ff46f44c7e9d24de483dff1ff5778d8-20261201 (42134678 B, idle 6 h)
Deleting superseded orcad-qualified-template-v2-github-hosted-cb51c69da6b7a8519be1fbcc60fdadde021bb35b-519c2053b5038e05ea2b8b1d19765e523c6be546-20261130 (42120629 B, idle 9 h)
Removed 4 superseded main caches (0.54 GB)
##[warning]9 live main caches (0.38 GB) share family orcad-qualified-template-v2-github-hosted
Cache usage after sweep: 8.21 GB
##[error]Actions cache usage 8.21 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
