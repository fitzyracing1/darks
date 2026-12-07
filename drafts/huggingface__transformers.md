<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169714 · **Generated:** 2026-12-07T06:57:43.839Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** workflow failed to start (config/permissions on their side)
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("Self-hosted runner (nightly-past-ci-caller)", "vLLM Integration Tests", "SGLang Integration Tests", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47735303703 — dark (conclusion: `startup_failure`), 2026-12-07 02:23 UTC
- Dark since: 2026-12-05 02:21 UTC (first run of the current streak)
- Likely cause: run startup_failure

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47740654700 — dark (conclusion: `failure`), 2026-12-07 03:11 UTC
- Dark since: 2026-12-05 03:09 UTC (first run of the current streak)
- Job / step: `Test vLLM multimodal processing (shard 3 / 4)` → `Test: multimodal processing (shard 3 / 4)`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
    torch._C._set_onednn_allow_tf32(_allow_tf32)
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/multimodal/processing/test_glm4_1v.py::test_get_max_video_frames_matches_glm_resize[47040000-30000-24] - assert 23 == 24
FAILED tests/models/multimodal/processing/test_glm5next.py::test_rust_engine_encoder_profile_builds_dummies[video] - AssertionError: assert 30 == 1
 +  where 30 = len([('video', {'video_grid_thw': MultiModalFieldElem(data=tensor([  1, 160, 200]), field=MultiModalBatchedField(keep_on_cpu=True), skip_mm_cache=False), 'pixel_values_videos': MultiModalFieldElem(data=te…
===== 2 failed, 589 passed, 23 skipped, 324 warnings in 2329.56s (0:38:49) =====
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/e12091e0-f1ec-11f1-9ca9-6f54e668a175.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47741100081 — dark (conclusion: `failure`), 2026-12-07 03:15 UTC
- Dark since: 2026-12-05 03:12 UTC (first run of the current streak)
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
======== 3 failed, 96 passed, 20 warnings, 19 subtests passed in 8.76s =========
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/6f7b5030-f1f5-11f1-a24c-43fdb2f20a7e.sh], exit code 1
```

</details>

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47735345488 — dark (conclusion: `failure`), 2026-12-07 02:24 UTC
- Dark since: 2026-12-06 02:22 UTC (first run of the current streak)
- Job / step: `Pipeline CI / Pipelines (1gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-1gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47735499420 — dark (conclusion: `failure`), 2026-12-07 02:25 UTC
- Dark since: 2026-12-06 02:24 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI - Flash Attn (`.github/workflows/self-scheduled-flash-attn-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47735621918 — dark (conclusion: `failure`), 2026-12-07 02:26 UTC
- Dark since: 2026-12-06 02:25 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Slow tests on important models (on Push - A10) (`.github/workflows/push-important-models.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47751761672 — dark (conclusion: `failure`), 2026-12-07 04:47 UTC
- Dark since: 2026-12-07 04:47 UTC (first run of the current streak)
- Job / step: `Model CI / run_models_gpu (aws-g5-12xlarge-cache, 1) / run_models_gpu (models/mistral3)` → `Run all tests on GPU`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
drwxr-xr-x.  3 root root     75 Dec  7 04:49 reports
drwxr-xr-x.  3 root root     84 Dec  7 00:43 scripts
-rw-r--r--.  1 root root  12787 Dec  7 00:43 setup.py
drwxr-xr-x.  1 root root     67 Dec  7 00:43 src
-rw-r--r--.  1 root root 188713 Dec  7 05:03 test_outputs.txt
drwxr-xr-x.  1 root root    111 Dec  7 04:49 tests
drwxr-xr-x.  1 root root     56 Dec  7 04:49 utils
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/95da2bd0-f1f9-11f1-a394-05c7012ec210.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
