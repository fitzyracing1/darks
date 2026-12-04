<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 155629 · **Generated:** 2026-12-04T12:44:49.524Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/47335123866 — dark (conclusion: `failure`), 2026-12-04 12:32 UTC
- Dark since: 2026-12-03 21:30 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 8.10 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting superseded windows-cli-launcher-v2-Windows-X64-rustc1.100.1-1.4.214-0d266e3f77ceb671dd1c618c5a8b6017002f13c249b7cb5cb7fe6b2a050c32b1 (23753770 B, idle 6 h)
Deleting superseded orcad-qualified-template-v2-node-github-hosted-6afa88bf577f0491bb1e3f25743d4ee4f1122418-28374a922f23c97e0c069572782f6f462c9d2b77-20261204 (43452896 B, idle 7 h)
Deleting superseded orcad-qualified-template-v2-node-github-hosted-6afa88bf577f0491bb1e3f25743d4ee4f1122418-e340dd901c3c0f3d1cb2b8e74311d16ae27a046a-20261204 (43481469 B, idle 7 h)
Deleting superseded orcad-qualified-template-v2-node-github-hosted-6afa88bf577f0491bb1e3f25743d4ee4f1122418-3490cafbd161fa1d971c23a38d9533cac0049a15-20261204 (43602534 B, idle 8 h)
Deleting superseded native-modules-Linux-ubuntu-24.04-X64-node-nodev26.14.0-pnpm12.18.0-54f797a5d25a978016ccc26abb370671744a967f79c4c5387e542149909179d2-9840ffb6edff0f510fced658ed1e6c646c70836ab9ae1abe01df97630378ffad (…
Removed 15 superseded main caches (0.21 GB)
Cache usage after sweep: 8.10 GB
##[error]Actions cache usage 8.10 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
