<!-- dark-draft: homarr-labs/dashboard-icons -->
<!-- draft-state: ready -->
# Upstream issue draft: homarr-labs/dashboard-icons

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/homarr-labs/dashboard-icons/issues/new
- **Stars:** 9331 · **Generated:** 2026-12-26T18:33:59.039Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Main CI" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Main CI** workflow (`.github/workflows/docker.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/homarr-labs/dashboard-icons/actions/runs/50625503236 — dark (conclusion: `failure`), 2026-12-20 12:31 UTC
- Dark since: 2026-12-01 19:45 UTC (first run of the current streak)
- Job / step: `build-and-push` → `Back up PocketBase before updating its image or schema`
- Likely cause: Deployment incomplete. Check backend startup/schema verification before retrying the frontend rollout.

<details><summary>End of the job log</summary>

```
{"applicationId":"PdUPAcRs8hiqTSqIiqv6E","image":"ghcr.io/homarr-labs/dashboard-icons@sha256:64a981caeef9dc529eb3053569983f15ce73aa40714bd0c4e4409fd7b2692e72","status":"done","replicas":3,"update":"completed","tasks":[{…
{"proposalsRelation":true,"uniqueName":false,"galleryTarget":true,"dashboardWorkspace":true,"submissionIndexes":["CREATE INDEX idx_dashboard_submissions_updated ON submissions (updated DESC, id DESC)","CREATE INDEX idx_…
node:internal/modules/run_main:107
    triggerUncaughtException(
    ^
[DOMException [TimeoutError]: The operation was aborted due to timeout]
Node.js v24.24.0
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dashboard-icons!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
