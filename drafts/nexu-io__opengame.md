<!-- dark-draft: nexu-io/opengame -->
<!-- draft-state: ready -->
# Upstream issue draft: nexu-io/opengame

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/nexu-io/opengame/issues/new
- **Stars:** 8136 · **Generated:** 2026-12-30T12:38:18.117Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing
- **Note for Joshua:** workflow failed to start (config/permissions on their side)

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("Motion release controls", "Release default cloud test environment", "DSH integration", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Motion release controls (`.github/workflows/motion-release-checks.yml`)

- Latest run on `main`: https://github.com/nexu-io/opengame/actions/runs/52444577512 — dark (conclusion: `skipped`), 2026-12-29 03:54 UTC
- Dark since: 2026-12-28 13:39 UTC (first run of the current streak)
- Likely cause: run skipped

### Release default cloud test environment (`.github/workflows/deploy-cloud-test.yml`)

- Latest run on `main`: https://github.com/nexu-io/opengame/actions/runs/52444577402 — dark (conclusion: `startup_failure`), 2026-12-29 03:54 UTC
- Dark since: 2026-12-28 13:39 UTC (first run of the current streak)
- Likely cause: run startup_failure

### DSH integration (`.github/workflows/dsh-integration.yml`)

- Latest run on `main`: https://github.com/nexu-io/opengame/actions/runs/52444577526 — dark (conclusion: `skipped`), 2026-12-29 03:54 UTC
- Dark since: 2026-12-29 02:23 UTC (first run of the current streak)
- Likely cause: run skipped

### OpenGame checks (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/nexu-io/opengame/actions/runs/52444577420 — dark (conclusion: `failure`), 2026-12-29 03:54 UTC
- Dark since: 2026-12-29 03:26 UTC (first run of the current streak)
- Job / step: `OpenGame regression (transcript)` → `Transcript workflow browser regression`
- Likely cause: TimeoutError: Waiting failed: 10000ms exceeded

<details><summary>End of the job log</summary>

```
    at IsolatedWorld.waitForFunction (file:///home/runner/work/opengame/opengame/node_modules/puppeteer-core/lib/puppeteer/api/Realm.js:49:26)
    at CdpFrame.waitForFunction (file:///home/runner/work/opengame/opengame/node_modules/puppeteer-core/lib/puppeteer/api/Frame.js:585:43)
    at CdpFrame.<anonymous> (file:///home/runner/work/opengame/opengame/node_modules/puppeteer-core/lib/puppeteer/util/decorators.js:101:27)
    at CdpPage.waitForFunction (file:///home/runner/work/opengame/opengame/node_modules/puppeteer-core/lib/puppeteer/api/Page.js:1542:37)
    at click (file:///home/runner/work/opengame/opengame/tests/transcript-browser.mjs:96:30)
    at async file:///home/runner/work/opengame/opengame/tests/transcript-browser.mjs:483:3
Node.js v26.11.1
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opengame!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
