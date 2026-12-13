<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169769 · **Generated:** 2026-12-13T06:48:57.839Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** workflow failed to start (config/permissions on their side)
- **Note for Joshua:** self-hosted runner problem — maintainers usually know
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 9 workflows dark on main ("Self-hosted runner (nightly-past-ci-caller)", "Self-hosted runner (Intel Gaudi3 scheduled CI caller)", "Doctests", +6 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49056356756 — dark (conclusion: `startup_failure`), 2026-12-13 02:26 UTC
- Dark since: 2026-12-12 02:25 UTC (first run of the current streak)
- Likely cause: run startup_failure

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49056372302 — dark (conclusion: `failure`), 2026-12-13 02:26 UTC
- Dark since: 2026-12-12 02:25 UTC (first run of the current streak)
- Job / step: `DeepSpeed CI / Intel Gaudi deepspeed tests (2gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-2gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49056517867 — dark (conclusion: `failure`), 2026-12-13 02:28 UTC
- Dark since: 2026-12-12 02:27 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI - Flash Attn (`.github/workflows/self-scheduled-flash-attn-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49056659905 — dark (conclusion: `failure`), 2026-12-13 02:30 UTC
- Dark since: 2026-12-12 02:28 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI (`.github/workflows/self-scheduled-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48919460492 — dark (conclusion: `cancelled`), 2026-12-12 02:29 UTC
- Dark since: 2026-12-12 02:29 UTC (first run of the current streak)
- Job / step: `Torch pipeline CI / PyTorch pipelines (aws-g5-4xlarge-cache)` → `Run all pipeline tests on GPU`
- Likely cause: run cancelled in job "Torch pipeline CI / PyTorch pipelines (aws-g5-4xlarge-cache)"

<details><summary>End of the job log</summary>

```
ERROR tests/pipelines/test_pipelines_decision.py::DecisionPipelineTest::test_templates_that_escape_control_tokens_keep_their_ids - huggingface_hub.errors.RepositoryNotFoundError: 401 Client Error. (Request ID: Root=1-6b…
Repository Not Found for url: https://huggingface.co/api/models/Qwen/Qwen2.5-0.5B-Instruct/tree/main/additional_chat_templates?recursive=false&expand=false.
Please make sure you specified the correct `repo_id` and `repo_type`.
If you are trying to access a private or gated repo, make sure you are authenticated and your token has the required permissions.
For more details, see https://huggingface.co/docs/huggingface_hub/authentication
User Access Token "HF transformers CI" is expired
= 247 failed, 32 passed, 12 skipped, 1 warning, 13 errors in 96.53s (0:01:36) ==
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/fce078b0-f5d3-11f1-ab46-e9d420410f43.sh], exit code 1
```

</details>

### Self-hosted runner (GCP TPU scheduled CI caller) (`.github/workflows/self-scheduled-gcp-tpu-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48919696950 — dark (conclusion: `failure`), 2026-12-12 02:31 UTC
- Dark since: 2026-12-12 02:31 UTC (first run of the current streak)
- Job / step: `Pipeline CI / PyTorch pipelines (multi-gpu) / Tests (multi-gpu, 0)` → `Run the tests (multi-gpu)`
- Likely cause: [02:38:44] done in 99 s

<details><summary>End of the job log</summary>

```
overlay              587G   24G  563G   5% /
10.61.112.146:/vol1  984G  808G  126G  87% /mnt/cache
tmpfs                 16G     0   16G   0% /dev/shm
Hub cache on the local disk (563 GB free)
[02:37:05] multi-gpu: 1 folders, 1 worker(s)
[02:38:44] worker 0: pipelines took 99 s, exit code 1, 0 left
[02:38:44] done in 99 s
##[error]Process completed with exit code 1.
```

</details>

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49060307269 — dark (conclusion: `failure`), 2026-12-13 03:12 UTC
- Dark since: 2026-12-12 03:12 UTC (first run of the current streak)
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
= 3 failed, 625 passed, 11 skipped, 144 deselected, 4 warnings in 488.20s (0:08:08) =
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/e0d10790-f6a8-11f1-9f8b-17e723d148a1.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49060569656 — dark (conclusion: `failure`), 2026-12-13 03:15 UTC
- Dark since: 2026-12-12 03:14 UTC (first run of the current streak)
- Job / step: `SGLang integration (loader-compat)` → `Run canonical SGLang integration tests`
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
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/e8d80360-f6aa-11f1-8f1a-9dd004614152.sh], exit code 3
```

</details>

### vLLM Integration Tests (GPU) (`.github/workflows/vllm-ci-gpu-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/49060078278 — dark (conclusion: `failure`), 2026-12-13 03:09 UTC
- Dark since: 2026-12-13 03:09 UTC (first run of the current streak)
- Job / step: `Test vLLM transformers backend (shard 2 / 4)` → `Test: test_transformers (shard 2 / 4)`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
E           ValueError: expected exactly one KV expansion method call
vllm/model_executor/models/transformers/fusers/mla.py:113: ValueError
------------------------------ Captured log call -------------------------------
WARNING  transformers.modeling_utils:logging.py:340 You tried to access the `AttentionInterface` with a `config._attn_implementation` set to `None`. This is expected if you use an Attention Module as a standalone Module…
=========================== short test summary info ============================
FAILED tests/models/transformers/fusers/test_mla.py::test_update_forward_rewrites_real_attention[64] - ValueError: expected exactly one KV expansion method call
======================== 1 failed, 45 passed in 16.40s =========================
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/011ce8d0-f6a3-11f1-80c9-6fdabb82dd37.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
