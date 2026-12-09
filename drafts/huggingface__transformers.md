<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169783 · **Generated:** 2026-12-09T06:53:56.685Z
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

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48212491637 — dark (conclusion: `startup_failure`), 2026-12-09 02:22 UTC
- Dark since: 2026-12-09 02:22 UTC (first run of the current streak)
- Likely cause: run startup_failure

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48212536405 — dark (conclusion: `failure`), 2026-12-09 02:22 UTC
- Dark since: 2026-12-09 02:22 UTC (first run of the current streak)
- Job / step: `DeepSpeed CI / Intel Gaudi deepspeed tests (1gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-1gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48212733222 — dark (conclusion: `failure`), 2026-12-09 02:23 UTC
- Dark since: 2026-12-09 02:23 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48219118629 — dark (conclusion: `failure`), 2026-12-09 03:12 UTC
- Dark since: 2026-12-09 03:12 UTC (first run of the current streak)
- Job / step: `Test vLLM multimodal processing (shard 0 / 4)` → `Test: multimodal processing (shard 0 / 4)`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
FAILED tests/models/multimodal/processing/test_glm4_1v.py::test_get_max_video_frames_matches_glm_resize[100352000-124988-21] - assert 79 == 21
FAILED tests/models/multimodal/processing/test_qwen3_vl.py::test_dummy_video_covers_request_when_shortest_edge_floor_exceeds_cap - assert 6 >= 8
 +  where 6 = get_num_embeds()
 +    where get_num_embeds = PlaceholderRange(offset=0, length=22, is_embed=tensor([False, False, False, False, False, False, False,  True,  True,  True,\n        False, False, False, False, False, False, False, False, …
 +  and   8 = get_num_embeds()
 +    where get_num_embeds = PlaceholderRange(offset=0, length=24, is_embed=tensor([False, False, False, False, False, False, False,  True,  True,  True,\n         True, False, False, False, False, False, False, False, …
===== 2 failed, 563 passed, 24 skipped, 292 warnings in 2881.84s (0:48:01) =====
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/38e5e530-f380-11f1-9c2e-e1007fa98982.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48219560690 — dark (conclusion: `failure`), 2026-12-09 03:16 UTC
- Dark since: 2026-12-09 03:16 UTC (first run of the current streak)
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
======== 3 failed, 96 passed, 20 warnings, 19 subtests passed in 8.61s =========
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/3d4a4860-f38e-11f1-8d2c-632542cb9764.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
