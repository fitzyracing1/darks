<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 170060 · **Generated:** 2026-12-21T00:57:22.137Z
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

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50560149159 — dark (conclusion: `failure`), 2026-12-20 00:35 UTC
- Dark since: 2026-12-19 00:34 UTC (first run of the current streak)
- Job / step: `Doc builder` → `Build and push`
- Likely cause: buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --clean" did not complete succes

<details><summary>End of the job log</summary>

```
  24 | >>> RUN doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --clean
  25 |     RUN rm -rf doc-build-dev
  26 |
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --clean" did not complete succe…
builder-caa2a012-70db-414b-a0d7-d243bae2cded/builder-caa2a012-70db-414b-a0d7-d243bae2cded0/frkjs1k3mtltcigegkrpef56l
Build summary supported!
##[error]buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --…
```

</details>

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50636568754 — dark (conclusion: `startup_failure`), 2026-12-20 14:19 UTC
- Dark since: 2026-12-19 02:19 UTC (first run of the current streak)
- Likely cause: run startup_failure

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50569725115 — dark (conclusion: `failure`), 2026-12-20 02:19 UTC
- Dark since: 2026-12-19 02:19 UTC (first run of the current streak)
- Job / step: `Pipeline CI / Pipelines (2gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-2gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50569851398 — dark (conclusion: `failure`), 2026-12-20 02:21 UTC
- Dark since: 2026-12-19 02:20 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI - Flash Attn (`.github/workflows/self-scheduled-flash-attn-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50569966559 — dark (conclusion: `failure`), 2026-12-20 02:22 UTC
- Dark since: 2026-12-19 02:21 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI (`.github/workflows/self-scheduled-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50569995703 — dark (conclusion: `failure`), 2026-12-20 02:22 UTC
- Dark since: 2026-12-19 02:22 UTC (first run of the current streak)
- Job / step: `Torch pipeline CI / PyTorch pipelines (aws-g5-4xlarge-cache)` → `Run all pipeline tests on GPU`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
FAILED tests/pipelines/test_pipelines_keypoint_matching.py::KeypointMatchingPipelineTests::test_single_pair - torch.AcceleratorError: CUDA error: unknown error
Search for `cudaErrorUnknown' in https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__TYPES.html for more information.
FAILED tests/pipelines/test_pipelines_zero_shot_audio_classification.py::ZeroShotAudioClassificationPipelineTests::test_large_model_pt - RuntimeError: cuDNN error: CUDNN_STATUS_EXECUTION_FAILED_CUDART
FAILED tests/pipelines/test_pipelines_zero_shot_audio_classification.py::ZeroShotAudioClassificationPipelineTests::test_small_model_pt - RuntimeError: cuDNN error: CUDNN_STATUS_EXECUTION_FAILED_CUDART
FAILED tests/pipelines/test_pipelines_zero_shot_audio_classification.py::ZeroShotAudioClassificationPipelineTests::test_small_model_pt_fp16 - torch.AcceleratorError: CUDA error: unknown error
Search for `cudaErrorUnknown' in https://docs.nvidia.com/cuda/cuda-runtime-api/group__CUDART__TYPES.html for more information.
===== 95 failed, 205 passed, 12 skipped, 32 warnings in 884.82s (0:14:44) ======
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/585008c0-fc1c-11f1-b63d-4b73eb61d16b.sh], exit code 1
```

</details>

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50574048122 — dark (conclusion: `failure`), 2026-12-20 03:09 UTC
- Dark since: 2026-12-19 03:08 UTC (first run of the current streak)
- Job / step: `Test vLLM transformers backend (shard 0 / 4)` → `Test: test_transformers (shard 0 / 4)`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
    check_logprobs_close(
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/transformers/fusers/test_mla.py::test_update_forward_rewrites_real_attention[None] - ValueError: expected exactly one KV expansion method call
= 1 failed, 60 passed, 2 skipped, 2 deselected, 2 xfailed, 3 warnings in 419.55s (0:06:59) =
/root/.local/share/uv/python/cpython-3.12.16-linux-x86_64-gnu/lib/python3.12/multiprocessing/resource_tracker.py:279: UserWarning: resource_tracker: There appear to be 1 leaked shared_memory objects to clean up at shutd…
  warnings.warn('resource_tracker: There appear to be %d '
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/85823040-fc24-11f1-979f-d1e2863ba734.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50574297388 — dark (conclusion: `failure`), 2026-12-20 03:12 UTC
- Dark since: 2026-12-19 03:10 UTC (first run of the current streak)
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
======== 3 failed, 96 passed, 20 warnings, 19 subtests passed in 9.15s =========
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/e18c50f0-fc3d-11f1-af5c-2b3cd297a468.sh], exit code 1
```

</details>

### Self-hosted runner (GCP TPU scheduled CI caller) (`.github/workflows/self-scheduled-gcp-tpu-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50570152007 — dark (conclusion: `failure`), 2026-12-20 02:24 UTC
- Dark since: 2026-12-20 02:24 UTC (first run of the current streak)
- Job / step: `Pipeline CI / PyTorch pipelines (multi-gpu) / Tests (multi-gpu, 0)` → `Run the tests (multi-gpu)`
- Likely cause: [03:36:09] done in 4009 s

<details><summary>End of the job log</summary>

```
overlay              587G   28G  560G   5% /
10.61.112.146:/vol1  984G  850G   84G  92% /mnt/cache
tmpfs                 16G     0   16G   0% /dev/shm
Hub cache on the local disk (560 GB free)
[02:29:19] multi-gpu: 1 folders, 1 worker(s)
[03:36:09] worker 0: pipelines took 4009 s, exit code 1, 0 left
[03:36:09] done in 4009 s
##[error]Process completed with exit code 1.
```

</details>

### vLLM Integration Tests (GPU) (`.github/workflows/vllm-ci-gpu-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50573911933 — dark (conclusion: `failure`), 2026-12-20 03:07 UTC
- Dark since: 2026-12-20 03:07 UTC (first run of the current streak)
- Job / step: `Test vLLM transformers backend (shard 0 / 4)` → `Test: test_transformers (shard 0 / 4)`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
E           ValueError: expected exactly one KV expansion method call
vllm/model_executor/models/transformers/fusers/mla.py:113: ValueError
------------------------------ Captured log call -------------------------------
WARNING  transformers.modeling_utils:logging.py:340 You tried to access the `AttentionInterface` with a `config._attn_implementation` set to `None`. This is expected if you use an Attention Module as a standalone Module…
=========================== short test summary info ============================
FAILED tests/models/transformers/fusers/test_mla.py::test_update_forward_rewrites_real_attention[None] - ValueError: expected exactly one KV expansion method call
=================== 1 failed, 44 passed, 2 xfailed in 16.99s ===================
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/d7b27340-fc22-11f1-833a-416ecd980ad2.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
