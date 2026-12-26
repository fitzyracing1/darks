<!-- dark-draft: czlonkowski/n8n-mcp -->
<!-- draft-state: ready -->
# Upstream issue draft: czlonkowski/n8n-mcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/czlonkowski/n8n-mcp/issues/new
- **Stars:** 23456 · **Generated:** 2026-12-26T06:41:59.733Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "Test Suite" workflow getting cancelled on main since 2026-12-23
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Test Suite** workflow (`.github/workflows/test.yml`) on `main` has been getting cancelled since 2026-12-23. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/czlonkowski/n8n-mcp/actions/runs/51315587474 — dark (conclusion: `cancelled`), 2026-12-23 11:00 UTC
- Dark since: 2026-12-23 11:00 UTC (first run of the current streak)
- Job / step: `test` → `Run linting`
- Likely cause: The job has exceeded the maximum execution time of 15m0s

<details><summary>End of the job log</summary>

```
debug - 2026-12-23 11:15:19,835 -- Upload request to Codecov complete. --- {"response": {"raw_upload_location": "https://storage.googleapis.com/codecov-production/shelter/github/czlonkowski%3A%3A%3A%3An8n-mcp/b633d40045…
info - 2026-12-23 11:15:19,836 -- Sending upload (328759 bytes) to storage
info - 2026-12-23 11:15:20,192 -- Upload queued for processing complete
debug - 2026-12-23 11:15:20,193 -- Upload queued for processing result --- {"result": "RequestResult(error=None, warnings=[], status_code=200, text='')"}
##[end-action id=__codecov_codecov-action.__run_8;outcome=success;conclusion=success;duration_ms=7008]
> n8n-mcp@2.109.0 lint
> tsc --noEmit
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining n8n-mcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
