<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 162879 · **Generated:** 2026-12-07T18:41:48.851Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/47891368902 — dark (conclusion: `failure`), 2026-12-07 18:30 UTC
- Dark since: 2026-12-06 12:30 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.91 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting superseded pnpm-lockfile-verified-Linux-x64-ab09cb98fcad47debeaa0809b30a40aefd0f4e6330332a41a29a971c633c8603 (788 B, idle 9 h)
Deleting superseded mobile-bundle-v1-ubuntu-24.04-aarch64-linux-3.3.0-63e93f8cf6d62ec8f4663de40baa57fb6be777face8361036975f72a8391e4cb (38119901 B, idle 7 h)
Deleting superseded signpath-signed-pe-v1-47736613784-1 (64262782 B, idle 9 h)
Removed 5 superseded main caches (0.10 GB)
Deleting closed PR #59617 pnpm-lockfile-verified-Linux-x64-b9956294eba60426018ec60ff546004e0492eca8d1df15ff16d4d3f060e0053b (623 B)
Removed 1 closed PR caches (0.00 GB)
Cache usage after sweep: 7.91 GB
##[error]Actions cache usage 7.91 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
