<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 28892 · **Generated:** 2026-12-07T18:41:48.851Z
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

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/47891447929 — dark (conclusion: `failure`), 2026-12-07 18:30 UTC
- Dark since: 2026-12-05 02:31 UTC (first run of the current streak)
- Job / step: `Phoenix test suite` → `Run Phoenix's MCP tests`
- Likely cause: 5 failed, 2313 passed, 508 skipped, 81 warnings in 47.95s

<details><summary>End of the job log</summary>

```
SKIPPED [3] unit/server/test_anonymous_cors.py:67: Skipping Postgres tests (--db sqlite)
FAILED unit/server/agents/capabilities/test_phoenix_mcp.py::TestLifespanStateReachesV1::test_dispatch_injects_the_published_lifespan_state - pydantic_ai.exceptions.ModelRetry: Error calling tool 'read_marker_v1_marker_g…
FAILED unit/server/agents/capabilities/test_phoenix_mcp.py::TestPrincipalPropagation::test_bound_principal_reaches_the_v1_dispatch - pydantic_ai.exceptions.ModelRetry: Error calling tool 'whoami_v1_whoami_get': get_logg…
FAILED unit/server/agents/capabilities/test_phoenix_mcp.py::TestPrincipalPropagation::test_without_a_principal_the_dispatch_carries_none - pydantic_ai.exceptions.ModelRetry: Error calling tool 'whoami_v1_whoami_get': ge…
FAILED unit/server/agents/capabilities/test_phoenix_mcp.py::TestCodeMode::test_principal_reaches_v1_through_guest_code - pydantic_ai.exceptions.ModelRetry: Error calling tool 'execute': Exception: call_tool('whoami_v1_w…
FAILED unit/server/agents/capabilities/test_phoenix_mcp.py::TestPrincipalPropagation::test_interleaved_toolsets_do_not_share_a_principal - pydantic_ai.exceptions.ModelRetry: Error calling tool 'whoami_v1_whoami_get': ge…
5 failed, 2313 passed, 508 skipped, 81 warnings in 47.95s
##[error]Process completed with exit code 1.
```

</details>

### PBT campaign (`.github/workflows/pbt-campaign.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/47771601319 — dark (conclusion: `cancelled`), 2026-12-07 07:25 UTC
- Dark since: 2026-12-05 07:20 UTC (first run of the current streak)
- Job / step: `campaign` → `Hunt`
- Likely cause: The job has exceeded the maximum execution time of 20m0s

<details><summary>End of the job log</summary>

```
 + watchfiles==1.2.0
 + wcwidth==0.8.2
 + websockets==16.1.1
##[end-action id=__self.__run;outcome=success;conclusion=success;duration_ms=3471]
Cache not found for input keys: pbt-db-47771601319-1, pbt-db-
bringing up nodes...
bringing up nodes...
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
