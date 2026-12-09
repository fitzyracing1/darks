<!-- dark-draft: webiny/webiny-js -->
<!-- draft-state: ready -->
# Upstream issue draft: webiny/webiny-js

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webiny/webiny-js/issues/new
- **Stars:** 8061 · **Generated:** 2026-12-09T12:47:44.899Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on next ("Rebuild Global Cache ("dev" branch)", "Push", "Record E2E replay steps")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `next` have been dark recently. Details below, in case they're useful:

### Rebuild Global Cache ("dev" branch) (`.github/workflows/rebuildGlobalCacheDev.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/48225421350 — dark (conclusion: `failure`), 2026-12-09 04:02 UTC
- Dark since: 2026-10-10 04:04 UTC (first run of the current streak)
- Job / step: `Cache dependencies and packages` → `Run actions/checkout@fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09`
- Likely cause: The process '/usr/bin/git' failed with exit code 1

<details><summary>End of the job log</summary>

```
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/runner/work/webiny-js/webiny-js/dev/.git/
The process '/usr/bin/git' failed with exit code 1
Waiting 10 seconds before trying again
The process '/usr/bin/git' failed with exit code 1
Waiting 12 seconds before trying again
##[error]The process '/usr/bin/git' failed with exit code 1
```

</details>

### Push (`.github/workflows/push.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/48297394085 — dark (conclusion: `cancelled`), 2026-12-09 12:01 UTC
- Dark since: 2026-12-08 14:11 UTC (first run of the current streak)
- Likely cause: run cancelled

### Record E2E replay steps (`.github/workflows/recordReplayCache.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/48209660567 — dark (conclusion: `failure`), 2026-12-09 02:01 UTC
- Dark since: 2026-12-09 02:01 UTC (first run of the current streak)
- Job / step: `Record - Standalone (SQLite, WCP)` → `AI E2E - run tests`
- Likely cause: ASSERTION_FAILED: expect.toBeVisible failed

<details><summary>End of the job log</summary>

```
               trace .e2e/results/reviewlifecycle-a-review-runs-from-request-to-d13318ff3db382df/trace.md
             ×  admin  tests/workflows/reviewList.e2e.ts:80 > the Content Reviews list shows each person their reviews > the author finds the request under Requested by me
               ERROR: review operation failed: Unknown argument "title" on field "CmsMutation.requestCmsEntryReview".
               trace .e2e/results/reviewlist-the-content-reviews-list-shows-96da06c9c40d2670/trace.md
             ×  admin  tests/workflows/workflowEditor.e2e.ts:209 > a workflow is built and deleted in the editor > the saved workflow keeps its steps after a reload
               ASSERTION_FAILED: expect.toBeVisible failed
               trace .e2e/results/workfloweditor-a-workflow-is-built-and-deleted-e1a00aad597b63a1/trace.md
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webiny-js!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
