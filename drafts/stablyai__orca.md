<!-- dark-draft: stablyai/orca -->
<!-- draft-state: ready -->
# Upstream issue draft: stablyai/orca

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/stablyai/orca/issues/new
- **Stars:** 147343 · **Generated:** 2026-12-01T01:12:16.654Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Sweep idle branch caches", "Main blocking work guards")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Sweep idle branch caches (`.github/workflows/ci-branch-cache-sweep.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/46550062442 — dark (conclusion: `failure`), 2026-12-01 01:02 UTC
- Dark since: 2026-12-01 01:02 UTC (first run of the current streak)
- Job / step: `sweep` → `Run actions/github-script@v8`
- Likely cause: Actions cache usage 7.31 GB exceeds the 7 GB budget

<details><summary>End of the job log</summary>

```
Deleting superseded pnpm-lockfile-verified-macOS-x64-dcedb3b4faec99bed47d1adeee945ab04057053be0ee44ba4e7338dda464bc38 (635 B, idle 8 h)
Deleting superseded pnpm-lockfile-verified-macOS-arm64-dcedb3b4faec99bed47d1adeee945ab04057053be0ee44ba4e7338dda464bc38 (634 B, idle 8 h)
Deleting superseded pnpm-lockfile-verified-Windows-arm64-6573c9385aabc2372844272691c9813475e26440416a5a38c3fec65151accb7c (629 B, idle 8 h)
Deleting superseded node-cache-Windows-x64-pnpm-c3a320805b2b81c894245c53d7c22594e2f5704c7dd0a01e8f4e8cf3ca87e5be (455822608 B, idle 8 h)
Deleting superseded orcad-qualified-template-v2-github-hosted-cb51c69da6b7a8519be1fbcc60fdadde021bb35b-3b1fdd0f409a8fb54962c1baa2f8329da7d8a8d5-20261130 (45862415 B, idle 8 h)
Removed 8 superseded main caches (0.50 GB)
Cache usage after sweep: 7.31 GB
##[error]Actions cache usage 7.31 GB exceeds the 7 GB budget
```

</details>

### Main blocking work guards (`.github/workflows/main-blocking-work.yml`)

- Latest run on `main`: https://github.com/stablyai/orca/actions/runs/46550493955 — dark (conclusion: `cancelled`), 2026-12-01 01:05 UTC
- Dark since: 2026-12-01 01:04 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining orca!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
