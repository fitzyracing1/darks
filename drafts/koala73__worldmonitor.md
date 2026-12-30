<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 96551 · **Generated:** 2026-12-30T18:37:12.663Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Railway Native Deploy Health" workflow failing on main since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Railway Native Deploy Health** workflow (`.github/workflows/railway-deploy-drift.yml`) on `main` has been failing since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/52811586667 — dark (conclusion: `failure`), 2026-12-30 18:19 UTC
- Dark since: 2026-12-30 18:19 UTC (first run of the current streak)
- Job / step: `Railway native deployment health` → `Check Railway deployment configuration and drift`
- Likely cause: - verification-desk [BUILD_FAILED] the build for 32bf8dd88 failed, so 529627716 is still serving; nothing has built since, so run 'railway redeploy --service verification-desk --from-source' to rebuild at head

<details><summary>End of the job log</summary>

```
- seed-trade-flows [BUILD_FAILED] the build for 32bf8dd88 failed, so 529627716 is still serving; nothing has built since, so run `railway redeploy --service seed-trade-flows --from-source` to rebuild at head
- seed-ukmto-incidents [BUILD_FAILED] the build for 32bf8dd88 failed, so 529627716 is still serving; nothing has built since, so run `railway redeploy --service seed-ukmto-incidents --from-source` to rebuild at head
- seed-unrest-events [BUILD_FAILED] the build for 9ae5c6311 failed, so c2a06d01f is still serving; nothing has built since, so run `railway redeploy --service seed-unrest-events --from-source` to rebuild at head
- seed-webcams [BUILD_FAILED] the build for 9ae5c6311 failed, so c2a06d01f is still serving; nothing has built since, so run `railway redeploy --service seed-webcams --from-source` to rebuild at head
- shipping-webhook-worker [BUILD_FAILED] the build for 32bf8dd88 failed, so 529627716 is still serving; nothing has built since, so run `railway redeploy --service shipping-webhook-worker --from-source` to rebuild at he…
- simulation-worker [BUILD_FAILED] the build for 32bf8dd88 failed, so 529627716 is still serving; nothing has built since, so run `railway redeploy --service simulation-worker --from-source` to rebuild at head
- verification-desk [BUILD_FAILED] the build for 32bf8dd88 failed, so 529627716 is still serving; nothing has built since, so run `railway redeploy --service verification-desk --from-source` to rebuild at head
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
