<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 215686 · **Generated:** 2026-12-27T06:41:00.095Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/52069362071 — dark (conclusion: `failure`), 2026-12-27 06:32 UTC
- Dark since: 2026-12-25 06:34 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.58 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #81398 pnpm-lockfile-verified-Linux-arm64-6abaa0ddcedc4b614a441d2035929bcfe963e551ad0655d65e7327e8133f6a58 (722 B)
Deleting closed PR #81398 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.24.0-pnpm12.18.0-233faa39b36a20ed62d1f3ef577b2b2218783a745f9070241b245c4be04fc9c2-b469c369922fdb77e5852c16c58db4fecdd59e17697ba107fac03c4c3e…
Deleting closed PR #81398 pnpm-lockfile-verified-Linux-x64-6abaa0ddcedc4b614a441d2035929bcfe963e551ad0655d65e7327e8133f6a58 (629 B)
Removed 25 closed PR caches (0.00 GB)
##[warning]7 live main caches (0.31 GB) share family unit-transforms
##[warning]10 live main caches (0.16 GB) share family bun-check-v1-Linux-ARM64-4
Cache usage after sweep: 7.58 GB
##[error]Actions cache usage 7.58 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
