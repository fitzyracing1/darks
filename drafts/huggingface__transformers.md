<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 170031 · **Generated:** 2026-12-20T00:49:26.794Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** workflow failed to start (config/permissions on their side)
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: 9 workflows dark on main ("Build docker images (scheduled)", "Self-hosted runner (nightly-past-ci-caller)", "Self-hosted runner (Intel Gaudi3 scheduled CI caller)", +6 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Build docker images (scheduled) (`.github/workflows/build-docker-images.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50419007242 — dark (conclusion: `failure`), 2026-12-19 00:34 UTC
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
builder-1488e8ac-ff77-4bcf-abb7-6eddaa43a2a3/builder-1488e8ac-ff77-4bcf-abb7-6eddaa43a2a30/720oa140k91prbv7bxqphiez4
Build summary supported!
##[error]buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --…
```

</details>

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50497855859 — dark (conclusion: `startup_failure`), 2026-12-19 14:17 UTC
- Dark since: 2026-12-19 02:19 UTC (first run of the current streak)
- Likely cause: run startup_failure

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50430852575 — dark (conclusion: `failure`), 2026-12-19 02:19 UTC
- Dark since: 2026-12-19 02:19 UTC (first run of the current streak)
- Job / step: `DeepSpeed CI / Intel Gaudi deepspeed tests (1gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-1gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50431010518 — dark (conclusion: `failure`), 2026-12-19 02:20 UTC
- Dark since: 2026-12-19 02:20 UTC (first run of the current streak)
- Job / step: `Call doctest jobs (docs/source/en, docs/source/en/community_integrations, docs/source/en/internal... / run_doctests (docs/source/en/community_integrations)` → `Update clone`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
(node:360) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
(node:360) [DEP0169] DeprecationWarning: `url.parse()` behavior is not standardized and prone to errors that have security implications. Use the WHATWG URL API instead. CVEs are not issued for `url.parse()` vulnerabilit…
(node:415) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
(node:415) [DEP0169] DeprecationWarning: `url.parse()` behavior is not standardized and prone to errors that have security implications. Use the WHATWG URL API instead. CVEs are not issued for `url.parse()` vulnerabilit…
fatal: unable to access 'https://github.com/huggingface/transformers/': SSL connection timeout
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/b0407e30-fb53-11f1-b8d0-49cdaa859498.sh], exit code 128
```

</details>

### Nvidia CI - Flash Attn (`.github/workflows/self-scheduled-flash-attn-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50431132340 — dark (conclusion: `failure`), 2026-12-19 02:21 UTC
- Dark since: 2026-12-19 02:21 UTC (first run of the current streak)
- Job / step: `Model CI / run_models_gpu (aws-g5-12xlarge-cache, 1) / run_models_gpu (models/hgnet_v2)` → `Update clone`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
(node:450) [DEP0169] DeprecationWarning: `url.parse()` behavior is not standardized and prone to errors that have security implications. Use the WHATWG URL API instead. CVEs are not issued for `url.parse()` vulnerabilit…
models/hgnet_v2
models_hgnet_v2
(node:469) [DEP0040] DeprecationWarning: The `punycode` module is deprecated. Please use a userland alternative instead.
(Use `node --trace-deprecation ...` to show where the warning was created)
(node:469) [DEP0169] DeprecationWarning: `url.parse()` behavior is not standardized and prone to errors that have security implications. Use the WHATWG URL API instead. CVEs are not issued for `url.parse()` vulnerabilit…
fatal: unable to access 'https://github.com/huggingface/transformers/': SSL connection timeout
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/fb1d80d0-fb56-11f1-b3fb-b94d21ea9366.sh], exit code 128
```

</details>

### Nvidia CI (`.github/workflows/self-scheduled-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50431176470 — dark (conclusion: `failure`), 2026-12-19 02:22 UTC
- Dark since: 2026-12-19 02:22 UTC (first run of the current streak)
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
===== 143 failed, 158 passed, 11 skipped, 41 warnings in 780.06s (0:13:00) =====
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/559cc1f0-fb53-11f1-afe1-1591e562e19f.sh], exit code 1
```

</details>

### Self-hosted runner (GCP TPU scheduled CI caller) (`.github/workflows/self-scheduled-gcp-tpu-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50431392911 — dark (conclusion: `failure`), 2026-12-19 02:24 UTC
- Dark since: 2026-12-19 02:24 UTC (first run of the current streak)
- Job / step: `Pipeline CI / PyTorch pipelines (multi-gpu) / Tests (multi-gpu, 0)` → `Run the tests (multi-gpu)`
- Likely cause: [03:31:56] done in 3730 s

<details><summary>End of the job log</summary>

```
overlay              587G   28G  560G   5% /
10.61.112.146:/vol1  984G  838G   96G  90% /mnt/cache
tmpfs                 16G     0   16G   0% /dev/shm
Hub cache on the local disk (560 GB free)
[02:29:46] multi-gpu: 1 folders, 1 worker(s)
[03:31:56] worker 0: pipelines took 3730 s, exit code 1, 0 left
[03:31:56] done in 3730 s
##[error]Process completed with exit code 1.
```

</details>

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50435786567 — dark (conclusion: `failure`), 2026-12-19 03:08 UTC
- Dark since: 2026-12-19 03:08 UTC (first run of the current streak)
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
= 3 failed, 659 passed, 11 skipped, 144 deselected, 4 warnings in 400.03s (0:06:40) =
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/76a88810-fb5e-11f1-b93a-ff141385bcbd.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/50435993107 — dark (conclusion: `failure`), 2026-12-19 03:10 UTC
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
======== 3 failed, 96 passed, 20 warnings, 19 subtests passed in 9.51s =========
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/85689860-fb61-11f1-89b1-fbd22411f330.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
