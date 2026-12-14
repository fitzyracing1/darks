<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169809 · **Generated:** 2026-12-14T07:03:35.058Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** workflow failed to start (config/permissions on their side)
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: 8 workflows dark on main ("Self-hosted runner (nightly-past-ci-caller)", "Self-hosted runner (Intel Gaudi3 scheduled CI caller)", "Doctests", +5 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49198582563 — dark (conclusion: `startup_failure`), 2026-12-14 02:27 UTC
- Dark since: 2026-12-12 02:25 UTC (first run of the current streak)
- Likely cause: run startup_failure

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49198606421 — dark (conclusion: `failure`), 2026-12-14 02:28 UTC
- Dark since: 2026-12-14 02:28 UTC (first run of the current streak)
- Job / step: `Pipeline CI / Pipelines (2gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-2gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49198802142 — dark (conclusion: `failure`), 2026-12-14 02:29 UTC
- Dark since: 2026-12-14 02:29 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI - Flash Attn (`.github/workflows/self-scheduled-flash-attn-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49198898563 — dark (conclusion: `failure`), 2026-12-14 02:30 UTC
- Dark since: 2026-12-14 02:30 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49203913105 — dark (conclusion: `failure`), 2026-12-14 03:14 UTC
- Dark since: 2026-12-14 03:14 UTC (first run of the current streak)
- Job / step: `Test vLLM tokenizers, chat templates and configs` → `Test: vLLM config from Hub configs`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
    warnings.warn(
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/test_config.py::test_mamba_ssm_cache_dtype_rejected_by_flashinfer_prefill[fp8] - Failed: DID NOT RAISE ValueError
FAILED tests/test_config.py::test_mamba_ssm_cache_dtype_rejected_by_flashinfer_prefill[int8] - Failed: DID NOT RAISE ValueError
FAILED tests/test_config.py::test_mamba_ssm_cache_dtype_requires_automatic_ssu_algorithm - Failed: DID NOT RAISE ValueError
= 3 failed, 629 passed, 11 skipped, 144 deselected, 4 warnings in 385.24s (0:06:25) =
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/25b99340-f771-11f1-a6aa-273ef87bbb1f.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49204295343 — dark (conclusion: `failure`), 2026-12-14 03:17 UTC
- Dark since: 2026-12-14 03:17 UTC (first run of the current streak)
- Job / step: `SGLang integration (loader-compat)` → `Run canonical SGLang integration tests`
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
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/93c65900-f775-11f1-8cf8-dfaaa7cc2530.sh], exit code 3
```

</details>

### PR CI (`.github/workflows/pr-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49222939476 — dark (conclusion: `failure`), 2026-12-14 05:54 UTC
- Dark since: 2026-12-14 05:54 UTC (first run of the current streak)
- Job / step: `pr-ci / tests_fsdp_ci / tests_fsdp_ci [shard 1/8]` → `Run tests`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
  File "/__w/transformers/transformers/tests/models/ergo/test_modeling_ergo.py", line 57, in _test_fsdp2_mixed_dtype_training
    torch.testing.assert_close(
  File "/usr/local/lib/python3.11/site-packages/torch/testing/_comparison.py", line 1689, in assert_close
    raise error_metas[0].to_error(msg)
AssertionError: model.embed_tokens.weight
============ 1 failed, 29 passed, 195 skipped in 117.15s (0:01:57) =============
OTEL TRACE END trace_id=2fec1b9886a88349559ef86e6b1a8659 service=pytest-observability job=tests_fsdp_ci exporter_version=0.1.0+g81d7914 exit_code=1
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/48f68d10-f783-11f1-9e8d-cb4094d7b1bc.sh], exit code 1
```

</details>

### Slow tests on important models (on Push - A10) (`.github/workflows/push-important-models.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49222939848 — dark (conclusion: `failure`), 2026-12-14 05:54 UTC
- Dark since: 2026-12-14 05:54 UTC (first run of the current streak)
- Job / step: `Model CI / run_models_gpu (aws-g5-4xlarge-cache, 1) / run_models_gpu (models/modernbert)` → `Run all tests on GPU`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
drwxr-xr-x.  3 root root     78 Dec 14 05:56 reports
drwxr-xr-x.  3 root root     84 Dec 14 00:52 scripts
-rw-r--r--.  1 root root  12787 Dec 14 00:52 setup.py
drwxr-xr-x.  1 root root     67 Dec 14 00:52 src
-rw-r--r--.  1 root root 126443 Dec 14 05:59 test_outputs.txt
drwxr-xr-x.  1 root root    111 Dec 14 05:56 tests
drwxr-xr-x.  1 root root     33 Dec 14 00:52 utils
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/1375a6d0-f783-11f1-9707-15e57582f4b6.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
