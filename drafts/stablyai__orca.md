<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 169418 · **Generated:** 2026-12-10T01:02:44.760Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-09. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/48443521033 — dark (conclusion: `failure`), 2026-12-10 00:52 UTC
- Dark since: 2026-12-09 21:27 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 9.49 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #61644 pnpm-lockfile-verified-Linux-arm64-3d2a84313d45cf534a860ab15a4e357bfb6777a9b7e1eb4aee4294950f7d8ebc (788 B)
Deleting closed PR #61644 pnpm-lockfile-verified-Windows-arm64-83f58d938f4f9b9db6b950ea4c2ad8d45a913ff100dfae89c4ae67c0ea611ebb (804 B)
Deleting closed PR #61644 pnpm-lockfile-verified-Linux-x64-9deea65fc8c5f4ae31ce16cca4c12f5abb5c33f2ec1de327aeecd09d5fcbc3f0 (789 B)
Deleting closed PR #61644 pnpm-lockfile-verified-Linux-arm64-9deea65fc8c5f4ae31ce16cca4c12f5abb5c33f2ec1de327aeecd09d5fcbc3f0 (788 B)
Deleting closed PR #61644 pnpm-lockfile-verified-macOS-x64-9deea65fc8c5f4ae31ce16cca4c12f5abb5c33f2ec1de327aeecd09d5fcbc3f0 (801 B)
Removed 30 closed PR caches (0.08 GB)
Cache usage after sweep: 9.49 GB
##[error]Actions cache usage 9.49 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
