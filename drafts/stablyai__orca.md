<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 212613 · **Generated:** 2026-12-25T12:39:41.964Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/51785298372 — dark (conclusion: `failure`), 2026-12-25 12:30 UTC
- Dark since: 2026-12-25 06:34 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.70 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #75550 orcad-windows-cli-launcher-v2-X64-x64-rustc1.100.1-1.4.214-55156f26abb90e28283891bc76348d260efb2854107a978485b3be140fde9116 (28418359 B)
Deleting closed PR #75550 pnpm-lockfile-verified-Linux-x64-8a0a11e0dcdb57824aec1c717ecd2412c0d801ec480e55355a70d66b90bb4616 (850 B)
Deleting closed PR #75550 pnpm-lockfile-verified-Linux-arm64-8a0a11e0dcdb57824aec1c717ecd2412c0d801ec480e55355a70d66b90bb4616 (848 B)
Removed 89 closed PR caches (0.04 GB)
##[warning]11 live main caches (0.47 GB) share family unit-transforms
##[warning]16 live main caches (0.25 GB) share family bun-check-v1-Linux-ARM64-4
Cache usage after sweep: 7.70 GB
##[error]Actions cache usage 7.70 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
