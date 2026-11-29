<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 91299 · **Generated:** 2026-11-29T06:44:09.141Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Railway Native Deploy Health" workflow failing on main since 2026-11-29
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Railway Native Deploy Health** workflow (`.github/workflows/railway-deploy-drift.yml`) on `main` has been failing since 2026-11-29. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/46233410853 — dark (conclusion: `failure`), 2026-11-29 06:25 UTC
- Dark since: 2026-11-29 06:25 UTC (first run of the current streak)
- Job / step: `Railway native deployment health` → `Check Railway deployment configuration and drift`
- Likely cause: - seed-aaii-sentiment [BUILD_FAILED] the build for 2c289416e failed, so 2c89f5660 is still serving; nothing has built since, so run 'railway redeploy --service seed-aaii-sentiment --from-source' to rebuild at head

<details><summary>End of the job log</summary>

```
npm: 11.19.1
yarn: 1.22.22
Railway operational-config audit passed: live Railway configuration matches repository policy.
Read 93 service histories in 1 fleet page(s) (500 records), 0 direct fallback(s).
Railway deploy-drift check found 1 service(s) with deployment or source-verification problems:
Railway deploy-drift check: head=2c289416e source=--head vs-origin-main=exact grace=c2f7ab701 services=93 {"CURRENT":85,"CURRENT_FOR_CLOSURE":7,"BUILD_FAILED":1}
- seed-aaii-sentiment [BUILD_FAILED] the build for 2c289416e failed, so 2c89f5660 is still serving; nothing has built since, so run `railway redeploy --service seed-aaii-sentiment --from-source` to rebuild at head
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
