<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 29093 · **Generated:** 2026-12-23T12:39:44.453Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Upgrade checks (`.github/workflows/run-upgrade-checks.yml`): [issue #7394](https://github.com/PrefectHQ/fastmcp/issues/7394) "Upgrade checks failing on main branch"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("TypeScript MCP conformance nightly (main)", "PBT campaign", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### TypeScript MCP conformance nightly (main) (`.github/workflows/ts-conformance-nightly.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/51265820673 — dark (conclusion: `failure`), 2026-12-23 06:26 UTC
- Dark since: 2026-12-23 06:26 UTC (first run of the current streak)
- Job / step: `TS MCP conformance vs main (server)` → `Run conformance (server, suite=all)`
- Likely cause: Unexpected failures detected: these are not in your expected-failures baseline.

<details><summary>End of the job log</summary>

```
  ~ input-required-result-result-type
  ~ input-required-result-tampered-state
  ~ input-required-result-capability-check
  ~ input-required-result-ignore-extra-params
Unexpected failures (not in baseline):
  ✗ json-schema-2020-12
Unexpected failures detected: these are not in your expected-failures baseline.
##[error]Process completed with exit code 1.
```

</details>

### PBT campaign (`.github/workflows/pbt-campaign.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/51274914117 — dark (conclusion: `cancelled`), 2026-12-23 07:20 UTC
- Dark since: 2026-12-23 07:20 UTC (first run of the current streak)
- Job / step: `campaign` → `Hunt`
- Likely cause: The job has exceeded the maximum execution time of 20m0s

<details><summary>End of the job log</summary>

```
 + watchfiles==1.2.0
 + wcwidth==0.8.2
 + websockets==16.1.1
##[end-action id=__self.__run;outcome=success;conclusion=success;duration_ms=3924]
Cache not found for input keys: pbt-db-51274914117-1, pbt-db-
bringing up nodes...
bringing up nodes...
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/51286839414 — dark (conclusion: `failure`), 2026-12-23 08:28 UTC
- Dark since: 2026-12-23 08:28 UTC (first run of the current streak)
- Job / step: `Python / Tests: Python 3.13 on ubuntu-latest` → `Run unit tests`
- Likely cause: = 1 failed, 13900 passed, 7 skipped, 3 xfailed, 144 warnings in 161.89s (0:02:41) =

<details><summary>End of the job log</summary>

```
0.69s call     tests/server/test_stdio_stateless.py::test_call_without_initialize[False]
0.69s call     tests/client/test_stdio.py::TestPartialConstruction::test_failed_subclass_construction_is_collectable
0.69s setup    tests/server/providers/proxy/test_proxy_client.py::TestProxyClient::test_forward_sampling_tools_to_client_without_support
0.69s call     tests/server/test_stdio_stateless.py::test_call_without_initialize[True]
=========================== short test summary info ============================
FAILED tests/client/client/test_timeout.py::TestTimeout::test_timeout_tool_call_overrides_client_timeout_even_if_lower - mcp.shared.exceptions.MCPError: Request 'tools/list' timed out
= 1 failed, 13900 passed, 7 skipped, 3 xfailed, 144 warnings in 161.89s (0:02:41) =
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
