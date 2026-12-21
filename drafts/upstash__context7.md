<!-- dark-draft: upstash/context7 -->
<!-- draft-state: ready -->
# Upstream issue draft: upstash/context7

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/upstash/context7/issues/new
- **Stars:** 66779 · **Generated:** 2026-12-21T18:37:09.029Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Test" workflow failing on master since 2026-12-21
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Test** workflow (`.github/workflows/test.yml`) on `master` has been failing since 2026-12-21. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/upstash/context7/actions/runs/50832467558 — dark (conclusion: `failure`), 2026-12-21 15:19 UTC
- Dark since: 2026-12-21 14:55 UTC (first run of the current streak)
- Job / step: `test` → `Test`
- Likely cause: ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL  @upstash/context7-mcp@4.9.15 test: 'pnpm exec vitest run'

<details><summary>End of the job log</summary>

```
packages/mcp test:    Duration  26.94s (tests 81%, import 14%, transform 5%)
packages/mcp test: ::error file=/home/runner/work/context7/context7/packages/mcp/test/code-task.test.ts,title=test/code-task.test.ts > getCodeTask > respects the throttle delay and stops if it outlasts the task,line=332…
packages/mcp test: Failed
/home/runner/work/context7/context7/packages/mcp:
 ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL  @upstash/context7-mcp@4.9.15 test: `pnpm exec vitest run`
Exit status 1
 ELIFECYCLE  Test failed. See above for more details.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining context7!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
