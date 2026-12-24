<!-- dark-draft: tensorflow/tensorflow -->
<!-- draft-state: ready -->
# Upstream issue draft: tensorflow/tensorflow

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tensorflow/tensorflow/issues/new
- **Stars:** 200242 · **Generated:** 2026-12-24T18:36:16.920Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on master ("Creates a GitHub Issue when a PR Rolled back via Commit to Master", "Scorecards supply-chain security")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Creates a GitHub Issue when a PR Rolled back via Commit to Master (`.github/workflows/issue-on-pr-rollback.yml`)

- Latest run on `master`: https://github.com/tensorflow/tensorflow/actions/runs/51628861247 — dark (conclusion: `skipped`), 2026-12-24 16:52 UTC
- Dark since: 2026-10-13 00:19 UTC (first run of the current streak)
- Likely cause: run skipped

### Scorecards supply-chain security (`.github/workflows/scorecards-analysis.yml`)

- Latest run on `master`: https://github.com/tensorflow/tensorflow/actions/runs/51628861506 — dark (conclusion: `failure`), 2026-12-24 16:52 UTC
- Dark since: 2026-12-24 16:52 UTC (first run of the current streak)
- Job / step: `Scorecards analysis` → `Run analysis`
- Likely cause: 2026/12/24 16:54:57 error processing signature: error sending scorecard results to webapp: http response 500, status: 500 Internal Server Error, error: {"code":500,"message":"something went wrong and we are looking into…

<details><summary>End of the job log</summary>

```
Wrote bundle to file /tmp/bundle1426060909
2026/12/24 16:54:40 error sending scorecard results to webapp: http response 500, status: 500 Internal Server Error, error: {"code":500,"message":"something went wrong and we are looking into it."}
2026/12/24 16:54:40 retrying in 1s...
2026/12/24 16:54:42 error sending scorecard results to webapp: http response 500, status: 500 Internal Server Error, error: {"code":500,"message":"something went wrong and we are looking into it."}
2026/12/24 16:54:42 retrying in 3s...
2026/12/24 16:54:47 error sending scorecard results to webapp: http response 500, status: 500 Internal Server Error, error: {"code":500,"message":"something went wrong and we are looking into it."}
2026/12/24 16:54:47 retrying in 10s...
2026/12/24 16:54:57 error processing signature: error sending scorecard results to webapp: http response 500, status: 500 Internal Server Error, error: {"code":500,"message":"something went wrong and we are looking into…
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining tensorflow!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
