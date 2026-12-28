<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 217082 · **Generated:** 2026-12-28T00:53:19.638Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-27
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-27. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/52197062124 — dark (conclusion: `failure`), 2026-12-28 00:44 UTC
- Dark since: 2026-12-27 18:26 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.53 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #83528 pnpm-lockfile-verified-Linux-arm64-0eed97147c97433cfc91c4d7acb5b23872f6d2043d2b0d2fdb605b9eeb77448d (622 B)
Deleting closed PR #83528 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.24.0-pnpm12.18.0-93d95b2a02be046044557d9d966f13c0b9cc0cff6dfff158763022aba9eed752-f51a1d44fa63281a0d1e638287bb301aace7bd6836ca06b567fb1f034b…
Deleting closed PR #86432 pnpm-lockfile-verified-Linux-x64-31680c2335b1e95e17bd30062e149a4df896f2600b0f51f9f638b23bd36c9565 (649 B)
Removed 30 closed PR caches (0.00 GB)
##[warning]8 live main caches (0.13 GB) share family bun-check-v1-Linux-ARM64-4
##[warning]9 live main caches (0.44 GB) share family orcad-qualified-template-v2-node-github-hosted
Cache usage after sweep: 7.53 GB
##[error]Actions cache usage 7.53 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
