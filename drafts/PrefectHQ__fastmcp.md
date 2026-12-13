<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 28964 · **Generated:** 2026-12-13T01:05:14.097Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Upgrade checks", "PBT campaign")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Upgrade checks (`.github/workflows/run-upgrade-checks.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/48916762659 — dark (conclusion: `failure`), 2026-12-12 02:03 UTC
- Dark since: 2026-12-12 02:03 UTC (first run of the current streak)
- Job / step: `Tests: Python 3.14 on ubuntu-latest` → `Run unit tests`
- Likely cause: = 4 failed, 12713 passed, 6 skipped, 3 xfailed, 143 warnings in 139.68s (0:02:19) =

<details><summary>End of the job log</summary>

```
    {
  +     'fastmcp.provider.type': 'LocalProvider',
  +     'fastmcp.component.key': 'tool:echo@',
  +     'mcp.method.name': 'tools/call',
        'sampling.policy': 'filtered',
    }
= 4 failed, 12713 passed, 6 skipped, 3 xfailed, 143 warnings in 139.68s (0:02:19) =
##[error]Process completed with exit code 1.
```

</details>

### PBT campaign (`.github/workflows/pbt-campaign.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/48946617403 — dark (conclusion: `cancelled`), 2026-12-12 07:22 UTC
- Dark since: 2026-12-12 07:22 UTC (first run of the current streak)
- Job / step: `campaign` → `Hunt`
- Likely cause: The job has exceeded the maximum execution time of 20m0s

<details><summary>End of the job log</summary>

```
 + watchfiles==1.2.0
 + wcwidth==0.8.2
 + websockets==16.1.1
##[end-action id=__self.__run;outcome=success;conclusion=success;duration_ms=3485]
Cache not found for input keys: pbt-db-48946617403-1, pbt-db-
bringing up nodes...
bringing up nodes...
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
