<!-- dark-draft: apify/apify-mcp-server -->
<!-- draft-state: ready -->
# Upstream issue draft: apify/apify-mcp-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/apify/apify-mcp-server/issues/new
- **Stars:** 18658 · **Generated:** 2026-12-01T07:00:37.107Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI (master)" workflow failing on master since 2026-11-26
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI (master)** workflow (`.github/workflows/on_master.yaml`) on `master` has been failing since 2026-11-26. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/apify/apify-mcp-server/actions/runs/46456319917 — dark (conclusion: `failure`), 2026-11-30 15:57 UTC
- Dark since: 2026-11-26 14:40 UTC (first run of the current streak)
- Job / step: `Update pre-release metadata / Update changelog` → `Commit changes`
- Likely cause: Unhandled error: GraphqlResponseError: Request failed due to following response errors:

<details><summary>End of the job log</summary>

```
        '\n' +
        'Changes must be made through a pull request.\n' +
        '\n'
    }
  ],
  data: { createCommitOnBranch: null }
}
##[error]Unhandled error: GraphqlResponseError: Request failed due to following response errors:
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining apify-mcp-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
