<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 165391 · **Generated:** 2026-12-08T12:45:02.939Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/48060548172 — dark (conclusion: `failure`), 2026-12-08 12:31 UTC
- Dark since: 2026-12-06 12:30 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 9.61 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Removed 5 superseded main caches (0.93 GB)
Deleting closed PR #60586 pnpm-lockfile-verified-Linux-x64-eff34361ad3420620eaf28fe1142cfb462c7f9f472f8fdfb94de53f7d2c57e0e (802 B)
Deleting closed PR #60586 pnpm-lockfile-verified-Linux-x64-e00af20c2e67b87d8a5ff796a5fd326aae3df2e746c8595cd40c8d2a3fef432c (619 B)
Deleting closed PR #60311 pnpm-lockfile-verified-Linux-x64-e4f8af3cb7ff93cda2ef93263578504aec01d455054ec32fb69cc35bfae8a2f4 (802 B)
Deleting closed PR #60223 pnpm-lockfile-verified-Linux-x64-e4f8af3cb7ff93cda2ef93263578504aec01d455054ec32fb69cc35bfae8a2f4 (800 B)
Removed 4 closed PR caches (0.00 GB)
Cache usage after sweep: 9.61 GB
##[error]Actions cache usage 9.61 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
