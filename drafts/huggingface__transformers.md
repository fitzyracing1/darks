<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169749 · **Generated:** 2026-12-12T18:39:36.010Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** workflow failed to start (config/permissions on their side)
- **Note for Joshua:** self-hosted runner problem — maintainers usually know
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 10 workflows dark on main ("Build docker images (scheduled)", "Check Tiny Models", "Self-hosted runner (nightly-past-ci-caller)", +7 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Build docker images (scheduled) (`.github/workflows/build-docker-images.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48908062536 — dark (conclusion: `failure`), 2026-12-12 00:45 UTC
- Dark since: 2026-12-12 00:45 UTC (first run of the current streak)
- Job / step: `Doc builder` → `Build and push`
- Likely cause: buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --clean" did not complete succes

<details><summary>End of the job log</summary>

```
  24 | >>> RUN doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --clean
  25 |     RUN rm -rf doc-build-dev
  26 |
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --clean" did not complete succe…
builder-e548ee2c-a5a1-4224-b48c-4d5a629dd9b5/builder-e548ee2c-a5a1-4224-b48c-4d5a629dd9b50/s3bijj7qo109xf0p2gan2r3mn
Build summary supported!
##[error]buildx failed with: ERROR: failed to build: failed to solve: process "/bin/sh -c doc-builder build transformers transformers/docs/source/en --build_dir doc-build-dev --notebook_dir notebooks/transformers_doc --…
```

</details>

### Check Tiny Models (`.github/workflows/check_tiny_models.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48917731858 — dark (conclusion: `failure`), 2026-12-12 02:12 UTC
- Dark since: 2026-12-12 02:12 UTC (first run of the current streak)
- Job / step: `Check tiny models` → `Create all tiny models (locally)`
- Likely cause: datasets.exceptions.DatasetNotFoundError: Dataset 'Salesforce/wikitext' doesn't exist on the Hub or cannot be accessed.

<details><summary>End of the job log</summary>

```
              ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/multiprocessing/pool.py", line 375, in starmap
    return self._map_async(func, iterable, starmapstar, chunksize).get()
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/opt/hostedtoolcache/Python/3.11.18/x64/lib/python3.11/multiprocessing/pool.py", line 774, in get
    raise self._value
datasets.exceptions.DatasetNotFoundError: Dataset 'Salesforce/wikitext' doesn't exist on the Hub or cannot be accessed.
##[error]Process completed with exit code 1.
```

</details>

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48984700259 — dark (conclusion: `startup_failure`), 2026-12-12 14:19 UTC
- Dark since: 2026-12-12 02:25 UTC (first run of the current streak)
- Likely cause: run startup_failure

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48919119741 — dark (conclusion: `failure`), 2026-12-12 02:25 UTC
- Dark since: 2026-12-12 02:25 UTC (first run of the current streak)
- Job / step: `Pipeline CI / Pipelines (1gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-1gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48919267508 — dark (conclusion: `failure`), 2026-12-12 02:27 UTC
- Dark since: 2026-12-12 02:27 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Nvidia CI - Flash Attn (`.github/workflows/self-scheduled-flash-attn-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48919422408 — dark (conclusion: `failure`), 2026-12-12 02:28 UTC
- Dark since: 2026-12-12 02:28 UTC (first run of the current streak)
- Job / step: `Model CI / run_models_gpu (aws-g5-4xlarge-cache, 0) / run_models_gpu (models/audio_spectrogram_transformer)` → `Run all tests on GPU`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
drwxr-xr-x.  3 root root     97 Dec 12 02:50 reports
drwxr-xr-x.  3 root root     84 Dec 12 00:47 scripts
-rw-r--r--.  1 root root  12787 Dec 12 00:47 setup.py
drwxr-xr-x.  1 root root     67 Dec 12 00:47 src
-rw-r--r--.  1 root root 208785 Dec 12 02:51 test_outputs.txt
drwxr-xr-x.  1 root root    111 Dec 12 02:50 tests
drwxr-xr-x.  1 root root     56 Dec 12 02:50 utils
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/ba16aa10-f5d6-11f1-81ea-ed08504e6086.sh], exit code 1
```

</details>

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

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48923695088 — dark (conclusion: `failure`), 2026-12-12 03:12 UTC
- Dark since: 2026-12-12 03:12 UTC (first run of the current streak)
- Job / step: `Test vLLM examples and weight mapping` → `Example: chat`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
    raise _format(RepositoryNotFoundError, message, response, repo_type=repo_type, repo_id=repo_id) from e
huggingface_hub.errors.RepositoryNotFoundError: 401 Client Error. (Request ID: Root=1-6b1cbcf1-0e43fc273cb9b8d574c7cccb;b1660a65-8eb8-41c8-ad3e-66735a270084)
Repository Not Found for url: https://huggingface.co/api/models/meta-llama/Llama-3.2-1B-Instruct/tree/main?recursive=true&expand=false.
Please make sure you specified the correct `repo_id` and `repo_type`.
If you are trying to access a private or gated repo, make sure you are authenticated and your token has the required permissions.
For more details, see https://huggingface.co/docs/huggingface_hub/authentication
User Access Token "HF transformers CI" is expired
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/9e0fd770-f5da-11f1-9984-93679b468694.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48923976315 — dark (conclusion: `failure`), 2026-12-12 03:14 UTC
- Dark since: 2026-12-12 03:14 UTC (first run of the current streak)
- Job / step: `SGLang integration (audio)` → `Run canonical SGLang integration tests`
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
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/523c5820-f5dd-11f1-bfb0-45e82049d9a0.sh], exit code 3
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
