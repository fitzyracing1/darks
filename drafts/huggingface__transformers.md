<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169802 · **Generated:** 2026-12-09T12:47:44.899Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: "Slow tests on important models (on Push - A10)" workflow failing on main since 2026-12-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Slow tests on important models (on Push - A10)** workflow (`.github/workflows/push-important-models.yml`) on `main` has been failing since 2026-12-09. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48296634259 — dark (conclusion: `failure`), 2026-12-09 11:57 UTC
- Dark since: 2026-12-09 11:41 UTC (first run of the current streak)
- Job / step: `Model CI / run_models_gpu (aws-g5-12xlarge-cache, 1) / run_models_gpu (models/mistral3)` → `Run all tests on GPU`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
drwxr-xr-x.  3 root root     75 Dec  9 12:01 reports
drwxr-xr-x.  3 root root     84 Dec  9 00:41 scripts
-rw-r--r--.  1 root root  12787 Dec  9 00:41 setup.py
drwxr-xr-x.  1 root root     67 Dec  9 00:41 src
-rw-r--r--.  1 root root 188764 Dec  9 12:14 test_outputs.txt
drwxr-xr-x.  1 root root    170 Dec  9 12:02 tests
drwxr-xr-x.  1 root root     56 Dec  9 12:02 utils
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/549892d0-f3c8-11f1-be26-af99c338aa4f.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
