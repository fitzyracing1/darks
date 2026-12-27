<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 170379 · **Generated:** 2026-12-27T06:41:00.095Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** workflow failed to start (config/permissions on their side)
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: 10 workflows dark on main ("Build docker images (scheduled)", "Self-hosted runner (nightly-past-ci-caller)", "Self-hosted runner (Intel Gaudi3 scheduled CI caller)", +7 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Build docker images (scheduled) (`.github/workflows/build-docker-images.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/51871773166 — dark (conclusion: `failure`), 2026-12-26 00:36 UTC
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
builder-cdc3f001-d2a3-4d3c-9ca3-eb31983bdd26/builder-cdc3f001-d2a3-4d3c-9ca3-eb31983bdd260/mq0d4arzk43d46e8alg9em3u2
Build summary supported!
##[error]buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --…
```

</details>

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52043679998 — dark (conclusion: `startup_failure`), 2026-12-27 02:21 UTC
- Dark since: 2026-12-25 02:21 UTC (first run of the current streak)
- Likely cause: run startup_failure

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52043689336 — dark (conclusion: `failure`), 2026-12-27 02:21 UTC
- Dark since: 2026-12-25 02:21 UTC (first run of the current streak)
- Job / step: `DeepSpeed CI / Intel Gaudi deepspeed tests (2gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-2gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52043848450 — dark (conclusion: `failure`), 2026-12-27 02:22 UTC
- Dark since: 2026-12-25 02:22 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI - Flash Attn (`.github/workflows/self-scheduled-flash-attn-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52043978875 — dark (conclusion: `failure`), 2026-12-27 02:23 UTC
- Dark since: 2026-12-25 02:24 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI (`.github/workflows/self-scheduled-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/51883449502 — dark (conclusion: `failure`), 2026-12-26 02:23 UTC
- Dark since: 2026-12-25 02:24 UTC (first run of the current streak)
- Job / step: `Torch pipeline CI / PyTorch pipelines (aws-g5-4xlarge-cache)` → `Run all pipeline tests on GPU`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
Search for `cudaErrorUnknown' in https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__TYPES.html for more information.
FAILED tests/pipelines/test_pipelines_keypoint_matching.py::KeypointMatchingPipelineTests::test_single_pair - torch.AcceleratorError: CUDA error: unknown error
Search for `cudaErrorUnknown' in https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__TYPES.html for more information.
FAILED tests/pipelines/test_pipelines_zero_shot_audio_classification.py::ZeroShotAudioClassificationPipelineTests::test_large_model_pt - RuntimeError: cuDNN error: CUDNN_STATUS_EXECUTION_FAILED_CUDART
FAILED tests/pipelines/test_pipelines_zero_shot_audio_classification.py::ZeroShotAudioClassificationPipelineTests::test_small_model_pt - RuntimeError: cuDNN error: CUDNN_STATUS_EXECUTION_FAILED_CUDART
FAILED tests/pipelines/test_pipelines_zero_shot_audio_classification.py::ZeroShotAudioClassificationPipelineTests::test_small_model_pt_fp16 - RuntimeError: CUDA error: CUBLAS_STATUS_INTERNAL_ERROR when calling `cublasGe…
===== 95 failed, 205 passed, 12 skipped, 32 warnings in 831.89s (0:13:51) ======
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/7b542c00-00d3-11f2-b44f-51a73e891040.sh], exit code 1
```

</details>

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52048729631 — dark (conclusion: `failure`), 2026-12-27 03:09 UTC
- Dark since: 2026-12-25 03:09 UTC (first run of the current streak)
- Job / step: `Test vLLM multimodal processing (shard 3 / 4)` → `Test: multimodal processing (shard 3 / 4)`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
  /opt/venv312/lib/python3.12/site-packages/torch/backends/mkldnn/__init__.py:96: UserWarning: TF32 acceleration on top of oneDNN is available for Intel GPUs. The current Torch version does not have Intel GPU Support. (…
    torch._C._set_onednn_allow_tf32(_allow_tf32)
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/multimodal/processing/test_glm5next.py::test_rust_engine_encoder_profile_builds_dummies[video] - AssertionError: assert 45 == 1
 +  where 45 = len([('video', {'pixel_values_videos': MultiModalFieldElem(data=tensor([[0., 0., 0.,  ..., 0., 0., 0.],\n        [0., 0., 0.,  ..., 0., 0., 0.],\n        [0., 0., 0.,  ..., 0., 0., 0.],\n        ...,\n   …
===== 1 failed, 643 passed, 25 skipped, 83 warnings in 2565.43s (0:42:45) ======
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/ae0cacf0-01a3-11f2-9010-09641737bda2.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/52048997452 — dark (conclusion: `failure`), 2026-12-27 03:12 UTC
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
======== 3 failed, 96 passed, 20 warnings, 19 subtests passed in 9.18s =========
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/4c108360-01ac-11f2-af6a-dd104a92e880.sh], exit code 1
```

</details>

### Self-hosted runner (GCP TPU scheduled CI caller) (`.github/workflows/self-scheduled-gcp-tpu-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/51883639386 — dark (conclusion: `failure`), 2026-12-26 02:24 UTC
- Dark since: 2026-12-26 02:24 UTC (first run of the current streak)
- Job / step: `Pipeline CI / PyTorch pipelines (single-gpu) / Tests (single-gpu, 0)` → `Run the tests (single-gpu)`
- Likely cause: [03:30:44] done in 3637 s

<details><summary>End of the job log</summary>

```
overlay              587G   28G  560G   5% /
10.61.112.146:/vol1  984G  867G   68G  93% /mnt/cache
tmpfs                 16G     0   16G   0% /dev/shm
Hub cache on the local disk (560 GB free)
[02:30:08] single-gpu: 1 folders, 4 worker(s)
[03:30:44] worker 0: pipelines took 3637 s, exit code 1, 0 left
[03:30:44] done in 3637 s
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

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
