<!-- dark-draft: webiny/webiny-js -->
<!-- draft-state: ready -->
# Upstream issue draft: webiny/webiny-js

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webiny/webiny-js/issues/new
- **Stars:** 8062 · **Generated:** 2026-12-03T12:53:43.056Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on next ("Rebuild Global Cache ("dev" branch)", "Record E2E replay steps", "Push")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `next` have been dark recently. Details below, in case they're useful:

### Rebuild Global Cache ("dev" branch) (`.github/workflows/rebuildGlobalCacheDev.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/47032268347 — dark (conclusion: `failure`), 2026-12-03 04:02 UTC
- Dark since: 2026-10-10 04:04 UTC (first run of the current streak)
- Job / step: `Cache dependencies and packages` → `Run actions/checkout@fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09`
- Likely cause: The process '/usr/bin/git' failed with exit code 1

<details><summary>End of the job log</summary>

```
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/runner/work/webiny-js/webiny-js/dev/.git/
The process '/usr/bin/git' failed with exit code 1
Waiting 17 seconds before trying again
The process '/usr/bin/git' failed with exit code 1
Waiting 11 seconds before trying again
##[error]The process '/usr/bin/git' failed with exit code 1
```

</details>

### Record E2E replay steps (`.github/workflows/recordReplayCache.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/47016750984 — dark (conclusion: `failure`), 2026-12-03 02:04 UTC
- Dark since: 2026-11-04 02:01 UTC (first run of the current streak)
- Job / step: `Record - Standalone (Postgres, WCP)` → `AI E2E - run tests`
- Likely cause: ASSERTION_FAILED: expected "draft" to be "published"

<details><summary>End of the job log</summary>

```
   Markdown  .e2e/summary.md
     Failed  ×  admin  tests/cms/models/modelValidation.e2e.ts:46 > the New model dialog refuses an incomplete or duplicate model > an API name another model has is refused
               ACTION_FAILED: operation timed out in browser.waitForResponse /\/cms\/manage/
               trace .e2e/results/modelvalidation-the-new-model-dialog-refuses-an-d83b38199323ef68/trace.md
             ×  admin  tests/workflows/forcePublish.e2e.ts:115 > a listed user force publishes an in-review entry > the listed author force publishes the entry in review
               ASSERTION_FAILED: expected "draft" to be "published"
               trace .e2e/results/forcepublish-a-listed-user-force-publishes-an-53e5cc274a5cc09a/trace.md
##[error]Process completed with exit code 1.
```

</details>

### Push (`.github/workflows/push.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/47106144152 — dark (conclusion: `cancelled`), 2026-12-03 12:29 UTC
- Dark since: 2026-11-20 14:34 UTC (first run of the current streak)
- Job / step: `E2E - Publish to Verdaccio` → `Version and publish to Verdaccio`
- Likely cause: Canceling since a higher priority waiting request for push-refs/heads/next exists

<details><summary>End of the job log</summary>

```
webiny info: Published @webiny/tenant-manager
webiny info: Published @webiny/webhooks
webiny info: Published webiny
webiny info: Published @webiny/website-builder-vue
webiny info: Published @webiny/website-builder-sdk
webiny info: Packages were published to NPM under local-npm dist-tag, with version 0.0.0-local-npm.8932ce85
webiny success: Release process has finished successfully!
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webiny-js!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
