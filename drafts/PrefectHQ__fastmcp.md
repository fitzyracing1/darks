<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 28871 · **Generated:** 2026-12-04T01:34:28.574Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("Downstream smoke", "PBT campaign", "Tests", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Downstream smoke (`.github/workflows/run-downstream-smoke.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/47021778525 — dark (conclusion: `failure`), 2026-12-03 02:41 UTC
- Dark since: 2026-12-03 02:41 UTC (first run of the current streak)
- Job / step: `pydantic-ai test suite` → `Run pydantic-ai's MCP tests`
- Likely cause: 2 failed

<details><summary>End of the job log</summary>

```
│  tests/test…  │  TestMCPToo…  │  858          │  890         │  TimeoutErr…  │
└───────────────┴───────────────┴───────────────┴──────────────┴───────────────┘
Results (633.92s):
         2 failed
       245 passed
         2 skipped
         1 deselected
##[error]Process completed with exit code 1.
```

</details>

### PBT campaign (`.github/workflows/pbt-campaign.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/47058835193 — dark (conclusion: `cancelled`), 2026-12-03 07:33 UTC
- Dark since: 2026-12-03 07:33 UTC (first run of the current streak)
- Job / step: `campaign` → `Hunt`
- Likely cause: The job has exceeded the maximum execution time of 20m0s

<details><summary>End of the job log</summary>

```
 + watchfiles==1.2.0
 + wcwidth==0.8.2
 + websockets==16.1.1
##[end-action id=__self.__run;outcome=success;conclusion=success;duration_ms=3955]
Cache not found for input keys: pbt-db-47058835193-1, pbt-db-
bringing up nodes...
bringing up nodes...
##[error]The operation was canceled.
```

</details>

### Tests (`.github/workflows/run-tests.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/47227306245 — dark (conclusion: `failure`), 2026-12-03 23:26 UTC
- Dark since: 2026-12-03 23:26 UTC (first run of the current streak)
- Job / step: `Tests: Python 3.14 on ubuntu-latest` → `Run unit tests`
- Likely cause: = 1 failed, 12272 passed, 3 skipped, 3 xfailed, 145 warnings in 127.29s (0:02:07) =

<details><summary>End of the job log</summary>

```
0.58s call     tests/test_mcp_config.py::test_single_server_config_include_tags_filtering
0.57s call     tests/server/test_server.py::TestSettingsFromEnvironment::test_server_starts_without_auth
=========================== short test summary info ============================
FAILED tests/server/middleware/test_ping.py::TestPingLoop::test_ping_loop_sends_pings_at_interval - AssertionError: assert 1 >= 2
 +  where 1 = <AsyncMock name='mock.send_ping' id='137116226258656'>.call_count
 +    where <AsyncMock name='mock.send_ping' id='137116226258656'> = <MagicMock id='137116226262016'>.send_ping
= 1 failed, 12272 passed, 3 skipped, 3 xfailed, 145 warnings in 127.29s (0:02:07) =
##[error]Process completed with exit code 1.
```

</details>

### Require Issue Link (`.github/workflows/require-issue-link.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/47240414993 — dark (conclusion: `failure`), 2026-12-04 01:04 UTC
- Dark since: 2026-12-04 01:04 UTC (first run of the current streak)
- Job / step: `check-issue-link`
- Likely cause: PR author must be assigned to the referenced issue.

<details><summary>End of the job log</summary>

```
Download action repository 'actions/github-script@3a2844b7e9c422d3c10d287c895573f7108da1b3' (SHA:3a2844b7e9c422d3c10d287c895573f7108da1b3)
Complete job name: check-issue-link
Sweep: 15 open PR(s) opened in the last 7 days
GET /repos/PrefectHQ/fastmcp/collaborators/uhhgxg - 404 with id E82A:3D1B81:765DBE:1704995:6B1211C1 in 397ms
uhhgxg is not a repository collaborator
Contributor graph: uhhgxg is unknown
PR author uhhgxg is NOT assigned to #7053 (assignees: none)
##[error]PR author must be assigned to the referenced issue.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
