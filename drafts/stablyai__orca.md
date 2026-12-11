<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 174804 · **Generated:** 2026-12-11T12:47:31.333Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-11
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-11. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/48784010790 — dark (conclusion: `failure`), 2026-12-11 12:36 UTC
- Dark since: 2026-12-11 09:31 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 8.14 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #63309 pnpm-lockfile-verified-Windows-x64-41c58657a152efdee57810ec5c1d0aee82958c2ddb95e701cbf0d03b01ca3418 (779 B)
Deleting closed PR #63309 pnpm-lockfile-verified-Windows-arm64-41c58657a152efdee57810ec5c1d0aee82958c2ddb95e701cbf0d03b01ca3418 (787 B)
Deleting closed PR #63309 pnpm-lockfile-verified-Linux-arm64-102f24065be367c131d8ca06e72dfd89949f8b9cc814854fd20f401f1cf791c0 (890 B)
Deleting closed PR #63309 pnpm-lockfile-verified-Linux-x64-102f24065be367c131d8ca06e72dfd89949f8b9cc814854fd20f401f1cf791c0 (802 B)
Removed 87 closed PR caches (0.00 GB)
##[warning]7 live main caches (0.30 GB) share family orcad-qualified-template-v2-node-github-hosted
Cache usage after sweep: 8.14 GB
##[error]Actions cache usage 8.14 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
