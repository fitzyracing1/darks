<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169737 · **Generated:** 2026-12-08T06:46:47.360Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** workflow failed to start (config/permissions on their side)
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("Build docker images (scheduled)", "Self-hosted runner (nightly-past-ci-caller)", "Self-hosted runner (Intel Gaudi3 scheduled CI caller)", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Build docker images (scheduled) (`.github/workflows/build-docker-images.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47955631192 — dark (conclusion: `failure`), 2026-12-08 00:39 UTC
- Dark since: 2026-12-08 00:39 UTC (first run of the current streak)
- Job / step: `Cache Latest Pytorch (AMD) Image` → `Pull and save docker image to cache`
- Likely cause: failed to save image: invalid output path: stat /mnt/image-cache: no such file or directory

<details><summary>End of the job log</summary>

```
f1b43623ea63: Pull complete
df280b26a7eb: Pull complete
Digest: sha256:54debb0ea4396e91911f4b2e9a797a56e10f6d264e34aec877e1e3e7bdbed9c5
Status: Downloaded newer image for huggingface/transformers-pytorch-amd-gpu:latest
docker.io/huggingface/transformers-pytorch-amd-gpu:latest
Saving to temp file: /mnt/image-cache/transformers-pytorch-amd-gpu.tar.tmp
failed to save image: invalid output path: stat /mnt/image-cache: no such file or directory
##[error]Process completed with exit code 1.
```

</details>

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47970286939 — dark (conclusion: `startup_failure`), 2026-12-08 02:22 UTC
- Dark since: 2026-12-08 02:22 UTC (first run of the current streak)
- Likely cause: run startup_failure

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47970374983 — dark (conclusion: `failure`), 2026-12-08 02:23 UTC
- Dark since: 2026-12-08 02:23 UTC (first run of the current streak)
- Job / step: `DeepSpeed CI / Intel Gaudi deepspeed tests (1gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-1gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47970515337 — dark (conclusion: `failure`), 2026-12-08 02:24 UTC
- Dark since: 2026-12-08 02:24 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI - Flash Attn (`.github/workflows/self-scheduled-flash-attn-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47970739271 — dark (conclusion: `failure`), 2026-12-08 02:25 UTC
- Dark since: 2026-12-08 02:25 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47976662426 — dark (conclusion: `failure`), 2026-12-08 03:10 UTC
- Dark since: 2026-12-08 03:10 UTC (first run of the current streak)
- Job / step: `Test vLLM multimodal processing (shard 1 / 4)` → `Test: multimodal processing (shard 1 / 4)`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
          Read more about it in the
          [FastAPI docs for Lifespan Events](https://fastapi.tiangolo.com/advanced/events/).
    @app.on_event("shutdown")
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/multimodal/processing/test_glm4_1v.py::test_get_max_video_frames_matches_glm_resize[47040000-124988-11] - assert 23 == 11
===== 1 failed, 625 passed, 24 skipped, 616 warnings in 2664.84s (0:44:24) =====
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/b5708a90-f2b5-11f1-888b-a1e095ef5314.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47977028730 — dark (conclusion: `failure`), 2026-12-08 03:12 UTC
- Dark since: 2026-12-08 03:12 UTC (first run of the current streak)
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
======== 3 failed, 96 passed, 20 warnings, 19 subtests passed in 16.40s ========
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/29823330-f2bf-11f1-bde1-97158aa3ff0d.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
