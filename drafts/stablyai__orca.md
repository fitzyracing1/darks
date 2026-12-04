<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 154316 · **Generated:** 2026-12-04T01:34:28.574Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Sweep idle branch caches", "Main blocking work guards")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Sweep idle branch caches (`.github/workflows/ci-branch-cache-sweep.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/47241580751 — dark (conclusion: `failure`), 2026-12-04 01:14 UTC
- Dark since: 2026-12-03 21:30 UTC (first run of the current streak)
- Job / step: `sweep`
- Likely cause: Actions cache usage 9.46 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting superseded rust-native-Linux-X64-686c15f32d638f66c1fafc211deff2e915efb9650be03b81587698676ce9e6d2 (176632538 B, idle 8 h)
Deleting superseded orcad-windows-cli-launcher-v2-X64-x64 arm64-rustc1.100.1-1.4.214-9a95ca6a1e51139dbff885b5f1a1edfdcd0feef6e0ad73795bcc99aa79f40ca8 (11481072 B, idle 8 h)
Deleting superseded orcad-qualified-template-v2-node-github-hosted-a782ede05693fd241d2957e45b9b0ca9937687ff-bdece90e0f45a8917178f2afa58f86f2e279faed-20261203 (42803550 B, idle 7 h)
Deleting superseded orcad-qualified-template-v2-node-github-hosted-3661173ec3f19479f85d1deb54231326d256a4e1-bdece90e0f45a8917178f2afa58f86f2e279faed-20261203 (42805961 B, idle 7 h)
Deleting superseded orcad-qualified-template-v2-node-github-hosted-163e663c72c1313dfd4adfaa31042ed00e102b50-bdece90e0f45a8917178f2afa58f86f2e279faed-20261203 (42804368 B, idle 8 h)
Removed 8 superseded main caches (0.68 GB)
Cache usage after sweep: 9.46 GB
##[error]Actions cache usage 9.46 GB exceeds the 7 GB budget
```

</details>

### Main blocking work guards (`.github/workflows/main-blocking-work.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/47243309615 — dark (conclusion: `cancelled`), 2026-12-04 01:25 UTC
- Dark since: 2026-12-04 01:25 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
