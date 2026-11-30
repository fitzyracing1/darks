<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169405 · **Generated:** 2026-11-30T06:58:00.847Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** workflow failed to start (config/permissions on their side)
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: 9 workflows dark on main ("Self-hosted runner (nightly-past-ci-caller)", "Build docker images (scheduled)", "PR CI", +6 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46340673797 — dark (conclusion: `startup_failure`), 2026-11-30 02:24 UTC
- Dark since: 2026-11-28 02:21 UTC (first run of the current streak)
- Likely cause: run startup_failure

### Build docker images (scheduled) (`.github/workflows/build-docker-images.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46330610682 — dark (conclusion: `failure`), 2026-11-30 00:43 UTC
- Dark since: 2026-11-30 00:43 UTC (first run of the current streak)
- Job / step: `Cache Latest Pytorch (AMD) Image` → `Pull and save docker image to cache`
- Likely cause: failed to save image: invalid output path: stat /mnt/image-cache: no such file or directory

<details><summary>End of the job log</summary>

```
d0a7069fee52: Pull complete
dd2a6ccb3572: Pull complete
Digest: sha256:5deea7ad1ffdc93d1a3ae8646150bfb3d33ac86f469024ab55e26dcdd10534b8
Status: Downloaded newer image for huggingface/transformers-pytorch-amd-gpu:latest
docker.io/huggingface/transformers-pytorch-amd-gpu:latest
Saving to temp file: /mnt/image-cache/transformers-pytorch-amd-gpu.tar.tmp
failed to save image: invalid output path: stat /mnt/image-cache: no such file or directory
##[error]Process completed with exit code 1.
```

</details>

### PR CI (`.github/workflows/pr-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46337617526 — dark (conclusion: `failure`), 2026-11-30 01:54 UTC
- Dark since: 2026-11-30 01:54 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Slow tests on important models (on Push - A10) (`.github/workflows/push-important-models.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46337617863 — dark (conclusion: `failure`), 2026-11-30 01:54 UTC
- Dark since: 2026-11-30 01:54 UTC (first run of the current streak)
- Job / step: `Model CI / run_models_gpu (aws-g5-12xlarge-cache, 0) / run_models_gpu (models/gemma3n)` → `Run all tests on GPU`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
drwxr-xr-x. 3 root root     74 Nov 30 01:57 reports
drwxr-xr-x. 3 root root     84 Nov 28 00:39 scripts
-rw-r--r--. 1 root root  12787 Nov 30 01:57 setup.py
drwxr-xr-x. 1 root root     67 Nov 28 00:39 src
-rw-r--r--. 1 root root 396902 Nov 30 02:13 test_outputs.txt
drwxr-xr-x. 1 root root   4096 Nov 30 01:57 tests
drwxr-xr-x. 1 root root     56 Nov 30 01:57 utils
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/7123f200-ec61-11f1-8812-0dace469183f.sh], exit code 1
```

</details>

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46340683640 — dark (conclusion: `failure`), 2026-11-30 02:24 UTC
- Dark since: 2026-11-30 02:24 UTC (first run of the current streak)
- Job / step: `Pipeline CI / Pipelines (1gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-1gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46340830719 — dark (conclusion: `failure`), 2026-11-30 02:25 UTC
- Dark since: 2026-11-30 02:25 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI - Flash Attn (`.github/workflows/self-scheduled-flash-attn-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46340929900 — dark (conclusion: `failure`), 2026-11-30 02:26 UTC
- Dark since: 2026-11-30 02:26 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46345549866 — dark (conclusion: `failure`), 2026-11-30 03:12 UTC
- Dark since: 2026-11-30 03:12 UTC (first run of the current streak)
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
===== 6 failed, 604 passed, 25 skipped, 615 warnings in 2664.34s (0:44:24) =====
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/9a0b7020-ec6c-11f1-bfc6-635ddd5de4ea.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46345965290 — dark (conclusion: `failure`), 2026-11-30 03:15 UTC
- Dark since: 2026-11-30 03:15 UTC (first run of the current streak)
- Job / step: `SGLang integration (processors-and-mappings)` → `Run canonical SGLang integration tests`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
---- generated xml file: /__w/transformers/transformers/reports/results.xml ----
=========================== short test summary info ============================
FAILED test/registered/unit/utils/test_hf_transformers.py::TestNormalizeRopeScalingCompat::test_no_crash_on_dict_without_rope_type - Exception: retry() exceed maximum number of retries.
FAILED test/registered/unit/utils/test_hf_transformers.py::TestNormalizeRopeScalingCompat::test_no_crash_on_non_dict_rope_scaling - Exception: retry() exceed maximum number of retries.
FAILED test/registered/unit/utils/test_hf_transformers.py::TestNormalizeTpStyle::test_tied_embedding_plan_normalizes - Exception: retry() exceed maximum number of retries.
======== 3 failed, 95 passed, 19 warnings, 17 subtests passed in 8.81s =========
sys:1: DeprecationWarning: builtin type swigvarlink has no __module__ attribute
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/07cc8a10-ec75-11f1-a3ce-e1b99b278755.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
