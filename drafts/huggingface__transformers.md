<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169834 · **Generated:** 2026-12-15T06:52:27.288Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** workflow failed to start (config/permissions on their side)
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("Self-hosted runner (nightly-past-ci-caller)", "Self-hosted runner (Intel Gaudi3 scheduled CI caller)", "Doctests", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49446767509 — dark (conclusion: `startup_failure`), 2026-12-15 02:26 UTC
- Dark since: 2026-12-15 02:26 UTC (first run of the current streak)
- Likely cause: run startup_failure

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49446797507 — dark (conclusion: `failure`), 2026-12-15 02:26 UTC
- Dark since: 2026-12-15 02:26 UTC (first run of the current streak)
- Job / step: `DeepSpeed CI / Intel Gaudi deepspeed tests (1gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-1gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49447032916 — dark (conclusion: `failure`), 2026-12-15 02:28 UTC
- Dark since: 2026-12-15 02:28 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49453111585 — dark (conclusion: `failure`), 2026-12-15 03:12 UTC
- Dark since: 2026-12-15 03:12 UTC (first run of the current streak)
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
= 3 failed, 636 passed, 11 skipped, 144 deselected, 4 warnings in 400.43s (0:06:40) =
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/d2448c70-f83c-11f1-9a8f-5ffd1186618c.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49453555123 — dark (conclusion: `failure`), 2026-12-15 03:15 UTC
- Dark since: 2026-12-15 03:15 UTC (first run of the current streak)
- Job / step: `SGLang integration (model-loading)` → `Run canonical SGLang integration tests`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
INTERNALERROR>   File "/__w/transformers/transformers/sglang/python/sglang/srt/configs/deepseek_ocr.py", line 901, in <module>
INTERNALERROR>     AutoProcessor.register(DeepseekVLV2Config, DeepseekOCRProcessor)
INTERNALERROR>   File "/__w/transformers/transformers/transformers/src/transformers/models/auto/processing_auto.py", line 397, in register
INTERNALERROR>     PROCESSOR_MAPPING.register(config_class, processor_class, exist_ok=exist_ok)
INTERNALERROR>   File "/__w/transformers/transformers/transformers/src/transformers/models/auto/auto_factory.py", line 743, in register
INTERNALERROR>     raise ValueError(f"'{key}' is already used by a Transformers model.")
INTERNALERROR> ValueError: '<class 'sglang.srt.configs.deepseek_ocr.DeepseekVLV2Config'>' is already used by a Transformers model.
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/a5d53430-f83e-11f1-9ad3-e18016348b8e.sh], exit code 3
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
