<!-- dark-draft: webiny/webiny-js -->
<!-- draft-state: ready -->
# Upstream issue draft: webiny/webiny-js

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webiny/webiny-js/issues/new
- **Stars:** 8054 · **Generated:** 2026-12-24T12:38:57.998Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on next ("Rebuild Global Cache ("dev" branch)", "Push", "Record E2E replay steps")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `next` have been dark recently. Details below, in case they're useful:

### Rebuild Global Cache ("dev" branch) (`.github/workflows/rebuildGlobalCacheDev.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/51505480469 — dark (conclusion: `failure`), 2026-12-24 04:01 UTC
- Dark since: 2026-10-10 04:04 UTC (first run of the current streak)
- Job / step: `Cache dependencies and packages` → `Run actions/checkout@fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09`
- Likely cause: The process '/usr/bin/git' failed with exit code 1

<details><summary>End of the job log</summary>

```
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/runner/work/webiny-js/webiny-js/dev/.git/
The process '/usr/bin/git' failed with exit code 1
Waiting 12 seconds before trying again
The process '/usr/bin/git' failed with exit code 1
Waiting 14 seconds before trying again
##[error]The process '/usr/bin/git' failed with exit code 1
```

</details>

### Push (`.github/workflows/push.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/51490272410 — dark (conclusion: `failure`), 2026-12-24 02:18 UTC
- Dark since: 2026-12-11 20:27 UTC (first run of the current streak)
- Job / step: `[PG,SQL] workflows (2/4)` → `Run tests`
- Likely cause: TestingLibraryElementError: Unable to find an accessible element with the role "tab" and name "General, 2 errors" (v6/packages/workflows/src/admin/editor/presentation/stepDrawer/StepDrawer.chrome.test.tsx:281)

<details><summary>End of the job log</summary>

```
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[12/12]⎯
 Test Files  1 failed | 100 passed (101)
      Tests  12 failed | 1410 passed (1422)
   Start at  02:26:40
   Duration  398.48s (setup 73%, tests 10%, transform 7%, environment 5%, import 5%)
    Isolate  101 workers spawned · ~262ms startup each (spawn + environment, per file)
             at least ~26.22s faster with isolate: false — reuses workers across files instead of one per file
##[error]TestingLibraryElementError: Unable to find an accessible element with the role "tab"
```

</details>

### Record E2E replay steps (`.github/workflows/recordReplayCache.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/51487584133 — dark (conclusion: `failure`), 2026-12-24 02:01 UTC
- Dark since: 2026-12-24 02:01 UTC (first run of the current streak)
- Job / step: `Record - Standalone (Postgres, WCP)` → `AI E2E - run tests`
- Likely cause: ASSERTION_FAILED: expected [["title","text"],["priceprice","number"]] to equal [["title","text"],["price","number"]]

<details><summary>End of the job log</summary>

```
   Duration  301.79s (5m 2s)
     Traces  .e2e/results/ (9 pages, trace.md in each test's directory)
      JUnit  .e2e/junit.xml
   Markdown  .e2e/summary.md
     Failed  ×  admin  tests/cms/models/modelLifecycle.e2e.ts:199 > a content model is created, edited and deleted > the saved model keeps its fields after a reload
               ASSERTION_FAILED: expected [["title","text"],["priceprice","number"]] to equal [["title","text"],["price","number"]]
               trace .e2e/results/modellifecycle-a-content-model-is-created-6f74b8933cd27e1a/trace.md
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webiny-js!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
