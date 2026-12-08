<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 164344 · **Generated:** 2026-12-08T06:46:47.360Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/48003566103 — dark (conclusion: `failure`), 2026-12-08 06:36 UTC
- Dark since: 2026-12-06 12:30 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 9.67 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #60006 pnpm-lockfile-verified-Windows-arm64-829ac5d0d422a725a3a21971c2e016f88f56f78d1b332cdd3e8fc313a30e2d2e (790 B)
Deleting closed PR #60006 pnpm-lockfile-verified-Windows-x64-829ac5d0d422a725a3a21971c2e016f88f56f78d1b332cdd3e8fc313a30e2d2e (778 B)
Deleting closed PR #60006 pnpm-lockfile-verified-Linux-arm64-eff34361ad3420620eaf28fe1142cfb462c7f9f472f8fdfb94de53f7d2c57e0e (887 B)
Deleting closed PR #60006 pnpm-lockfile-verified-Linux-x64-eff34361ad3420620eaf28fe1142cfb462c7f9f472f8fdfb94de53f7d2c57e0e (803 B)
Removed 26 closed PR caches (0.00 GB)
##[warning]9 live main caches (0.39 GB) share family orcad-qualified-template-v2-node-github-hosted
Cache usage after sweep: 9.67 GB
##[error]Actions cache usage 9.67 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
