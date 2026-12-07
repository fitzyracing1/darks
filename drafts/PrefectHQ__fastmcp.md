<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 28887 · **Generated:** 2026-12-07T06:57:43.839Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Downstream smoke", "PBT campaign")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Downstream smoke (`.github/workflows/run-downstream-smoke.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/47736412158 — dark (conclusion: `failure`), 2026-12-07 02:33 UTC
- Dark since: 2026-12-05 02:31 UTC (first run of the current streak)
- Job / step: `pydantic-ai smoke` → `Resolve pydantic-ai environment`
- Likely cause: and pydantic-ai-slim[mcp]>=2.79.0 depends on fastmcp-slim[client]>=3.3.0,<4.2.6, we can conclude that pydantic-ai-slim[mcp]>=2.79.0 cannot be used.

<details><summary>End of the job log</summary>

```
Download artifact has finished successfully
error: No solution found when resolving `--with` dependencies
  cause: Because only the following versions of fastmcp-slim[client] are available:
             fastmcp-slim[client]<3.3.0
             fastmcp-slim[client]>=4.2.6
         and pydantic-ai-slim[mcp]>=2.79.0 depends on fastmcp-slim[client]>=3.3.0,<4.2.6, we can conclude that pydantic-ai-slim[mcp]>=2.79.0 cannot be used.
         And because you require pydantic-ai-slim[mcp]==2.79.0, we can conclude that your requirements are unsatisfiable.
##[error]Process completed with exit code 1.
```

</details>

### PBT campaign (`.github/workflows/pbt-campaign.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/47622325211 — dark (conclusion: `cancelled`), 2026-12-06 07:19 UTC
- Dark since: 2026-12-05 07:20 UTC (first run of the current streak)
- Job / step: `campaign` → `Hunt`
- Likely cause: The job has exceeded the maximum execution time of 20m0s

<details><summary>End of the job log</summary>

```
 + watchfiles==1.2.0
 + wcwidth==0.8.2
 + websockets==16.1.1
##[end-action id=__self.__run;outcome=success;conclusion=success;duration_ms=3687]
Cache not found for input keys: pbt-db-47622325211-1, pbt-db-
bringing up nodes...
bringing up nodes...
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
