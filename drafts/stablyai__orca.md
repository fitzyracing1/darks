<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 175796 · **Generated:** 2026-12-12T00:59:08.209Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Main blocking work guards", "Sweep idle branch caches")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Main blocking work guards (`.github/workflows/main-blocking-work.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/48908735817 — dark (conclusion: `cancelled`), 2026-12-12 00:50 UTC
- Dark since: 2026-12-12 00:50 UTC (first run of the current streak)
- Likely cause: run cancelled

### Sweep idle branch caches (`.github/workflows/ci-branch-cache-sweep.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/48908749379 — dark (conclusion: `failure`), 2026-12-12 00:51 UTC
- Dark since: 2026-12-12 00:51 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 10.11 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting closed PR #64630 pnpm-lockfile-verified-Linux-x64-bc3facb1e83d45a898bd1ff0f1b6ec89efe497d85e9a4f391298e2d96c526371 (866 B)
Deleting closed PR #62459 pnpm-lockfile-verified-Linux-x64-5ead814d05ae5c7ba8361f47e8fb25c697de036463b1a2d2010bcf99371c7e41 (858 B)
Deleting closed PR #62459 pnpm-lockfile-verified-Linux-arm64-5ead814d05ae5c7ba8361f47e8fb25c697de036463b1a2d2010bcf99371c7e41 (851 B)
Deleting closed PR #64273 native-modules-macOS-macos15-ARM64-electron-nodev24.24.0-pnpm12.18.0-4950668d01ee953dd267d3079ae5464cebd334adac08c6ececa3e134b80805b2-8835e0ed93f15ab53dbe98362aec1eb7538acbde9cb6cfb525e897ac3a6…
Deleting closed PR #64271 native-modules-macOS-macos15-ARM64-electron-nodev24.24.0-pnpm12.18.0-4950668d01ee953dd267d3079ae5464cebd334adac08c6ececa3e134b80805b2-8835e0ed93f15ab53dbe98362aec1eb7538acbde9cb6cfb525e897ac3a6…
Removed 123 closed PR caches (0.01 GB)
Cache usage after sweep: 10.11 GB
##[error]Actions cache usage 10.11 GB exceeds the 7 GB budget
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
