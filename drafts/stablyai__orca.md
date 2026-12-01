<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 148659 · **Generated:** 2026-12-01T12:54:35.103Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/46648683719 — dark (conclusion: `failure`), 2026-12-01 12:41 UTC
- Dark since: 2026-12-01 01:02 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 8.67 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting superseded orcad-qualified-template-v2-github-hosted-573f4f22a29b2b605d757ee8d393687c98c8f072-4a67ba851f8530fda319af1065ee2117a3c29b4b-20261201 (42080116 B, idle 8 h)
Deleting superseded native-modules-Windows-win11-vs2026-arm64-ARM64-node-nodev24.22.3-pnpm12.18.0-42cdf8f7d7fb747f08c5099959c14aa78a09786cbc09a09294d05ff10cbb67c0-e56533ed34489242b02635e4b71ae3b71e80e633317888cd93c16c5d…
Deleting superseded native-modules-Windows-win22-X64-node-nodev24.22.3-pnpm12.18.0-42cdf8f7d7fb747f08c5099959c14aa78a09786cbc09a09294d05ff10cbb67c0-e56533ed34489242b02635e4b71ae3b71e80e633317888cd93c16c5d35ad0ed3 (12278…
Deleting superseded headless-compiler-v1-linux-x64-v24.22.3-f3bcf7787d44fe2847e77021ca53689ee3b983e7064ee4f756d0eac1bb013904 (4855216 B, idle 9 h)
Removed 34 superseded main caches (2.09 GB)
##[warning]8 live main caches (0.34 GB) share family orcad-qualified-template-v2-github-hosted
Cache usage after sweep: 8.67 GB
##[error]Actions cache usage 8.67 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
