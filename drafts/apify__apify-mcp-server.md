<!-- dark-draft: apify/apify-mcp-server -->
<!-- draft-state: ready -->
# Upstream issue draft: apify/apify-mcp-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/apify/apify-mcp-server/issues/new
- **Stars:** 19309 · **Generated:** 2026-12-05T00:54:11.061Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI (master)" workflow failing on master since 2026-12-04
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI (master)** workflow (`.github/workflows/on_master.yaml`) on `master` has been failing since 2026-12-04. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/apify/apify-mcp-server/actions/runs/47425628914 — dark (conclusion: `failure`), 2026-12-04 21:08 UTC
- Dark since: 2026-12-04 21:08 UTC (first run of the current streak)
- Job / step: `Publish to NPM` → `Execute publish workflow`
- Likely cause: Not Found

<details><summary>End of the job log</summary>

```
🏃 Execute Workflow Action vundefined
🔎 Found workflow, id: 238928762, name: Publish to NPM, path: .github/workflows/manual_publish_to_npm.yaml
🚀 Calling GitHub API to dispatch workflow...
[@octokit/request] "POST https://api.github.com/repos/apify/apify-mcp-server/actions/workflows/238928762/dispatches" is deprecated. It is scheduled to be removed on Fri, 10 Mar 2028 00:00:00 GMT. See https://docs.github…
⏳ Waiting for workflow run to start...
✅ Workflow run started: https://github.com/apify/apify-mcp-server/actions/runs/47426044468
⏳ Waiting for workflow run to complete...
##[error]Not Found
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining apify-mcp-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
