<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 28814 · **Generated:** 2026-11-30T00:57:41.669Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("PBT campaign", "Backlog history")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### PBT campaign (`.github/workflows/pbt-campaign.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/46237529807 — dark (conclusion: `cancelled`), 2026-11-29 07:20 UTC
- Dark since: 2026-11-25 07:22 UTC (first run of the current streak)
- Job / step: `campaign` → `Hunt`
- Likely cause: The job has exceeded the maximum execution time of 20m0s

<details><summary>End of the job log</summary>

```
 + watchfiles==1.2.0
 + wcwidth==0.8.2
 + websockets==16.1.1
##[end-action id=__self.__run;outcome=success;conclusion=success;duration_ms=3601]
Cache not found for input keys: pbt-db-46237529807-1, pbt-db-
bringing up nodes...
bringing up nodes...
##[error]The operation was canceled.
```

</details>

### Backlog history (`.github/workflows/backlog-status.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/46330210350 — dark (conclusion: `failure`), 2026-11-30 00:39 UTC
- Dark since: 2026-11-30 00:39 UTC (first run of the current streak)
- Job / step: `triage` → `Collect optional public triage analytics`
- Likely cause: raise CalledProcessError(retcode, process.args,

<details><summary>End of the job log</summary>

```
    ...<9 lines>...
        check=True,
    )
  File "/usr/lib/python3.14/subprocess.py", line 578, in run
    raise CalledProcessError(retcode, process.args,
                             output=stdout, stderr=stderr)
subprocess.CalledProcessError: Command '['gh', 'api', '--paginate', 'repos/PrefectHQ/fastmcp/issues?state=all&per_page=100&sort=created&direction=asc', '--jq', '.[] | {number, title, state, state_reason, created_at, clo…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
