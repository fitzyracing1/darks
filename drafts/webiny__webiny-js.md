<!-- dark-draft: webiny/webiny-js -->
<!-- draft-state: ready -->
# Upstream issue draft: webiny/webiny-js

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webiny/webiny-js/issues/new
- **Stars:** 8062 · **Generated:** 2026-12-08T12:45:02.939Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Rebuild Global Cache ("dev" branch)" workflow failing on next since 2026-10-10
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Rebuild Global Cache ("dev" branch)** workflow (`.github/workflows/rebuildGlobalCacheDev.yml`) on `next` has been failing since 2026-10-10. Here is what I saw, in case it's useful:

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/47983403603 — dark (conclusion: `failure`), 2026-12-08 04:02 UTC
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

If this is already known or expected, feel free to close. Thanks for maintaining webiny-js!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
