<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 92157 · **Generated:** 2026-12-10T18:47:19.002Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Railway Native Deploy Health" workflow failing on main since 2026-12-10
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Railway Native Deploy Health** workflow (`.github/workflows/railway-deploy-drift.yml`) on `main` has been failing since 2026-12-10. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/48615771252 — dark (conclusion: `failure`), 2026-12-10 18:24 UTC
- Dark since: 2026-12-10 18:24 UTC (first run of the current streak)
- Job / step: `Railway native deployment health` → `Check Railway deployment configuration and drift`
- Likely cause: Railway deploy-drift check: head=53a67af31 source=--head vs-origin-main=exact grace=53a67af31 services=95 {"CURRENT":33,"CURRENT_FOR_CLOSURE":61,"BUILD_FAILED":1}

<details><summary>End of the job log</summary>

```
npm: 11.21.3
yarn: 1.22.22
Railway operational-config audit passed: live Railway configuration matches repository policy.
Read 95 service histories in 1 fleet page(s) (500 records), 0 direct fallback(s).
Railway deploy-drift check found 1 service(s) with deployment or source-verification problems:
- seed-sanctions-pressure [BUILD_FAILED] the build for d22ee8940 failed, so 38107888f is still serving; nothing has built since, so run `railway redeploy --service seed-sanctions-pressure --from-source` to rebuild at he…
Railway deploy-drift check: head=53a67af31 source=--head vs-origin-main=exact grace=53a67af31 services=95 {"CURRENT":33,"CURRENT_FOR_CLOSURE":61,"BUILD_FAILED":1}
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
