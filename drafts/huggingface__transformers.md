<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 170144 · **Generated:** 2026-12-22T12:39:26.553Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** workflow failed to start (config/permissions on their side)
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: 8 workflows dark on main ("Self-hosted runner (nightly-past-ci-caller)", "Build docker images (scheduled)", "Self-hosted runner (Intel Gaudi3 scheduled CI caller)", +5 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50953079543 — dark (conclusion: `startup_failure`), 2026-12-22 02:21 UTC
- Dark since: 2026-12-19 02:19 UTC (first run of the current streak)
- Likely cause: run startup_failure

### Build docker images (scheduled) (`.github/workflows/build-docker-images.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50936537032 — dark (conclusion: `failure`), 2026-12-22 00:35 UTC
- Dark since: 2026-12-22 00:35 UTC (first run of the current streak)
- Job / step: `Doc builder` → `Build and push`
- Likely cause: buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --clean" did not complete succes

<details><summary>End of the job log</summary>

```
  24 | >>> RUN doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --clean
  25 |     RUN rm -rf doc-build-dev
  26 |
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --clean" did not complete succe…
builder-158f18e9-75c7-47de-8f98-8f5137b5eb2e/builder-158f18e9-75c7-47de-8f98-8f5137b5eb2e0/cd3dttnf2mrh6oihwayu95p19
Build summary supported!
##[error]buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --…
```

</details>

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50953112284 — dark (conclusion: `failure`), 2026-12-22 02:21 UTC
- Dark since: 2026-12-22 02:21 UTC (first run of the current streak)
- Job / step: `Pipeline CI / Pipelines (2gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-2gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50953416854 — dark (conclusion: `failure`), 2026-12-22 02:23 UTC
- Dark since: 2026-12-22 02:23 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI - Flash Attn (`.github/workflows/self-scheduled-flash-attn-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50953639776 — dark (conclusion: `failure`), 2026-12-22 02:24 UTC
- Dark since: 2026-12-22 02:24 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI (`.github/workflows/self-scheduled-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50953691114 — dark (conclusion: `failure`), 2026-12-22 02:24 UTC
- Dark since: 2026-12-22 02:24 UTC (first run of the current streak)
- Job / step: `Torch pipeline CI / PyTorch pipelines (aws-g5-12xlarge-cache)` → `Run all pipeline tests on GPU`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
FAILED tests/pipelines/test_pipelines_keypoint_matching.py::KeypointMatchingPipelineTests::test_single_pair - torch.AcceleratorError: CUDA error: unknown error
Search for `cudaErrorUnknown' in https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__TYPES.html for more information.
FAILED tests/pipelines/test_pipelines_zero_shot_audio_classification.py::ZeroShotAudioClassificationPipelineTests::test_large_model_pt - RuntimeError: cuDNN error: CUDNN_STATUS_EXECUTION_FAILED_CUDART
FAILED tests/pipelines/test_pipelines_zero_shot_audio_classification.py::ZeroShotAudioClassificationPipelineTests::test_small_model_pt - RuntimeError: cuDNN error: CUDNN_STATUS_EXECUTION_FAILED_CUDART
FAILED tests/pipelines/test_pipelines_zero_shot_audio_classification.py::ZeroShotAudioClassificationPipelineTests::test_small_model_pt_fp16 - torch.AcceleratorError: CUDA error: unknown error
Search for `cudaErrorUnknown' in https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__TYPES.html for more information.
===== 142 failed, 159 passed, 11 skipped, 41 warnings in 801.04s (0:13:21) =====
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/203ba540-fdaf-11f1-b54c-29a4e8dce1a3.sh], exit code 1
```

</details>

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50960406345 — dark (conclusion: `failure`), 2026-12-22 03:08 UTC
- Dark since: 2026-12-22 03:08 UTC (first run of the current streak)
- Job / step: `Test vLLM vs transformers outputs (shard 0 / 4)` → `Test: pooling API and logprobs`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
configfile: pyproject.toml
plugins: platformdirs-4.16.0, random-order-1.2.0, order-1.5.0, rich-0.3.0, timeout-2.4.0, env-1.2.0, xdist-3.9.0, anyio-4.16.0, asyncio-1.5.0, rerunfailures-15.1, hf-doc-builder-0.6.0, huggingface_hub-2.8.0, opentelemet…
asyncio: mode=Mode.STRICT, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
ERROR: file or directory not found: tests/entrypoints/pooling/embed/test_online.py::test_completion_request
collecting ... collected 0 items
Running 0 items in this shard:
============================ no tests ran in 0.01s =============================
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/ba7f1850-fdb7-11f1-9f46-230c036fe91d.sh], exit code 4
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50960835385 — dark (conclusion: `failure`), 2026-12-22 03:11 UTC
- Dark since: 2026-12-22 03:11 UTC (first run of the current streak)
- Job / step: `SGLang integration (processors-and-mappings)` → `Run canonical SGLang integration tests`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
---- generated xml file: /__w/transformers/transformers/reports/results.xml ----
=========================== short test summary info ============================
FAILED test/registered/unit/utils/test_hf_transformers.py::TestNormalizeRopeScalingCompat::test_no_crash_on_dict_without_rope_type - Exception: retry() exceed maximum number of retries.
FAILED test/registered/unit/utils/test_hf_transformers.py::TestNormalizeRopeScalingCompat::test_no_crash_on_non_dict_rope_scaling - Exception: retry() exceed maximum number of retries.
FAILED test/registered/unit/utils/test_hf_transformers.py::TestNormalizeTpStyle::test_tied_embedding_plan_normalizes - Exception: retry() exceed maximum number of retries.
======== 3 failed, 96 passed, 20 warnings, 19 subtests passed in 8.96s =========
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/d9a77540-fdbe-11f1-9c7b-9785771cf173.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
