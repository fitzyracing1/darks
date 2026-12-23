<!-- dark-draft: webiny/webiny-js -->
<!-- draft-state: ready -->
# Upstream issue draft: webiny/webiny-js

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webiny/webiny-js/issues/new
- **Stars:** 8055 · **Generated:** 2026-12-23T12:39:44.453Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on next ("Rebuild Global Cache ("dev" branch)", "Push")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `next` have been dark recently. Details below, in case they're useful:

### Rebuild Global Cache ("dev" branch) (`.github/workflows/rebuildGlobalCacheDev.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/51243104519 — dark (conclusion: `failure`), 2026-12-23 04:02 UTC
- Dark since: 2026-10-10 04:04 UTC (first run of the current streak)
- Job / step: `Cache dependencies and packages` → `Run actions/checkout@fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09`
- Likely cause: The process '/usr/bin/git' failed with exit code 1

<details><summary>End of the job log</summary>

```
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/runner/work/webiny-js/webiny-js/dev/.git/
The process '/usr/bin/git' failed with exit code 1
Waiting 20 seconds before trying again
The process '/usr/bin/git' failed with exit code 1
Waiting 12 seconds before trying again
##[error]The process '/usr/bin/git' failed with exit code 1
```

</details>

### Push (`.github/workflows/push.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/51326485547 — dark (conclusion: `failure`), 2026-12-23 11:58 UTC
- Dark since: 2026-12-11 20:27 UTC (first run of the current streak)
- Job / step: `[PG,SQL] workflows (4/4)` → `Run tests`
- Likely cause: TestingLibraryElementError: Unable to find an accessible element with the role "tab" and name '/Test routing/' (v6/packages/workflows/src/admin/editor/presentation/stepDrawer/StepDrawer.people.test.tsx:166)

<details><summary>End of the job log</summary>

```
 ❯ node_modules/@testing-library/react/dist/act-compat.js:47:24
 ❯ process.env.NODE_ENV.exports.act node_modules/react/cjs/react.development.js:890:22
    Isolate  100 workers spawned · ~376ms startup each (spawn + environment, per file)
             at least ~37.27s faster with isolate: false — reuses workers across files instead of one per file
 ❯ Proxy.<anonymous> node_modules/@testing-library/react/dist/act-compat.js:46:25
 ❯ activateTab packages/workflows/src/admin/editor/presentation/stepDrawer/StepDrawer.people.test.tsx:165:5
 ❯ packages/workflows/src/admin/editor/presentation/stepDrawer/StepDrawer.people.test.tsx:194:9
##[error]TestingLibraryElementError: Unable to find an accessible element with the role "tab" and name `/General/`
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webiny-js!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
