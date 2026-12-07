<!-- dark-draft: homarr-labs/dashboard-icons -->
<!-- draft-state: ready -->
# Upstream issue draft: homarr-labs/dashboard-icons

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/homarr-labs/dashboard-icons/issues/new
- **Stars:** 9223 · **Generated:** 2026-12-07T00:56:25.347Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Main CI" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Main CI** workflow (`.github/workflows/docker.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/homarr-labs/dashboard-icons/actions/runs/47668845443 — dark (conclusion: `failure`), 2026-12-06 15:45 UTC
- Dark since: 2026-12-01 19:45 UTC (first run of the current streak)
- Job / step: `build-and-push` → `Back up PocketBase before updating its image or schema`
- Likely cause: Deployment incomplete. Check backend startup/schema verification before retrying the frontend rollout.

<details><summary>End of the job log</summary>

```
{"applicationId":"PdUPAcRs8hiqTSqIiqv6E","image":"ghcr.io/homarr-labs/dashboard-icons@sha256:12ff2a61e3eeb226face63ad2330fb0d64dc5cfd10b2a3ea534827708a3d9e9f","status":"done","replicas":3,"update":"completed","tasks":[{…
{"proposalsRelation":true,"uniqueName":false,"galleryTarget":true,"dashboardWorkspace":true,"submissionIndexes":["CREATE INDEX idx_dashboard_submissions_updated ON submissions (updated DESC, id DESC)","CREATE INDEX idx_…
node:internal/modules/run_main:107
    triggerUncaughtException(
    ^
[DOMException [TimeoutError]: The operation was aborted due to timeout]
Node.js v24.22.3
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dashboard-icons!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
