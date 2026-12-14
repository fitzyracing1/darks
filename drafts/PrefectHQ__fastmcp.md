<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 28981 · **Generated:** 2026-12-14T07:03:35.058Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Upgrade checks (`.github/workflows/run-upgrade-checks.yml`): [issue #7303](https://github.com/PrefectHQ/fastmcp/issues/7303) "Upgrade checks failing on main branch"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("PBT campaign", "Downstream smoke")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### PBT campaign (`.github/workflows/pbt-campaign.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/49081509791 — dark (conclusion: `cancelled`), 2026-12-13 07:23 UTC
- Dark since: 2026-12-12 07:22 UTC (first run of the current streak)
- Job / step: `campaign` → `Hunt`
- Likely cause: The job has exceeded the maximum execution time of 20m0s

<details><summary>End of the job log</summary>

```
 + watchfiles==1.2.0
 + wcwidth==0.8.2
 + websockets==16.1.1
##[end-action id=__self.__run;outcome=success;conclusion=success;duration_ms=3729]
Cache not found for input keys: pbt-db-49081509791-1, pbt-db-
bringing up nodes...
bringing up nodes...
##[error]The operation was canceled.
```

</details>

### Downstream smoke (`.github/workflows/run-downstream-smoke.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/49199712289 — dark (conclusion: `failure`), 2026-12-14 02:37 UTC
- Dark since: 2026-12-14 02:37 UTC (first run of the current streak)
- Job / step: `pydantic-ai test suite` → `Run pydantic-ai's MCP tests`
- Likely cause: 2 failed

<details><summary>End of the job log</summary>

```
│  tests/test…  │  TestMCPToo…  │  869          │  903         │  TimeoutErr…  │
└───────────────┴───────────────┴───────────────┴──────────────┴───────────────┘
Results (631.91s):
         2 failed
       266 passed
         2 skipped
         1 deselected
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
