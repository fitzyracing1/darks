<!-- dark-draft: github/github-mcp-server -->
<!-- draft-state: ready -->
# Upstream issue draft: github/github-mcp-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/github/github-mcp-server/issues/new
- **Stars:** 35587 · **Generated:** 2026-12-27T12:38:10.107Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Docker" workflow failing on main since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Docker** workflow (`.github/workflows/docker-publish.yml`) on `main` has been failing since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/github/github-mcp-server/actions/runs/52033256423 — dark (conclusion: `failure`), 2026-12-27 00:43 UTC
- Dark since: 2026-12-25 00:42 UTC (first run of the current streak)
- Job / step: `build` → `Build and push Docker image`
- Likely cause: buildx failed with: failed to build: failed to solve: failed to compute cache key: failed to copy: GET https://productionresultssa14.blob.core.windows.net/actions-cache/0e1-1755247858

<details><summary>End of the job log</summary>

```
--------------------------------------------------------------------------------
﻿<?xml version="1.0" encoding="utf-8"?><Error><Code>BlobNotFound</Code><Message>The specified blob does not exist.
RequestId:bd087271-101e-0012-1f9b-95b36d000000
Time:2026-12-27T00:44:34.8735488Z</Message></Error>
--------------------------------------------------------------------------------
builder-3a6ab9e6-bf61-4851-8211-eb4ef41d7c6a/builder-3a6ab9e6-bf61-4851-8211-eb4ef41d7c6a0/r7en6qlksqqi4ml06yypttosd
Build summary supported!
##[error]buildx failed with: failed to build: failed to solve: failed to compute cache key: failed to copy: GET https://productionresultssa14.blob.core.windows.net/actions-cache/0e1-1755247858
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining github-mcp-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
