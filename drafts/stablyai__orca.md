<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 160201 · **Generated:** 2026-12-07T00:56:25.347Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/47724586056 — dark (conclusion: `failure`), 2026-12-07 00:46 UTC
- Dark since: 2026-12-06 12:30 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 8.04 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #56950 native-modules-Linux-ubuntu-22.04-X64-node-nodev24.22.3-pnpm12.18.0-2fb0c72e94f7327f136a958fece8025c779d8b3409f10a6160329c2fa568e704-c8075b6dc92caf6382570723f746b0490a445824a4c5a32271e9f7ef7cc5…
Deleting closed PR #56950 pnpm-lockfile-verified-Linux-x64-7058ef52db7b9983388b10877f5ad8d1eb34147d13bcd377d73db6968b29c9fb (618 B)
Deleting closed PR #56391 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.22.3-pnpm12.18.0-2fb0c72e94f7327f136a958fece8025c779d8b3409f10a6160329c2fa568e704-c8075b6dc92caf6382570723f746b0490a445824a4c5a32271e9f7ef7c…
Deleting closed PR #56391 pnpm-lockfile-verified-Linux-x64-28ae86515984ff00c1771555cbed8e6a74c0e6f2623333132cd82f217559e1ae (790 B)
Deleting closed PR #56391 pnpm-lockfile-verified-Linux-x64-7058ef52db7b9983388b10877f5ad8d1eb34147d13bcd377d73db6968b29c9fb (617 B)
Removed 22 closed PR caches (0.00 GB)
Cache usage after sweep: 8.04 GB
##[error]Actions cache usage 8.04 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
