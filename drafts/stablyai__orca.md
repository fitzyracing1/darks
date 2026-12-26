<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 214456 · **Generated:** 2026-12-26T12:37:02.128Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/51947802969 — dark (conclusion: `failure`), 2026-12-26 12:28 UTC
- Dark since: 2026-12-25 06:34 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.68 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #83537 pnpm-lockfile-verified-macOS-x64-0eed97147c97433cfc91c4d7acb5b23872f6d2043d2b0d2fdb605b9eeb77448d (635 B)
Deleting closed PR #83537 pnpm-lockfile-verified-Linux-x64-0eed97147c97433cfc91c4d7acb5b23872f6d2043d2b0d2fdb605b9eeb77448d (653 B)
Deleting closed PR #83537 pnpm-lockfile-verified-Linux-arm64-0eed97147c97433cfc91c4d7acb5b23872f6d2043d2b0d2fdb605b9eeb77448d (654 B)
Removed 43 closed PR caches (0.00 GB)
##[warning]9 live main caches (0.39 GB) share family unit-transforms
##[warning]11 live main caches (0.17 GB) share family bun-check-v1-Linux-ARM64-4
Cache usage after sweep: 7.68 GB
##[error]Actions cache usage 7.68 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
