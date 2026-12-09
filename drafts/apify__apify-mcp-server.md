<!-- dark-draft: apify/apify-mcp-server -->
<!-- draft-state: ready -->
# Upstream issue draft: apify/apify-mcp-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/apify/apify-mcp-server/issues/new
- **Stars:** 20049 · **Generated:** 2026-12-09T18:39:51.195Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI (master)" workflow failing on master since 2026-12-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI (master)** workflow (`.github/workflows/on_master.yaml`) on `master` has been failing since 2026-12-09. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/apify/apify-mcp-server/actions/runs/48299628025 — dark (conclusion: `failure`), 2026-12-09 12:15 UTC
- Dark since: 2026-12-09 12:15 UTC (first run of the current streak)
- Job / step: `Integration tests / Conformance tests / Conformance tests` → `Conformance tests`
- Likely cause: Unexpected failures detected: these scenarios are not in your expected-failures baseline.

<details><summary>End of the job log</summary>

```
  ~ prompts-get-embedded-resource
  ~ prompts-get-with-image
Unexpected failures (not in baseline):
  ✗ server-initialize
Unexpected failures detected: these scenarios are not in your expected-failures baseline.
[sdk] Stopping server
[ELIFECYCLE] Command failed with exit code 1.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining apify-mcp-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
