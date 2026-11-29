<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169340 · **Generated:** 2026-11-29T06:44:09.141Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** workflow failed to start (config/permissions on their side)
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: 8 workflows dark on main ("Self-hosted runner (nightly-past-ci-caller)", "PR CI", "Build docker images (scheduled)", +5 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46215506406 — dark (conclusion: `startup_failure`), 2026-11-29 02:22 UTC
- Dark since: 2026-11-28 02:21 UTC (first run of the current streak)
- Likely cause: run startup_failure

### PR CI (`.github/workflows/pr-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46149990137 — dark (conclusion: `failure`), 2026-11-28 13:30 UTC
- Dark since: 2026-11-28 12:08 UTC (first run of the current streak)
- Job / step: `pr-ci / tests_non_model / tests_non_model [shard 1/8]` → `Run tests`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
SKIPPED [1] tests/pipelines/test_pipelines_any_to_any.py:332: test is pipeline test
SKIPPED [1] tests/pipelines/test_pipelines_any_to_any.py:591: test is pipeline test
SKIPPED [1] tests/pipelines/test_pipelines_any_to_any.py:97: test is pipeline test
SKIPPED [1] tests/pipelines/test_pipelines_any_to_any.py:233: test is pipeline test
FAILED tests/kernels/test_kernels.py::TestAttentionKernelRegistration::test_lazy_import_flash_attention_retries_failed_kernel_load - AssertionError: 'org/model' unexpectedly found in ['flash_attention_4', 'flash_attenti…
====== 1 failed, 256 passed, 146 skipped, 5 warnings in 106.55s (0:01:46) ======
OTEL TRACE END trace_id=394a324f02b6f0d44e516d26e9bff590 service=pytest-observability job=tests_non_model exporter_version=0.1.0+gca2e2ae exit_code=1
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/6789fcd0-eb30-11f1-9ae5-9f2e98401553.sh], exit code 1
```

</details>

### Build docker images (scheduled) (`.github/workflows/build-docker-images.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46207697371 — dark (conclusion: `failure`), 2026-11-29 00:42 UTC
- Dark since: 2026-11-29 00:42 UTC (first run of the current streak)
- Job / step: `Cache Latest Pytorch (AMD) Image` → `Pull and save docker image to cache`
- Likely cause: failed to save image: invalid output path: stat /mnt/image-cache: no such file or directory

<details><summary>End of the job log</summary>

```
96538f92cc91: Pull complete
a3e3dfdeb455: Pull complete
Digest: sha256:04e76e24a256110d7fa6816389bc2e6555b3577b1a96dfe2bba03b1264385a6a
Status: Downloaded newer image for huggingface/transformers-pytorch-amd-gpu:latest
docker.io/huggingface/transformers-pytorch-amd-gpu:latest
Saving to temp file: /mnt/image-cache/transformers-pytorch-amd-gpu.tar.tmp
failed to save image: invalid output path: stat /mnt/image-cache: no such file or directory
##[error]Process completed with exit code 1.
```

</details>

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46215527234 — dark (conclusion: `failure`), 2026-11-29 02:22 UTC
- Dark since: 2026-11-29 02:22 UTC (first run of the current streak)
- Job / step: `Pipeline CI / Pipelines (2gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-2gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46215644533 — dark (conclusion: `failure`), 2026-11-29 02:24 UTC
- Dark since: 2026-11-29 02:24 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI - Flash Attn (`.github/workflows/self-scheduled-flash-attn-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46215737189 — dark (conclusion: `failure`), 2026-11-29 02:25 UTC
- Dark since: 2026-11-29 02:25 UTC (first run of the current streak)
- Job / step: `Model CI / run_models_gpu (aws-g5-4xlarge-cache, 0) / run_models_gpu (models/axk1)` → `Run all tests on GPU`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
drwxr-xr-x. 3 root root    72 Nov 29 02:48 reports
drwxr-xr-x. 3 root root    84 Nov 28 00:39 scripts
-rw-r--r--. 1 root root 12787 Nov 29 02:47 setup.py
drwxr-xr-x. 1 root root    67 Nov 28 00:39 src
-rw-r--r--. 1 root root 26614 Nov 29 02:48 test_outputs.txt
drwxr-xr-x. 1 root root  4096 Nov 29 02:48 tests
drwxr-xr-x. 1 root root    33 Nov 28 00:39 utils
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/568ffb40-eb9f-11f1-86ff-2b14dfbfdd42.sh], exit code 1
```

</details>

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46219166307 — dark (conclusion: `failure`), 2026-11-29 03:10 UTC
- Dark since: 2026-11-29 03:10 UTC (first run of the current streak)
- Job / step: `Test vLLM multimodal processing (shard 1 / 4)` → `Test: multimodal processing (shard 1 / 4)`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
        151656,
        151656,
        151656,
        151653,
  +     151653,
    ]
===== 6 failed, 604 passed, 25 skipped, 615 warnings in 2590.92s (0:43:10) =====
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/85796c80-eba3-11f1-a425-eba6e3e9e55f.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46219367919 — dark (conclusion: `failure`), 2026-11-29 03:13 UTC
- Dark since: 2026-11-29 03:13 UTC (first run of the current streak)
- Job / step: `SGLang integration (processors-and-mappings)` → `Run canonical SGLang integration tests`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
---- generated xml file: /__w/transformers/transformers/reports/results.xml ----
=========================== short test summary info ============================
FAILED test/registered/unit/utils/test_hf_transformers.py::TestNormalizeRopeScalingCompat::test_no_crash_on_dict_without_rope_type - Exception: retry() exceed maximum number of retries.
FAILED test/registered/unit/utils/test_hf_transformers.py::TestNormalizeRopeScalingCompat::test_no_crash_on_non_dict_rope_scaling - Exception: retry() exceed maximum number of retries.
FAILED test/registered/unit/utils/test_hf_transformers.py::TestNormalizeTpStyle::test_tied_embedding_plan_normalizes - Exception: retry() exceed maximum number of retries.
======== 3 failed, 95 passed, 19 warnings, 17 subtests passed in 8.74s =========
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/8f1b6490-ebae-11f1-9105-99a305bb5bbe.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
