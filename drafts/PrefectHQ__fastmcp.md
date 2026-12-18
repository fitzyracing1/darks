<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 29054 · **Generated:** 2026-12-18T12:38:32.097Z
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

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/50210048995 — dark (conclusion: `failure`), 2026-12-18 02:31 UTC
- Dark since: 2026-12-18 02:31 UTC (first run of the current streak)
- Job / step: `pydantic-ai smoke` → `Resolve pydantic-ai environment`
- Likely cause: and pydantic-ai-slim[mcp]>=2.82.0 depends on fastmcp-slim[client]>=3.3.0,<4.2.6, we can conclude that pydantic-ai-slim[mcp]>=2.82.0 cannot be used.

<details><summary>End of the job log</summary>

```
Download artifact has finished successfully
error: No solution found when resolving `--with` dependencies
  cause: Because only the following versions of fastmcp-slim[client] are available:
             fastmcp-slim[client]<3.3.0
             fastmcp-slim[client]>=4.2.6
         and pydantic-ai-slim[mcp]>=2.82.0 depends on fastmcp-slim[client]>=3.3.0,<4.2.6, we can conclude that pydantic-ai-slim[mcp]>=2.82.0 cannot be used.
         And because you require pydantic-ai-slim[mcp]==2.82.0, we can conclude that your requirements are unsatisfiable.
##[error]Process completed with exit code 1.
```

</details>

### TypeScript MCP conformance nightly (main) (`.github/workflows/ts-conformance-nightly.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/50239757597 — dark (conclusion: `failure`), 2026-12-18 06:24 UTC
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

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/50247348655 — dark (conclusion: `cancelled`), 2026-12-18 07:20 UTC
- Dark since: 2026-12-18 07:20 UTC (first run of the current streak)
- Job / step: `campaign` → `Hunt`
- Likely cause: The job has exceeded the maximum execution time of 20m0s

<details><summary>End of the job log</summary>

```
 + watchfiles==1.2.0
 + wcwidth==0.8.2
 + websockets==16.1.1
##[end-action id=__self.__run;outcome=success;conclusion=success;duration_ms=3842]
Cache not found for input keys: pbt-db-50247348655-1, pbt-db-
bringing up nodes...
bringing up nodes...
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
