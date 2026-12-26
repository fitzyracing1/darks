<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 215036 · **Generated:** 2026-12-26T18:33:59.039Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/51989655795 — dark (conclusion: `failure`), 2026-12-26 18:26 UTC
- Dark since: 2026-12-25 06:34 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.60 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #84563 pnpm-lockfile-verified-Linux-arm64-e11b634483d68b558aebebbae80460c91236d5833e1ce05d5cf85124abae09b6 (656 B)
Deleting closed PR #68325 pnpm-lockfile-verified-Linux-arm64-c3b2a9c1b583c953fc8934b4a9625d663d7431e4fccb4cf857246a710e7bee6e (809 B)
Deleting closed PR #68325 pnpm-lockfile-verified-Linux-arm64-0563f82d9a234b7d800630084476331aa3006ed903f00cf02d08157c9161ab1d (891 B)
Deleting closed PR #68351 pnpm-lockfile-verified-Linux-arm64-0563f82d9a234b7d800630084476331aa3006ed903f00cf02d08157c9161ab1d (893 B)
Removed 27 closed PR caches (0.00 GB)
##[warning]12 live main caches (0.19 GB) share family bun-check-v1-Linux-ARM64-4
Cache usage after sweep: 7.60 GB
##[error]Actions cache usage 7.60 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
