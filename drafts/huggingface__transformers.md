<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169702 · **Generated:** 2026-12-07T00:56:25.347Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** workflow failed to start (config/permissions on their side)
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: 10 workflows dark on main ("Self-hosted runner (nightly-past-ci-caller)", "vLLM Integration Tests", "SGLang Integration Tests", +7 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47659984273 — dark (conclusion: `startup_failure`), 2026-12-06 14:17 UTC
- Dark since: 2026-12-05 02:21 UTC (first run of the current streak)
- Likely cause: run startup_failure

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47601913556 — dark (conclusion: `failure`), 2026-12-06 03:10 UTC
- Dark since: 2026-12-05 03:09 UTC (first run of the current streak)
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
===== 2 failed, 555 passed, 24 skipped, 292 warnings in 2360.84s (0:39:20) =====
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/8b7f67f0-f126-11f1-9c7e-c1812b1b71f0.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47602114821 — dark (conclusion: `failure`), 2026-12-06 03:13 UTC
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
======== 3 failed, 96 passed, 20 warnings, 19 subtests passed in 8.93s =========
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/c4113050-f129-11f1-b6ca-6d8e34f99cee.sh], exit code 1
```

</details>

### Build docker images (scheduled) (`.github/workflows/build-docker-images.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47589110889 — dark (conclusion: `failure`), 2026-12-06 00:41 UTC
- Dark since: 2026-12-06 00:41 UTC (first run of the current streak)
- Job / step: `Cache Latest Pytorch (AMD) Image` → `Pull and save docker image to cache`
- Likely cause: failed to save image: invalid output path: stat /mnt/image-cache: no such file or directory

<details><summary>End of the job log</summary>

```
c7f830e82576: Pull complete
495e5d07262c: Pull complete
Digest: sha256:e9a0315211e9138cbec44cf20bbac8f3fc6886063b764eab6a7720a32624ad2b
Status: Downloaded newer image for huggingface/transformers-pytorch-amd-gpu:latest
docker.io/huggingface/transformers-pytorch-amd-gpu:latest
Saving to temp file: /mnt/image-cache/transformers-pytorch-amd-gpu.tar.tmp
failed to save image: invalid output path: stat /mnt/image-cache: no such file or directory
##[error]Process completed with exit code 1.
```

</details>

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47597910796 — dark (conclusion: `failure`), 2026-12-06 02:22 UTC
- Dark since: 2026-12-06 02:22 UTC (first run of the current streak)
- Job / step: `DeepSpeed CI / Intel Gaudi deepspeed tests (2gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-2gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47598019608 — dark (conclusion: `failure`), 2026-12-06 02:24 UTC
- Dark since: 2026-12-06 02:24 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI - Flash Attn (`.github/workflows/self-scheduled-flash-attn-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47598126659 — dark (conclusion: `failure`), 2026-12-06 02:25 UTC
- Dark since: 2026-12-06 02:25 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI (`.github/workflows/self-scheduled-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47598193027 — dark (conclusion: `failure`), 2026-12-06 02:26 UTC
- Dark since: 2026-12-06 02:26 UTC (first run of the current streak)
- Job / step: `Torch pipeline CI / PyTorch pipelines (aws-g5-12xlarge-cache)` → `Run all pipeline tests on GPU`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
                   ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/transformers/src/transformers/modeling_utils.py", line 4679, in _finalize_model_loading
    log_state_dict_report(
  File "/transformers/src/transformers/utils/loading_report.py", line 316, in log_state_dict_report
    raise RuntimeError(
RuntimeError: You set `ignore_mismatched_sizes` to `False`, thus raising an error. For details look at the above report!
===== 40 failed, 251 passed, 11 skipped, 25 warnings in 810.99s (0:13:30) ======
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/2e3c37c0-f11d-11f1-b6cd-ebc2496977f9.sh], exit code 1
```

</details>

### Self-hosted runner (GCP TPU scheduled CI caller) (`.github/workflows/self-scheduled-gcp-tpu-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47598320895 — dark (conclusion: `failure`), 2026-12-06 02:27 UTC
- Dark since: 2026-12-06 02:27 UTC (first run of the current streak)
- Job / step: `Pipeline CI / PyTorch pipelines (single-gpu) / Tests (single-gpu, 0)` → `Run the tests (single-gpu)`
- Likely cause: [03:01:20] done in 1731 s

<details><summary>End of the job log</summary>

```
overlay              587G   24G  563G   5% /
10.61.112.146:/vol1  984G  778G  156G  84% /mnt/cache
tmpfs                 16G     0   16G   0% /dev/shm
Hub cache on the local disk (563 GB free)
[02:32:29] single-gpu: 1 folders, 4 worker(s)
[03:01:20] worker 0: pipelines took 1731 s, exit code 1, 0 left
[03:01:20] done in 1731 s
##[error]Process completed with exit code 1.
```

</details>

### vLLM Integration Tests (GPU) (`.github/workflows/vllm-ci-gpu-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47601711762 — dark (conclusion: `failure`), 2026-12-06 03:08 UTC
- Dark since: 2026-12-06 03:08 UTC (first run of the current streak)
- Job / step: `Test vLLM vs transformers outputs (shard 3 / 4)` → `Test: beam search`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
        29889,
  -     402,
  ?     ^^
  +     323,
  ?     ^ +
    ]
============================== 1 failed in 57.72s ==============================
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/26afd410-f124-11f1-99b5-1711ac785b0a.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
