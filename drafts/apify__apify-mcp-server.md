<!-- dark-draft: apify/apify-mcp-server -->
<!-- draft-state: ready -->
# Upstream issue draft: apify/apify-mcp-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/apify/apify-mcp-server/issues/new
- **Stars:** 18855 · **Generated:** 2026-12-02T06:59:43.589Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI (master)" workflow failing on master since 2026-11-26
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI (master)** workflow (`.github/workflows/on_master.yaml`) on `master` has been failing since 2026-11-26. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/apify/apify-mcp-server/actions/runs/46748594672 — dark (conclusion: `failure`), 2026-12-01 21:25 UTC
- Dark since: 2026-11-26 14:40 UTC (first run of the current streak)
- Job / step: `Integration tests / Integration tests` → `Integration tests`
- Likely cause: Tests  1 failed | 487 passed | 33 skipped (521)

<details><summary>End of the job log</summary>

```
 ❯ Timeout.timeoutHandler node_modules/.pnpm/@modelcontextprotocol+client@2.3.1/node_modules/@modelcontextprotocol/core-internal/src/shared/protocol.ts:1583:48
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/2]⎯
 Test Files  1 failed | 3 passed (4)
      Tests  1 failed | 487 passed | 33 skipped (521)
   Start at  21:25:31
   Duration  153.50s (transform 2.73s, setup 0ms, import 7.79s, tests 356.59s, environment 0ms)
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining apify-mcp-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
