<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 215256 · **Generated:** 2026-12-27T00:52:20.466Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/52033191357 — dark (conclusion: `failure`), 2026-12-27 00:43 UTC
- Dark since: 2026-12-25 06:34 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 8.12 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #84928 pnpm-lockfile-verified-macOS-arm64-d60d424b285a429701565208dad30146bcdb0af7cb5c16fdb20dfe44d6677498 (632 B)
Deleting closed PR #84928 pnpm-lockfile-verified-Windows-x64-560c464c6439b32fd7279ce91482d3720674faf5bd79f41b7a13fcf92c4a4bba (618 B)
Deleting closed PR #81645 pnpm-lockfile-verified-Linux-arm64-69a2b58aa708e197634802112d0d79bc89d5574f85dbde1760290eb302385c50 (802 B)
Removed 120 closed PR caches (0.00 GB)
##[warning]19 live main caches (0.30 GB) share family bun-check-v1-Linux-ARM64-4
##[warning]13 live main caches (0.57 GB) share family unit-transforms
Cache usage after sweep: 8.12 GB
##[error]Actions cache usage 8.12 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
