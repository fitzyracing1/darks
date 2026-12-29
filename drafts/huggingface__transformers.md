<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 170470 · **Generated:** 2026-12-29T01:00:23.114Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("PR CI", "Slow tests on important models (on Push - A10)")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### PR CI (`.github/workflows/pr-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52356178000 — dark (conclusion: `failure`), 2026-12-28 18:16 UTC
- Dark since: 2026-12-28 02:44 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Slow tests on important models (on Push - A10) (`.github/workflows/push-important-models.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52356178568 — dark (conclusion: `failure`), 2026-12-28 18:16 UTC
- Dark since: 2026-12-28 18:16 UTC (first run of the current streak)
- Job / step: `Model CI / run_models_gpu (aws-g5-4xlarge-cache, 1) / run_models_gpu (models/modernbert)` → `Run all tests on GPU`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
drwxr-xr-x. 3 root root     78 Dec 28 18:24 reports
drwxr-xr-x. 3 root root     68 Dec 28 00:41 scripts
-rw-r--r--. 1 root root  12960 Dec 28 00:41 setup.py
drwxr-xr-x. 1 root root     67 Dec 28 00:41 src
-rw-r--r--. 1 root root 123471 Dec 28 18:27 test_outputs.txt
drwxr-xr-x. 1 root root    169 Dec 28 18:24 tests
drwxr-xr-x. 1 root root     25 Dec 28 00:41 utils
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/eae011f0-02eb-11f2-b81e-ab3250dbfbcb.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
