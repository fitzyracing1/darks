<!-- dark-draft: webiny/webiny-js -->
<!-- draft-state: ready -->
# Upstream issue draft: webiny/webiny-js

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webiny/webiny-js/issues/new
- **Stars:** 8054 · **Generated:** 2026-12-18T12:38:32.097Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on next ("Rebuild Global Cache ("dev" branch)", "Push")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `next` have been dark recently. Details below, in case they're useful:

### Rebuild Global Cache ("dev" branch) (`.github/workflows/rebuildGlobalCacheDev.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/50221558538 — dark (conclusion: `failure`), 2026-12-18 04:01 UTC
- Dark since: 2026-10-10 04:04 UTC (first run of the current streak)
- Job / step: `Cache dependencies and packages` → `Run actions/checkout@fbc6f3992d24b796d5a048ff273f7fcc4a7b6c09`
- Likely cause: The process '/usr/bin/git' failed with exit code 1

<details><summary>End of the job log</summary>

```
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/runner/work/webiny-js/webiny-js/dev/.git/
The process '/usr/bin/git' failed with exit code 1
Waiting 16 seconds before trying again
The process '/usr/bin/git' failed with exit code 1
Waiting 20 seconds before trying again
##[error]The process '/usr/bin/git' failed with exit code 1
```

</details>

### Push (`.github/workflows/push.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/50292503245 — dark (conclusion: `cancelled`), 2026-12-18 12:10 UTC
- Dark since: 2026-12-11 20:27 UTC (first run of the current streak)
- Job / step: `Static code analysis (TypeScript)` → `Run actions/cache@caa296126883cff596d87d8935842f9db880ef25`
- Likely cause: Canceling since a higher priority waiting request for push-refs/heads/next exists

<details><summary>End of the job log</summary>

```
Switched to a new branch 'next'
branch 'next' set up to track 'origin/next'.
df1ad022ffa9d3e862ace6c1a7e340c6ecbf9469
Cache hit for: yarn-Linux-f663fc2858f3153686edd0cd4e122dfd3b384997f990150c2e8ba196298c2cfa
Received 134217728 of 822067829 (16.3%), 128.0 MBs/sec
Received 390070272 of 822067829 (47.4%), 185.9 MBs/sec
Received 603979776 of 822067829 (73.5%), 191.9 MBs/sec
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webiny-js!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
