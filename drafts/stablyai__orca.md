<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 170498 · **Generated:** 2026-12-10T06:53:06.895Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-09. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/48489713869 — dark (conclusion: `failure`), 2026-12-10 06:43 UTC
- Dark since: 2026-12-09 21:27 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 8.39 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Removed 7 superseded main caches (1.03 GB)
Deleting closed PR #62559 pnpm-lockfile-verified-Linux-x64-f7d84469e4560d9664d1714f89d6bd37bf8123850bea40a37352c1386f67f900 (800 B)
Deleting closed PR #61550 pnpm-lockfile-verified-Windows-x64-83f58d938f4f9b9db6b950ea4c2ad8d45a913ff100dfae89c4ae67c0ea611ebb (864 B)
Deleting closed PR #61550 pnpm-lockfile-verified-Linux-x64-3d2a84313d45cf534a860ab15a4e357bfb6777a9b7e1eb4aee4294950f7d8ebc (793 B)
Deleting closed PR #61550 pnpm-lockfile-verified-Linux-arm64-3d2a84313d45cf534a860ab15a4e357bfb6777a9b7e1eb4aee4294950f7d8ebc (791 B)
Removed 4 closed PR caches (0.00 GB)
Cache usage after sweep: 8.39 GB
##[error]Actions cache usage 8.39 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
