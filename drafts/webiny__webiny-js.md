<!-- dark-draft: webiny/webiny-js -->
<!-- draft-state: ready -->
# Upstream issue draft: webiny/webiny-js

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webiny/webiny-js/issues/new
- **Stars:** 8058 · **Generated:** 2026-12-14T12:47:07.984Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on next ("Rebuild Global Cache ("dev" branch)", "Push")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `next` have been dark recently. Details below, in case they're useful:

### Rebuild Global Cache ("dev" branch) (`.github/workflows/rebuildGlobalCacheDev.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/49209476422 — dark (conclusion: `failure`), 2026-12-14 04:02 UTC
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
Waiting 18 seconds before trying again
##[error]The process '/usr/bin/git' failed with exit code 1
```

</details>

### Push (`.github/workflows/push.yml`)

- Latest run on `next`: https://github.com/webiny/webiny-js/actions/runs/49282637731 — dark (conclusion: `failure`), 2026-12-14 12:08 UTC
- Dark since: 2026-12-11 20:27 UTC (first run of the current streak)
- Job / step: `Static code analysis` → `Check code formatting`
- Likely cause: ➤ YN0007: │ better-sqlite3@npm:13.2.0 must be built because it never has been before or the last one failed

<details><summary>End of the job log</summary>

```
skills/repo-skills/review/domain-objects/SKILL.md (0ms)
skills/repo-skills/review/performance/SKILL.md (0ms)
skills/repo-skills/review/security/SKILL.md (0ms)
skills/repo-skills/review/tests/SKILL.md (0ms)
skills/repo-skills/review/webiny-standards/SKILL.md (0ms)
Format issues found in above 7 files. Run without `--check` to fix.
Finished in 2410ms on 19944 files using 4 threads.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webiny-js!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
