<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 213099 · **Generated:** 2026-12-25T18:36:20.961Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/51829187907 — dark (conclusion: `failure`), 2026-12-25 18:27 UTC
- Dark since: 2026-12-25 06:34 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.40 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #82341 pnpm-lockfile-verified-macOS-x64-94f0e5f14f4f6ebe98c8fd6d1ca3cf120e37e798ca65fb4439dd4be6055398dd (786 B)
Deleting closed PR #82341 pnpm-lockfile-verified-Linux-arm64-94f0e5f14f4f6ebe98c8fd6d1ca3cf120e37e798ca65fb4439dd4be6055398dd (777 B)
Deleting closed PR #82341 pnpm-lockfile-verified-Linux-x64-94f0e5f14f4f6ebe98c8fd6d1ca3cf120e37e798ca65fb4439dd4be6055398dd (778 B)
Deleting closed PR #79566 pnpm-lockfile-verified-Linux-x64-69a2b58aa708e197634802112d0d79bc89d5574f85dbde1760290eb302385c50 (790 B)
Removed 25 closed PR caches (0.00 GB)
##[warning]8 live main caches (0.12 GB) share family bun-check-v1-Linux-ARM64-4
Cache usage after sweep: 7.40 GB
##[error]Actions cache usage 7.40 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
