<!-- dark-draft: webiny/webiny-js -->
<!-- draft-state: ready -->
# Upstream issue draft: webiny/webiny-js

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webiny/webiny-js/issues/new
- **Stars:** 8056 · **Generated:** 2026-12-22T18:36:40.640Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on next ("Rebuild Global Cache ("dev" branch)", "Push")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `next` have been dark recently. Details below, in case they're useful:

### Rebuild Global Cache ("dev" branch) (`.github/workflows/rebuildGlobalCacheDev.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/50968321255 — dark (conclusion: `failure`), 2026-12-22 04:01 UTC
- Dark since: 2026-10-10 04:04 UTC (first run of the current streak)
- Job / step: `Cache dependencies and packages` → `Run actions/checkout@fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09`
- Likely cause: The process '/usr/bin/git' failed with exit code 1

<details><summary>End of the job log</summary>

```
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/runner/work/webiny-js/webiny-js/dev/.git/
The process '/usr/bin/git' failed with exit code 1
Waiting 18 seconds before trying again
The process '/usr/bin/git' failed with exit code 1
Waiting 11 seconds before trying again
##[error]The process '/usr/bin/git' failed with exit code 1
```

</details>

### Push (`.github/workflows/push.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/50952284998 — dark (conclusion: `failure`), 2026-12-22 02:15 UTC
- Dark since: 2026-12-11 20:27 UTC (first run of the current streak)
- Job / step: `[SQL] workflows (4/4)` → `Run tests`
- Likely cause: TestingLibraryElementError: Unable to find an accessible element with the role "tab" and name '/Test routing/' (v6/packages/workflows/src/admin/editor/presentation/stepDrawer/StepDrawer.people.test.tsx:166)

<details><summary>End of the job log</summary>

```
 ❯ packages/workflows/src/admin/editor/presentation/stepDrawer/StepDrawer.people.test.tsx:268:9
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[6/6]⎯
      Tests  6 failed | 1327 passed (1333)
   Start at  02:22:29
   Duration  254.20s (setup 68%, transform 11%, environment 9%, import 7%, tests 5%)
    Isolate  100 workers spawned · ~293ms startup each (spawn + environment, per file)
             at least ~29.03s faster with isolate: false — reuses workers across files instead of one per file
##[error]TestingLibraryElementError: Unable to find an accessible element with the role "tab" and name `/General/`
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webiny-js!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
