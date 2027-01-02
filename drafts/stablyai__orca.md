<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 231343 · **Generated:** 2027-01-02T18:33:31.683Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Sweep idle branch caches" workflow failing on main since 2027-01-02
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Sweep idle branch caches** workflow (`.github/workflows/ci-branch-cache-sweep.yml`) on `main` has been failing since 2027-01-02. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/53339122135 — dark (conclusion: `failure`), 2027-01-02 18:26 UTC
- Dark since: 2027-01-02 18:26 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.22 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #94377 pnpm-lockfile-verified-Linux-arm64-29ede17b18b7f3fba132f5af6de0f451dc9fd110aeb4ebce0de278e2882de54b (625 B)
Deleting closed PR #94377 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.24.0-pnpm12.18.0-0b9f015c6b8caf5a22bcb8f5a17d5f9097a9bb90d00a066a7ddea317cfaa4f91-b469c369922fdb77e5852c16c58db4fecdd59e17697ba107fac03c4c3e…
Deleting closed PR #95215 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.24.0-pnpm12.18.0-a15d95f272fa73ecfe6a1c3367f35837234b06ea8c434bddc6df2ab9efcf0ba7-1b09e376c59617677db2ad61aa41522f3d3faf1b72990c5ced46491c6b…
Deleting closed PR #97507 native-modules-Linux-ubuntu-24.04-ARM64-node-nodev24.24.0-pnpm12.18.0-a15d95f272fa73ecfe6a1c3367f35837234b06ea8c434bddc6df2ab9efcf0ba7-1b09e376c59617677db2ad61aa41522f3d3faf1b72990c5ced46491c6b…
Removed 28 closed PR caches (0.00 GB)
##[warning]9 live main caches (0.16 GB) share family bun-check-v1-Linux-ARM64-4
Cache usage after sweep: 7.22 GB
##[error]Actions cache usage 7.22 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
