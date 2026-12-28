<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 170435 · **Generated:** 2026-12-28T06:52:34.343Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** workflow failed to start (config/permissions on their side)
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: 11 workflows dark on main ("Build docker images (scheduled)", "Self-hosted runner (nightly-past-ci-caller)", "Self-hosted runner (Intel Gaudi3 scheduled CI caller)", +8 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Build docker images (scheduled) (`.github/workflows/build-docker-images.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52196492834 — dark (conclusion: `failure`), 2026-12-28 00:39 UTC
- Dark since: 2026-12-25 00:36 UTC (first run of the current streak)
- Job / step: `Doc builder` → `Build and push`
- Likely cause: buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --clean" did not complete succes

<details><summary>End of the job log</summary>

```
  24 | >>> RUN doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --clean
  25 |     RUN rm -rf doc-build-dev
  26 |
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --clean" did not complete succe…
builder-681ad2be-fc90-46e8-99bb-774bcce33704/builder-681ad2be-fc90-46e8-99bb-774bcce337040/lrnp9adbannl2oo4ozv7gu54h
Build summary supported!
##[error]buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --…
```

</details>

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52208990680 — dark (conclusion: `startup_failure`), 2026-12-28 02:22 UTC
- Dark since: 2026-12-25 02:21 UTC (first run of the current streak)
- Likely cause: run startup_failure

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52209025194 — dark (conclusion: `failure`), 2026-12-28 02:22 UTC
- Dark since: 2026-12-25 02:21 UTC (first run of the current streak)
- Job / step: `DeepSpeed CI / Intel Gaudi deepspeed tests (2gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-2gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52209203197 — dark (conclusion: `failure`), 2026-12-28 02:24 UTC
- Dark since: 2026-12-25 02:22 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI - Flash Attn (`.github/workflows/self-scheduled-flash-attn-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52209289936 — dark (conclusion: `failure`), 2026-12-28 02:24 UTC
- Dark since: 2026-12-25 02:24 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI (`.github/workflows/self-scheduled-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52044027777 — dark (conclusion: `failure`), 2026-12-27 02:24 UTC
- Dark since: 2026-12-25 02:24 UTC (first run of the current streak)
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
===== 142 failed, 159 passed, 11 skipped, 41 warnings in 813.42s (0:13:33) =====
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/58d4a1d0-019d-11f2-b181-9f93634a8089.sh], exit code 1
```

</details>

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52214856545 — dark (conclusion: `failure`), 2026-12-28 03:10 UTC
- Dark since: 2026-12-25 03:09 UTC (first run of the current streak)
- Job / step: `Test vLLM tokenizers, chat templates and configs` → `Test: configs`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
tests/config/test_model_arch_config.py::test_base_model_arch_config[nvidia/Llama-3_3-Nemotron-Super-49B-v1]
  /__w/transformers/transformers/transformers/src/transformers/configuration_utils.py:743: FutureWarning: `rope_scaling` is deprecated and will be removed in a future version. Set `rope_parameters` instead, with `rope_t…
    warnings.warn(
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/config/test_model_arch_config.py::test_shared_class_architecture[sarvam_mla-SarvamMLAForCausalLM] - TypeError: 'NoneType' object is not subscriptable
====== 1 failed, 280 passed, 1 deselected, 1 warning in 573.84s (0:09:33) ======
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/26a384f0-0270-11f2-ba0f-2dedcc7d09a8.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52215205760 — dark (conclusion: `failure`), 2026-12-28 03:13 UTC
- Dark since: 2026-12-25 03:11 UTC (first run of the current streak)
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
======== 3 failed, 96 passed, 20 warnings, 19 subtests passed in 8.40s =========
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/d71196b0-0275-11f2-9f9b-55211bea48ed.sh], exit code 1
```

</details>

### Self-hosted runner (GCP TPU scheduled CI caller) (`.github/workflows/self-scheduled-gcp-tpu-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52044208839 — dark (conclusion: `failure`), 2026-12-27 02:25 UTC
- Dark since: 2026-12-27 02:25 UTC (first run of the current streak)
- Job / step: `Pipeline CI / PyTorch pipelines (multi-gpu) / Tests (multi-gpu, 0)` → `Run the tests (multi-gpu)`
- Likely cause: [03:38:28] done in 4019 s

<details><summary>End of the job log</summary>

```
overlay              587G   28G  560G   5% /
10.61.112.146:/vol1  984G  868G   66G  93% /mnt/cache
tmpfs                 16G     0   16G   0% /dev/shm
Hub cache on the local disk (560 GB free)
[02:31:29] multi-gpu: 1 folders, 1 worker(s)
[03:38:28] worker 0: pipelines took 4019 s, exit code 1, 0 left
[03:38:28] done in 4019 s
##[error]Process completed with exit code 1.
```

</details>

### vLLM Integration Tests (GPU) (`.github/workflows/vllm-ci-gpu-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52048505612 — dark (conclusion: `failure`), 2026-12-27 03:07 UTC
- Dark since: 2026-12-27 03:07 UTC (first run of the current streak)
- Job / step: `Test vLLM tokenizers, chat templates and configs` → `Test: configs`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
tests/config/test_model_arch_config.py::test_base_model_arch_config[nvidia/Llama-3_3-Nemotron-Super-49B-v1]
  /__w/transformers/transformers/transformers/src/transformers/configuration_utils.py:743: FutureWarning: `rope_scaling` is deprecated and will be removed in a future version. Set `rope_parameters` instead, with `rope_t…
    warnings.warn(
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/config/test_model_arch_config.py::test_shared_class_architecture[sarvam_mla-SarvamMLAForCausalLM] - TypeError: 'NoneType' object is not subscriptable
===== 1 failed, 280 passed, 1 deselected, 19 warnings in 556.54s (0:09:16) =====
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/4cadee20-01a7-11f2-9690-a3c0314ecd48.sh], exit code 1
```

</details>

### PR CI (`.github/workflows/pr-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52211713876 — dark (conclusion: `failure`), 2026-12-28 02:44 UTC
- Dark since: 2026-12-28 02:44 UTC (first run of the current streak)
- Job / step: `pr-ci / tests_tokenization / tests_tokenization [shard 5/8]` → `Run tests`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
SKIPPED [1] tests/models/pegasus/test_tokenization_pegasus.py:53: Test expects BigBird-Pegasus-specific vocabulary
SKIPPED [1] tests/models/parakeet/test_tokenization_parakeet.py:37: This test does not apply to ParakeetTokenizer. More details in the test docstring itself.
SKIPPED [1] tests/models/parakeet/test_tokenization_parakeet.py:49: ParakeetTokenizer doesn't have tokenizer_file in its signature.
SKIPPED [1] tests/models/parakeet/test_tokenization_parakeet.py:45: This needs a slow tokenizer. Parakeet does not have one!
FAILED tests/models/plbart/test_tokenization_plbart.py::PLBartPythonEnIntegrationTest::test_python_en_tokenizer_truncation - AssertionError: 50003 != 50002
============ 1 failed, 627 passed, 75 skipped in 232.10s (0:03:52) =============
OTEL TRACE END trace_id=981819faa22ee595c4f59c9f540cafd0 service=pytest-observability job=tests_tokenization exporter_version=0.1.0+g4d8499d exit_code=1
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/1e3d6b70-0269-11f2-a19e-918c2b650639.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
