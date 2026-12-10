<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169746 · **Generated:** 2026-12-10T06:53:06.895Z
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

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48442595922 — dark (conclusion: `failure`), 2026-12-10 00:45 UTC
- Dark since: 2026-12-10 00:45 UTC (first run of the current streak)
- Job / step: `Doc builder` → `Build and push`
- Likely cause: buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --clean" did not complete succes

<details><summary>End of the job log</summary>

```
  24 | >>> RUN doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --clean
  25 |     RUN rm -rf doc-build-dev
  26 |
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --clean" did not complete succe…
builder-38d74cf5-3d88-4ab1-88da-e1ba7e02ecb6/builder-38d74cf5-3d88-4ab1-88da-e1ba7e02ecb60/apach80o362ttn881wsvmw6p7
Build summary supported!
##[error]buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --…
```

</details>

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48456750137 — dark (conclusion: `startup_failure`), 2026-12-10 02:28 UTC
- Dark since: 2026-12-10 02:28 UTC (first run of the current streak)
- Likely cause: run startup_failure

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48456783643 — dark (conclusion: `failure`), 2026-12-10 02:28 UTC
- Dark since: 2026-12-10 02:28 UTC (first run of the current streak)
- Job / step: `DeepSpeed CI / Intel Gaudi deepspeed tests (1gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-1gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48456879623 — dark (conclusion: `failure`), 2026-12-10 02:29 UTC
- Dark since: 2026-12-10 02:29 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI - Flash Attn (`.github/workflows/self-scheduled-flash-attn-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48457153959 — dark (conclusion: `failure`), 2026-12-10 02:31 UTC
- Dark since: 2026-12-10 02:31 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48462611061 — dark (conclusion: `failure`), 2026-12-10 03:12 UTC
- Dark since: 2026-12-10 03:12 UTC (first run of the current streak)
- Job / step: `Test vLLM multimodal processing (shard 3 / 4)` → `Test: multimodal processing (shard 3 / 4)`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
  /opt/venv312/lib/python3.12/site-packages/torch/backends/mkldnn/__init__.py:96: UserWarning: TF32 acceleration on top of oneDNN is available for Intel GPUs. The current Torch version does not have Intel GPU Support. (…
    torch._C._set_onednn_allow_tf32(_allow_tf32)
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/multimodal/processing/test_glm5next.py::test_rust_engine_encoder_profile_builds_dummies[video] - AssertionError: assert 30 == 1
 +  where 30 = len([('video', {'video_grid_thw': MultiModalFieldElem(data=tensor([  1, 160, 200]), field=MultiModalBatchedField(keep_on_cpu=True), skip_mm_cache=False), 'pixel_values_videos': MultiModalFieldElem(data=te…
===== 1 failed, 588 passed, 23 skipped, 324 warnings in 2449.09s (0:40:49) =====
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/ad644760-f44f-11f1-aae0-0b2ad8aa45a9.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48463080363 — dark (conclusion: `failure`), 2026-12-10 03:16 UTC
- Dark since: 2026-12-10 03:16 UTC (first run of the current streak)
- Job / step: `SGLang integration (model-loading)` → `Run canonical SGLang integration tests`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
INTERNALERROR>   File "/__w/transformers/transformers/sglang/python/sglang/srt/configs/deepseek_ocr.py", line 901, in <module>
INTERNALERROR>     AutoProcessor.register(DeepseekVLV2Config, DeepseekOCRProcessor)
INTERNALERROR>   File "/__w/transformers/transformers/transformers/src/transformers/models/auto/processing_auto.py", line 387, in register
INTERNALERROR>     PROCESSOR_MAPPING.register(config_class, processor_class, exist_ok=exist_ok)
INTERNALERROR>   File "/__w/transformers/transformers/transformers/src/transformers/models/auto/auto_factory.py", line 743, in register
INTERNALERROR>     raise ValueError(f"'{key}' is already used by a Transformers model.")
INTERNALERROR> ValueError: '<class 'sglang.srt.configs.deepseek_ocr.DeepseekVLV2Config'>' is already used by a Transformers model.
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/a74ae360-f450-11f1-9bf2-99f63d1f5594.sh], exit code 3
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
