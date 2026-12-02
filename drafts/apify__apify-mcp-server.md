<!-- dark-draft: apify/apify-mcp-server -->
<!-- draft-state: ready -->
# Upstream issue draft: apify/apify-mcp-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/apify/apify-mcp-server/issues/new
- **Stars:** 18899 · **Generated:** 2026-12-02T12:54:34.382Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI (master)" workflow failing on master since 2026-11-26
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI (master)** workflow (`.github/workflows/on_master.yaml`) on `master` has been failing since 2026-11-26. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/apify/apify-mcp-server/actions/runs/46875727638 — dark (conclusion: `failure`), 2026-12-02 11:53 UTC
- Dark since: 2026-11-26 14:40 UTC (first run of the current streak)
- Job / step: `Integration tests / Integration tests` → `Integration tests`
- Likely cause: Tests  2 failed | 486 passed | 33 skipped (521)

<details><summary>End of the job log</summary>

```
 ❯ Timeout.timeoutHandler node_modules/.pnpm/@modelcontextprotocol+sdk@1.32.1_zod@4.6.7/node_modules/@modelcontextprotocol/sdk/src/shared/protocol.ts:1249:57
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/4]⎯
 Test Files  2 failed | 2 passed (4)
      Tests  2 failed | 486 passed | 33 skipped (521)
   Start at  11:54:30
   Duration  206.29s (transform 3.59s, setup 0ms, import 11.90s, tests 454.64s, environment 1ms)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining apify-mcp-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
