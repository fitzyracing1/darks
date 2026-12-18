<!-- dark-draft: webiny/webiny-js -->
<!-- draft-state: ready -->
# Upstream issue draft: webiny/webiny-js

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webiny/webiny-js/issues/new
- **Stars:** 8054 · **Generated:** 2026-12-18T00:47:50.478Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on next ("Rebuild Global Cache ("dev" branch)", "Push")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `next` have been dark recently. Details below, in case they're useful:

### Rebuild Global Cache ("dev" branch) (`.github/workflows/rebuildGlobalCacheDev.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/49972382139 — dark (conclusion: `failure`), 2026-12-17 04:01 UTC
- Dark since: 2026-10-10 04:04 UTC (first run of the current streak)
- Job / step: `Cache dependencies and packages` → `Run actions/checkout@fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09`
- Likely cause: The process '/usr/bin/git' failed with exit code 1

<details><summary>End of the job log</summary>

```
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/runner/work/webiny-js/webiny-js/dev/.git/
The process '/usr/bin/git' failed with exit code 1
Waiting 14 seconds before trying again
The process '/usr/bin/git' failed with exit code 1
Waiting 14 seconds before trying again
##[error]The process '/usr/bin/git' failed with exit code 1
```

</details>

### Push (`.github/workflows/push.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/50121754094 — dark (conclusion: `failure`), 2026-12-17 18:05 UTC
- Dark since: 2026-12-11 20:27 UTC (first run of the current streak)
- Job / step: `[SQL] workflows (2/4)` → `Run tests`
- Likely cause: TestingLibraryElementError: Unable to find an accessible element with the role "tab" and name "General, 2 errors" (v6/packages/workflows/src/admin/editor/presentation/stepDrawer/StepDrawer.chrome.test.tsx:281)

<details><summary>End of the job log</summary>

```
      Tests  12 failed | 1410 passed (1422)
   Start at  18:11:04
  strong:
   Duration  306.92s (setup 64%, transform 12%, environment 9%, import 8%, tests 6%)
    Isolate  101 workers spawned · ~356ms startup each (spawn + environment, per file)
  Name "":
             at least ~35.64s faster with isolate: false — reuses workers across files instead of one per file
##[error]TestingLibraryElementError: Unable to find an accessible element with the role "tab"
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webiny-js!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
