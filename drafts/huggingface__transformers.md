<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169590 · **Generated:** 2026-12-04T01:34:28.574Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Slow tests on important models (on Push - A10)" workflow failing on main since 2026-12-04
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Slow tests on important models (on Push - A10)** workflow (`.github/workflows/push-important-models.yml`) on `main` has been failing since 2026-12-04. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47234689288 — dark (conclusion: `failure`), 2026-12-04 00:15 UTC
- Dark since: 2026-12-04 00:15 UTC (first run of the current streak)
- Job / step: `Model CI / run_models_gpu (aws-g5-4xlarge-cache, 1) / run_models_gpu (models/modernbert)` → `Run all tests on GPU`
- Likely cause: Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/03462a40-ef78-11f1-bc60-93d8c012ab2b.sh], exit code 1

<details><summary>End of the job log</summary>

```
drwxr-xr-x. 3 root root     78 Dec  4 00:16 reports
drwxr-xr-x. 3 root root     84 Dec  1 00:57 scripts
-rw-r--r--. 1 root root  12787 Dec  4 00:16 setup.py
drwxr-xr-x. 1 root root     67 Dec  1 00:57 src
-rw-r--r--. 1 root root 128293 Dec  4 00:20 test_outputs.txt
drwxr-xr-x. 1 root root   4096 Dec  4 00:17 tests
drwxr-xr-x. 1 root root   4096 Dec  4 00:16 utils
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/03462a40-ef78-11f1-bc60-93d8c012ab2b.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
