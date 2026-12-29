<!-- dark-draft: github/github-mcp-server -->
<!-- draft-state: ready -->
# Upstream issue draft: github/github-mcp-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/github/github-mcp-server/issues/new
- **Stars:** 35623 · **Generated:** 2026-12-29T01:00:23.114Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Docker" workflow failing on main since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Docker** workflow (`.github/workflows/docker-publish.yml`) on `main` has been failing since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/github/github-mcp-server/actions/runs/52420425623 — dark (conclusion: `failure`), 2026-12-29 00:52 UTC
- Dark since: 2026-12-25 00:42 UTC (first run of the current streak)
- Job / step: `build` → `Build and push Docker image`
- Likely cause: buildx failed with: failed to build: failed to solve: failed to compute cache key: failed to copy: GET https://productionresultssa14.blob.core.windows.net/actions-cache/0e1-1755247858

<details><summary>End of the job log</summary>

```
--------------------------------------------------------------------------------
﻿<?xml version="1.0" encoding="utf-8"?><Error><Code>BlobNotFound</Code><Message>The specified blob does not exist.
RequestId:da93dfbf-001e-006d-0d2e-975cdf000000
Time:2026-12-29T00:53:01.8316531Z</Message></Error>
--------------------------------------------------------------------------------
builder-66352e3e-5b9c-4727-9b29-a04deea8ce71/builder-66352e3e-5b9c-4727-9b29-a04deea8ce710/zsnym39h66zwaskpgao0hzkhs
Build summary supported!
##[error]buildx failed with: failed to build: failed to solve: failed to compute cache key: failed to copy: GET https://productionresultssa14.blob.core.windows.net/actions-cache/0e1-1755247858
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining github-mcp-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
