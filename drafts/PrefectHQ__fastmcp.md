<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 28800 · **Generated:** 2026-11-29T06:44:09.141Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("PBT campaign", "Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### PBT campaign (`.github/workflows/pbt-campaign.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/46120674302 — dark (conclusion: `cancelled`), 2026-11-28 07:19 UTC
- Dark since: 2026-11-25 07:22 UTC (first run of the current streak)
- Job / step: `campaign` → `Hunt`
- Likely cause: The job has exceeded the maximum execution time of 20m0s

<details><summary>End of the job log</summary>

```
 + watchfiles==1.2.0
 + wcwidth==0.8.2
 + websockets==16.1.1
##[end-action id=__self.__run;outcome=success;conclusion=success;duration_ms=3866]
Cache not found for input keys: pbt-db-46120674302-1, pbt-db-
bringing up nodes...
bringing up nodes...
##[error]The operation was canceled.
```

</details>

### Tests (`.github/workflows/run-tests.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/46230412889 — dark (conclusion: `failure`), 2026-11-29 05:44 UTC
- Dark since: 2026-11-29 05:44 UTC (first run of the current streak)
- Job / step: `Tests: Python 3.14 on ubuntu-latest` → `Run unit tests`
- Likely cause: = 1 failed, 12145 passed, 3 skipped, 3 xfailed, 137 warnings in 152.18s (0:02:32) =

<details><summary>End of the job log</summary>

```
0.67s call     tests/server/providers/proxy/test_header_options.py::test_proxy_header_forwarding_can_be_selected[multiple-False]
0.66s call     tests/server/providers/proxy/test_header_options.py::test_proxy_header_forwarding_can_be_selected[multiple-True]
0.65s call     tests/server/test_subscriptions.py::test_listen_event_evicts_cached_list_before_yield
0.62s call     tests/tools/tool_transform/test_tool_transform.py::test_transform_fn_blocking_sync_generator_does_not_stall_event_loop
=========================== short test summary info ============================
FAILED tests/client/test_sse.py::TestTimeout::test_timeout - anyio.BrokenResourceError
= 1 failed, 12145 passed, 3 skipped, 3 xfailed, 137 warnings in 152.18s (0:02:32) =
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
