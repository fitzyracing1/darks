<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 29071 · **Generated:** 2026-12-21T12:40:06.397Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Upgrade checks (`.github/workflows/run-upgrade-checks.yml`): [issue #7394](https://github.com/PrefectHQ/fastmcp/issues/7394) "Upgrade checks failing on main branch"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("TypeScript MCP conformance nightly (main)", "PBT campaign", "Downstream smoke", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### TypeScript MCP conformance nightly (main) (`.github/workflows/ts-conformance-nightly.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/50743783717 — dark (conclusion: `failure`), 2026-12-21 06:32 UTC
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

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/50750640423 — dark (conclusion: `cancelled`), 2026-12-21 07:22 UTC
- Dark since: 2026-12-19 07:19 UTC (first run of the current streak)
- Job / step: `campaign` → `Hunt`
- Likely cause: The job has exceeded the maximum execution time of 20m0s

<details><summary>End of the job log</summary>

```
 + watchfiles==1.2.0
 + wcwidth==0.8.2
 + websockets==16.1.1
##[end-action id=__self.__run;outcome=success;conclusion=success;duration_ms=4106]
Cache not found for input keys: pbt-db-50750640423-1, pbt-db-
bringing up nodes...
bringing up nodes...
##[error]The operation was canceled.
```

</details>

### Downstream smoke (`.github/workflows/run-downstream-smoke.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/50714930200 — dark (conclusion: `failure`), 2026-12-21 02:32 UTC
- Dark since: 2026-12-20 02:31 UTC (first run of the current streak)
- Job / step: `agno test suite` → `Run agno's MCP tests`
- Likely cause: ====== 2 failed, 1127 passed, 1 skipped, 29 warnings in 337.46s (0:05:37) ======

<details><summary>End of the job log</summary>

```
------- generated xml file: /home/runner/work/fastmcp/fastmcp/junit.xml --------
=========================== short test summary info ============================
FAILED tests/unit/os/test_mcp_auth_tier2.py::test_tier2_authorize_gate_reads_the_path_as_the_router_does[/mcp%0A] - assert 404 == 401
 +  where 404 = <Response [404 Not Found]>.status_code
FAILED tests/unit/os/test_mcp_auth_tier2.py::test_tier2_authorize_gate_reads_the_path_as_the_router_does[/mcp%0A/] - assert 404 == 401
 +  where 404 = <Response [404 Not Found]>.status_code
====== 2 failed, 1127 passed, 1 skipped, 29 warnings in 337.46s (0:05:37) ======
##[error]Process completed with exit code 1.
```

</details>

### Conformance pin check (`.github/workflows/check-conformance-pin.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/50719101497 — dark (conclusion: `failure`), 2026-12-21 03:09 UTC
- Dark since: 2026-12-21 03:09 UTC (first run of the current streak)
- Job / step: `Check conformance pin` → `Compare pin with newest published version`
- Likely cause: @modelcontextprotocol/conformance 0.2.0 is published; tests/conformance pins 0.2.0-alpha.12. Bump CONFORMANCE_VERSION (or unpin if 0.2.0 is stable).

<details><summary>End of the job log</summary>

```
/home/runner/work/_temp/git-credentials-20bf3b10-8142-4576-a4cf-eea7f469ab2c.config
/home/runner/work/_temp/git-credentials-20bf3b10-8142-4576-a4cf-eea7f469ab2c.config
/github/runner_temp/git-credentials-20bf3b10-8142-4576-a4cf-eea7f469ab2c.config
/github/runner_temp/git-credentials-20bf3b10-8142-4576-a4cf-eea7f469ab2c.config
Removing credentials config '/home/runner/work/_temp/git-credentials-20bf3b10-8142-4576-a4cf-eea7f469ab2c.config'
Pinned: 0.2.0-alpha.12
Newest: 0.2.0
##[error]@modelcontextprotocol/conformance 0.2.0 is published; tests/conformance pins 0.2.0-alpha.12. Bump CONFORMANCE_VERSION (or unpin if 0.2.0 is stable).
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
