<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 29059 · **Generated:** 2026-12-19T12:35:44.445Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Upgrade checks (`.github/workflows/run-upgrade-checks.yml`): [issue #7394](https://github.com/PrefectHQ/fastmcp/issues/7394) "Upgrade checks failing on main branch"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Downstream smoke", "TypeScript MCP conformance nightly (main)", "PBT campaign")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Downstream smoke (`.github/workflows/run-downstream-smoke.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/50432036951 — dark (conclusion: `failure`), 2026-12-19 02:30 UTC
- Dark since: 2026-12-18 02:31 UTC (first run of the current streak)
- Job / step: `agno test suite` → `Run agno's MCP tests`
- Likely cause: ====== 2 failed, 1127 passed, 1 skipped, 29 warnings in 423.04s (0:07:03) ======

<details><summary>End of the job log</summary>

```
------- generated xml file: /home/runner/work/fastmcp/fastmcp/junit.xml --------
=========================== short test summary info ============================
FAILED tests/unit/os/test_mcp_auth_tier2.py::test_tier2_authorize_gate_reads_the_path_as_the_router_does[/mcp%0A] - assert 404 == 401
 +  where 404 = <Response [404 Not Found]>.status_code
FAILED tests/unit/os/test_mcp_auth_tier2.py::test_tier2_authorize_gate_reads_the_path_as_the_router_does[/mcp%0A/] - assert 404 == 401
 +  where 404 = <Response [404 Not Found]>.status_code
====== 2 failed, 1127 passed, 1 skipped, 29 warnings in 423.04s (0:07:03) ======
##[error]Process completed with exit code 1.
```

</details>

### TypeScript MCP conformance nightly (main) (`.github/workflows/ts-conformance-nightly.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/50453960421 — dark (conclusion: `failure`), 2026-12-19 06:22 UTC
- Dark since: 2026-12-18 06:24 UTC (first run of the current streak)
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

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/50459127204 — dark (conclusion: `cancelled`), 2026-12-19 07:19 UTC
- Dark since: 2026-12-19 07:19 UTC (first run of the current streak)
- Job / step: `campaign` → `Hunt`
- Likely cause: The job has exceeded the maximum execution time of 20m0s

<details><summary>End of the job log</summary>

```
 + watchfiles==1.2.0
 + wcwidth==0.8.2
 + websockets==16.1.1
##[end-action id=__self.__run;outcome=success;conclusion=success;duration_ms=3515]
Cache not found for input keys: pbt-db-50459127204-1, pbt-db-
bringing up nodes...
bringing up nodes...
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
