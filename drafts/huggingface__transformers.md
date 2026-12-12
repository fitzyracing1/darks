<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169735 · **Generated:** 2026-12-12T06:49:45.236Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** self-hosted runner problem — maintainers usually know
- **Note for Joshua:** workflow failed to start (config/permissions on their side)

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("Slow tests on important models (on Push - A10)", "Check Tiny Models", "Self-hosted runner (nightly-past-ci-caller)", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Slow tests on important models (on Push - A10) (`.github/workflows/push-important-models.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48816253050 — dark (conclusion: `failure`), 2026-12-11 15:40 UTC
- Dark since: 2026-12-11 15:40 UTC (first run of the current streak)
- Job / step: `Model CI / run_models_gpu (aws-g5-4xlarge-cache, 1) / run_models_gpu (models/mistral3)` → `Run all tests on GPU`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
drwxr-xr-x.  3 root root     76 Dec 11 15:46 reports
drwxr-xr-x.  3 root root     84 Dec 11 00:47 scripts
-rw-r--r--.  1 root root  12787 Dec 11 00:47 setup.py
drwxr-xr-x.  1 root root     67 Dec 11 00:47 src
-rw-r--r--.  1 root root 188939 Dec 11 16:00 test_outputs.txt
drwxr-xr-x.  1 root root   4096 Dec 11 15:46 tests
drwxr-xr-x.  1 root root    116 Dec 11 15:46 utils
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/f8c08310-f579-11f1-ad2f-9f2993da973c.sh], exit code 1
```

</details>

### Check Tiny Models (`.github/workflows/check_tiny_models.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48917731858 — dark (conclusion: `failure`), 2026-12-12 02:12 UTC
- Dark since: 2026-12-12 02:12 UTC (first run of the current streak)
- Job / step: `Check tiny models` → `Create all tiny models (locally)`
- Likely cause: datasets.exceptions.DatasetNotFoundError: Dataset 'Salesforce/wikitext' doesn't exist on the Hub or cannot be accessed.

<details><summary>End of the job log</summary>

```
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/multiprocessing/pool.py", line 375, in starmap
    return self._map_async(func, iterable, starmapstar, chunksize).get()
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/multiprocessing/pool.py", line 774, in get
    raise self._value
datasets.exceptions.DatasetNotFoundError: Dataset 'Salesforce/wikitext' doesn't exist on the Hub or cannot be accessed.
##[error]Process completed with exit code 1.
```

</details>

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48919072432 — dark (conclusion: `startup_failure`), 2026-12-12 02:25 UTC
- Dark since: 2026-12-12 02:25 UTC (first run of the current streak)
- Likely cause: run startup_failure

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48919119741 — dark (conclusion: `failure`), 2026-12-12 02:25 UTC
- Dark since: 2026-12-12 02:25 UTC (first run of the current streak)
- Job / step: `Pipeline CI / Pipelines (1gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-1gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48919267508 — dark (conclusion: `failure`), 2026-12-12 02:27 UTC
- Dark since: 2026-12-12 02:27 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48923695088 — dark (conclusion: `failure`), 2026-12-12 03:12 UTC
- Dark since: 2026-12-12 03:12 UTC (first run of the current streak)
- Job / step: `Test vLLM examples and weight mapping` → `Example: chat`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
    raise _format(RepositoryNotFoundError, message, response, repo_type=repo_type, repo_id=repo_id) from e
huggingface_hub.errors.RepositoryNotFoundError: 401 Client Error. (Request ID: Root=1-6b1cbcf1-0e43fc273cb9b8d574c7cccb;b1660a65-8eb8-41c8-ad3e-66735a270084)
Repository Not Found for url: https://huggingface.co/api/models/meta-llama/Llama-3.2-1B-Instruct/tree/main?recursive=true&expand=false.
Please make sure you specified the correct `repo_id` and `repo_type`.
If you are trying to access a private or gated repo, make sure you are authenticated and your token has the required permissions.
For more details, see https://huggingface.co/docs/huggingface_hub/authentication
User Access Token "HF transformers CI" is expired
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/9e0fd770-f5da-11f1-9984-93679b468694.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48923976315 — dark (conclusion: `failure`), 2026-12-12 03:14 UTC
- Dark since: 2026-12-12 03:14 UTC (first run of the current streak)
- Job / step: `SGLang integration (audio)` → `Run canonical SGLang integration tests`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
INTERNALERROR>   File "/__w/transformers/transformers/sglang/python/sglang/srt/configs/deepseek_ocr.py", line 901, in <module>
INTERNALERROR>     AutoProcessor.register(DeepseekVLV2Config, DeepseekOCRProcessor)
INTERNALERROR>   File "/__w/transformers/transformers/transformers/src/transformers/models/auto/processing_auto.py", line 387, in register
INTERNALERROR>     PROCESSOR_MAPPING.register(config_class, processor_class, exist_ok=exist_ok)
INTERNALERROR>   File "/__w/transformers/transformers/transformers/src/transformers/models/auto/auto_factory.py", line 743, in register
INTERNALERROR>     raise ValueError(f"'{key}' is already used by a Transformers model.")
INTERNALERROR> ValueError: '<class 'sglang.srt.configs.deepseek_ocr.DeepseekVLV2Config'>' is already used by a Transformers model.
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/523c5820-f5dd-11f1-bfb0-45e82049d9a0.sh], exit code 3
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
