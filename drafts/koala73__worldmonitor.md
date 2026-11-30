<!-- dark-draft: koala73/worldmonitor -->
<!-- draft-state: ready -->
# Upstream issue draft: koala73/worldmonitor

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/koala73/worldmonitor/issues/new
- **Stars:** 91338 · **Generated:** 2026-11-30T06:58:00.847Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Railway Native Deploy Health", "Refresh Crawlable Live Pulse")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Railway Native Deploy Health (`.github/workflows/railway-deploy-drift.yml`)

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/46367565875 — dark (conclusion: `failure`), 2026-11-30 06:36 UTC
- Dark since: 2026-11-29 06:25 UTC (first run of the current streak)
- Job / step: `Railway native deployment health` → `Check Railway deployment configuration and drift`
- Likely cause: - seed-aaii-sentiment [BUILD_FAILED] the build for 2c289416e failed, so 2c89f5660 is still serving; nothing has built since, so run 'railway redeploy --service seed-aaii-sentiment --from-source' to rebuild at head

<details><summary>End of the job log</summary>

```
yarn: 1.22.22
Railway operational-config audit passed: live Railway configuration matches repository policy.
Read 93 service histories in 1 fleet page(s) (500 records), 0 direct fallback(s).
Deepened 1 service history read(s) the 50-record window could not settle (deep window 400): 1 reclassified, 0 failed, 0 unchanged.
Railway deploy-drift check: head=dbe06f6d4 source=--head vs-origin-main=exact grace=dbe06f6d4 services=93 {"CURRENT":32,"CURRENT_FOR_CLOSURE":60,"BUILD_FAILED":1}
Railway deploy-drift check found 1 service(s) with deployment or source-verification problems:
- seed-aaii-sentiment [BUILD_FAILED] the build for 2c289416e failed, so 2c89f5660 is still serving; nothing has built since, so run `railway redeploy --service seed-aaii-sentiment --from-source` to rebuild at head
##[error]Process completed with exit code 1.
```

</details>

### Refresh Crawlable Live Pulse (`.github/workflows/crawlable-pulse-refresh.yml`)

- Latest run on `main`: https://github.com/koala73/worldmonitor/actions/runs/46355203709 — dark (conclusion: `failure`), 2026-11-30 04:44 UTC
- Dark since: 2026-11-30 04:44 UTC (first run of the current streak)
- Job / step: `refresh` → `Verify published artifacts`
- Likely cause: expected: 'What is happening in Iran? 2026 tracker | World Monitor',

<details><summary>End of the job log</summary>

```
    generatedMessage: true,
    code: 'ERR_ASSERTION',
    actual: 'Iran–Israel war map and tracker 2026 | World Monitor',
    expected: 'What is happening in Iran? 2026 tracker | World Monitor',
    operator: 'strictEqual',
    diff: 'simple'
  }
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining worldmonitor!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
