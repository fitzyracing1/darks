<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 29077 · **Generated:** 2026-12-22T00:48:04.744Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Upgrade checks (`.github/workflows/run-upgrade-checks.yml`): [issue #7394](https://github.com/PrefectHQ/fastmcp/issues/7394) "Upgrade checks failing on main branch"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("TypeScript MCP conformance nightly (main)", "PBT campaign", "Conformance pin check")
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
