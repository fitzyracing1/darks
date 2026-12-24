<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 170218 · **Generated:** 2026-12-24T18:36:16.920Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** workflow failed to start (config/permissions on their side)
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("PR CI", "Self-hosted runner (nightly-past-ci-caller)", "Slow tests on important models (on Push - A10)")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### PR CI (`.github/workflows/pr-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/51629587442 — dark (conclusion: `failure`), 2026-12-24 16:57 UTC
- Dark since: 2026-12-23 01:08 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/51602899145 — dark (conclusion: `startup_failure`), 2026-12-24 14:17 UTC
- Dark since: 2026-12-24 02:21 UTC (first run of the current streak)
- Likely cause: run startup_failure

### Slow tests on important models (on Push - A10) (`.github/workflows/push-important-models.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/51629588025 — dark (conclusion: `failure`), 2026-12-24 16:57 UTC
- Dark since: 2026-12-24 16:57 UTC (first run of the current streak)
- Job / step: `Model CI / run_models_gpu (aws-g5-12xlarge-cache, 0) / run_models_gpu (models/auto)` → `Run all tests on GPU`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
drwxr-xr-x.  3 root root       71 Dec 24 17:00 reports
drwxr-xr-x.  3 root root       84 Dec 24 00:38 scripts
-rw-r--r--.  1 root root    12960 Dec 24 00:38 setup.py
drwxr-xr-x.  1 root root       67 Dec 24 00:38 src
-rw-r--r--.  1 root root    83566 Dec 24 17:02 test_outputs.txt
drwxr-xr-x.  1 root root      154 Dec 24 17:00 tests
drwxr-xr-x.  1 root root       25 Dec 24 00:38 utils
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/913c2040-ffbb-11f1-a91f-85d493602092.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
