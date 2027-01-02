<!-- dark-draft: googleapis/mcp-toolbox -->
<!-- draft-state: ready -->
# Upstream issue draft: googleapis/mcp-toolbox

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/googleapis/mcp-toolbox/issues/new
- **Stars:** 17412 · **Generated:** 2027-01-02T00:47:09.018Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Schedule Reporter" workflow failing on main since 2027-01-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Schedule Reporter** workflow (`.github/workflows/schedule_reporter.yml`) on `main` has been failing since 2027-01-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/googleapis/mcp-toolbox/actions/runs/53099380161 — dark (conclusion: `failure`), 2027-01-01 06:16 UTC
- Dark since: 2027-01-01 06:16 UTC (first run of the current streak)
- Job / step: `run_reporter / report` → `Run actions/github-script@3a2844b7e9c422d3c10d287c895573f7108da1b3`
- Likely cause: Unhandled error: HttpError: Validation Failed: {"value":"periodic-failure","resource":"Label","field":"name","code":"invalid"} - https://docs.github.com/rest/issues/issues#create-an-issue

<details><summary>End of the job log</summary>

```
      errors: [Array],
      documentation_url: 'https://docs.github.com/rest/issues/issues#create-an-issue',
      status: '422'
    }
  },
  [cause]: undefined
}
##[error]Unhandled error: HttpError: Validation Failed: {"value":"periodic-failure","resource":"Label","field":"name","code":"invalid"} - https://docs.github.com/rest/issues/issues#create-an-issue
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining mcp-toolbox!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
