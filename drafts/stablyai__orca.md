<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 213367 · **Generated:** 2026-12-26T00:48:44.983Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/51872275207 — dark (conclusion: `failure`), 2026-12-26 00:40 UTC
- Dark since: 2026-12-25 06:34 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.70 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #77015 pnpm-lockfile-verified-Linux-arm64-24961a11661e8ec71faf2eb432acc9777d0c0172820b56cb62c64952c823b0c2 (929 B)
Deleting closed PR #77015 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.24.0-pnpm12.18.0-dc527a825277e5b9aff1b17b883f07f546b7e10a65bf1a11490ccebbc751b057-9e70f232a2faf7e3df5b8032f05cecc6e4ca279cc5b30f6ec2e5d85e1e…
Removed 57 closed PR caches (0.00 GB)
##[warning]7 live main caches (0.30 GB) share family unit-transforms
##[warning]13 live main caches (0.20 GB) share family bun-check-v1-Linux-ARM64-4
##[warning]9 live main caches (0.43 GB) share family orcad-qualified-template-v2-node-github-hosted
Cache usage after sweep: 7.70 GB
##[error]Actions cache usage 7.70 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
