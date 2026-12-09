<!-- dark-draft: apify/apify-mcp-server -->
<!-- draft-state: ready -->
# Upstream issue draft: apify/apify-mcp-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/apify/apify-mcp-server/issues/new
- **Stars:** 19932 · **Generated:** 2026-12-09T06:53:56.685Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI (master evals)" workflow getting cancelled on master since 2026-12-08
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI (master evals)** workflow (`.github/workflows/on_master_evals.yaml`) on `master` has been getting cancelled since 2026-12-08. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/apify/apify-mcp-server/actions/runs/48171825852 — dark (conclusion: `cancelled`), 2026-12-08 22:01 UTC
- Dark since: 2026-12-08 22:01 UTC (first run of the current streak)
- Job / step: `MCP agent evaluations (pr) / MCP agent evaluations (pr)`
- Likely cause: run cancelled in job "MCP agent evaluations (pr) / MCP agent evaluations (pr)"

If this is already known or expected, feel free to close. Thanks for maintaining apify-mcp-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
