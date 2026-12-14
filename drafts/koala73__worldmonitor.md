<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 94714 · **Generated:** 2026-12-14T18:42:08.876Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Railway Native Deploy Health" workflow failing on main since 2026-12-14
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Railway Native Deploy Health** workflow (`.github/workflows/railway-deploy-drift.yml`) on `main` has been failing since 2026-12-14. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/49359384684 — dark (conclusion: `failure`), 2026-12-14 18:22 UTC
- Dark since: 2026-12-14 18:22 UTC (first run of the current streak)
- Job / step: `Railway native deployment health` → `Check Railway deployment configuration and drift`
- Likely cause: Railway deploy-drift check: head=054411a6a source=--head vs-origin-main=exact grace=054411a6a services=96 {"CURRENT_FOR_CLOSURE":90,"CURRENT":3,"BUILD_FAILED":3}

<details><summary>End of the job log</summary>

```
Railway operational-config audit passed: live Railway configuration matches repository policy.
Read 96 service histories in 1 fleet page(s) (500 records), 0 direct fallback(s).
Railway deploy-drift check found 3 service(s) with deployment or source-verification problems:
- seed-cyber-threats [BUILD_FAILED] the build for e6859ef5a failed, so 0cc23032d is still serving; nothing has built since, so run `railway redeploy --service seed-cyber-threats --from-source` to rebuild at head
- seed-earnings-calendar [BUILD_FAILED] the build for e6859ef5a failed, so 0cc23032d is still serving; nothing has built since, so run `railway redeploy --service seed-earnings-calendar --from-source` to rebuild at head
- seed-infra [BUILD_FAILED] the build for e6859ef5a failed, so 0cc23032d is still serving; nothing has built since, so run `railway redeploy --service seed-infra --from-source` to rebuild at head
Railway deploy-drift check: head=054411a6a source=--head vs-origin-main=exact grace=054411a6a services=96 {"CURRENT_FOR_CLOSURE":90,"CURRENT":3,"BUILD_FAILED":3}
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
