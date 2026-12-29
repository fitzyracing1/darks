<!-- dark-draft: headroomlabs-ai/headroom -->
<!-- draft-state: ready -->
# Upstream issue draft: headroomlabs-ai/headroom

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/headroomlabs-ai/headroom/issues/new
- **Stars:** 82738 · **Generated:** 2026-12-29T18:39:01.569Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Docker (`.github/workflows/docker.yml`): [issue #5129](https://github.com/headroomlabs-ai/headroom/issues/5129) "BUG Persistent Docker removal and Antigravity MCP unregistration report success after cleanup errors"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("PR Governance", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### PR Governance (`.github/workflows/pr-health.yml`)

- Latest run on `main`: https://github.com/headroomlabs-ai/headroom/actions/runs/52541152246 — dark (conclusion: `cancelled`), 2026-12-29 14:26 UTC
- Dark since: 2026-12-28 14:28 UTC (first run of the current streak)
- Job / step: `label` → `Label open pull requests`
- Likely cause: The job has exceeded the maximum execution time of 10m0s

<details><summary>End of the job log</summary>

```
https://github.com/headroomlabs-ai/headroom/pull/5343
https://github.com/headroomlabs-ai/headroom/pull/5343
https://github.com/headroomlabs-ai/headroom/pull/5339
https://github.com/headroomlabs-ai/headroom/pull/5339
https://github.com/headroomlabs-ai/headroom/pull/5339
https://github.com/headroomlabs-ai/headroom/pull/5339
https://github.com/headroomlabs-ai/headroom/pull/5337
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/headroomlabs-ai/headroom/actions/runs/52570846991 — dark (conclusion: `failure`), 2026-12-29 17:05 UTC
- Dark since: 2026-12-29 16:30 UTC (first run of the current streak)
- Job / step: `test (2)` → `Run test shard 2/4`
- Likely cause: = 1 failed, 5819 passed, 225 skipped, 18259 deselected, 2490 warnings in 680.55s (0:11:20) =

<details><summary>End of the job log</summary>

```
================================ tests coverage ================================
_______________ coverage: platform linux, python 3.12.16-final-0 _______________
Coverage XML written to file coverage-2.xml
=========================== short test summary info ============================
FAILED tests/test_gemini_ccr_continuation_usage.py::test_ccr_continuation_output_tokens_include_thinking - assert 502 == 200
 +  where 502 = <starlette.responses.JSONResponse object at 0x7f8cd55a0fe0>.status_code
= 1 failed, 5819 passed, 225 skipped, 18259 deselected, 2490 warnings in 680.55s (0:11:20) =
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining headroom!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
