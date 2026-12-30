<!-- dark-draft: activepieces/activepieces -->
<!-- draft-state: ready -->
# Upstream issue draft: activepieces/activepieces

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/activepieces/activepieces/issues/new
- **Stars:** 26380 · **Generated:** 2026-12-30T06:43:41.127Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("DAST (ZAP) — Staging", "Continuous Delivery — Cloud")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### DAST (ZAP) — Staging (`.github/workflows/dast.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/52668366463 — dark (conclusion: `failure`), 2026-12-30 03:07 UTC
- Dark since: 2026-12-01 03:11 UTC (first run of the current streak)
- Job / step: `zap-dast` → `Acquire staging JWT`
- Likely cause: Sign-in to staging failed (no token returned).

<details><summary>End of the job log</summary>

```
Updating files:  98% (38821/39613)
Updating files:  99% (39217/39613)
Updating files: 100% (39613/39613)
Updating files: 100% (39613/39613), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
9898f8589d31c2cc7f482ec93ebd0dacea0ce855
##[error]Sign-in to staging failed (no token returned).
```

</details>

### Continuous Delivery — Cloud (`.github/workflows/continuous-delivery-cloud.yml`)

- Latest run on `main`: https://github.com/activepieces/activepieces/actions/runs/52477862478 — dark (conclusion: `failure`), 2026-12-29 08:02 UTC
- Dark since: 2026-12-29 08:02 UTC (first run of the current streak)
- Job / step: `e2e-matrix / e2e (ee, shared, db, code sandbox)` → `Run E2E tests`
- Likely cause: 2) [@activepieces/ee] › scenarios/flows/connection-step.spec.ts:9:7 › Connection step › a piece step sends the API key of its connection @feature:connections (pages/builder.page.ts:191)

<details><summary>End of the job log</summary>

```
✓ Installed @activepieces/piece-mcp@0.1.1 from its archive
✓ Installed @activepieces/piece-ai@0.16.6 from its archive
✓ Global setup completed successfully
Running 203 tests using 4 workers
················································································
················································································
········×············×××T
##[error]  1) [@activepieces/ee] › scenarios/ee/admin/platform-connections.spec.ts:11:7 › Platform connections › create a global connection and use it in a flow of a project @feature:pconn @surface
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining activepieces!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
