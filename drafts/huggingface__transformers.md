<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169611 · **Generated:** 2026-12-04T06:48:52.586Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** self-hosted runner problem — maintainers usually know
- **Note for Joshua:** workflow failed to start (config/permissions on their side)

## Suggested title

<!-- BEGIN TITLE -->
CI: 6 workflows dark on main ("PR CI", "Self-hosted runner (nightly-past-ci-caller)", "Self-hosted runner (Intel Gaudi3 scheduled CI caller)", +3 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### PR CI (`.github/workflows/pr-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47252965328 — dark (conclusion: `failure`), 2026-12-04 02:37 UTC
- Dark since: 2026-12-04 01:55 UTC (first run of the current streak)
- Job / step: `pr-ci / tests_torch / tests_torch [shard 2/8]` → `Run tests`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
SKIPPED [1] tests/models/gemma4/test_modeling_gemma4.py:251: Under non-bf16 dtypes, MoE grouped_mm falls back to _grouped_mm_fallback_backward which is incompatible with torch.compile under 'reduce-overhead' mode
FAILED tests/models/granite_docling/test_modeling_granite_docling.py::GraniteDoclingModelTest::test_beam_search_expands_per_sample_image_features - AssertionError: Tensor-likes are not equal!
Mismatched elements: 1 / 34 (2.9%)
Greatest absolute difference: 50 at index (1, 16)
Greatest relative difference: 0.54347825050354 at index (1, 16)
= 1 failed, 8862 passed, 13204 skipped, 9 xfailed, 4 xpassed, 59 warnings in 319.89s (0:05:19) =
OTEL TRACE END trace_id=f3b9e8c88aca03d1e2545fb55d3e2e9b service=pytest-observability job=tests_torch exporter_version=0.1.0+gf6c6469 exit_code=1
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/5e93cb00-ef8c-11f1-8477-e3435c67ddbf.sh], exit code 1
```

</details>

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47251373968 — dark (conclusion: `startup_failure`), 2026-12-04 02:24 UTC
- Dark since: 2026-12-04 02:24 UTC (first run of the current streak)
- Likely cause: run startup_failure

### Self-hosted runner (Intel Gaudi3 scheduled CI caller) (`.github/workflows/self-scheduled-intel-gaudi3-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47251412166 — dark (conclusion: `failure`), 2026-12-04 02:25 UTC
- Dark since: 2026-12-04 02:25 UTC (first run of the current streak)
- Job / step: `DeepSpeed CI / Intel Gaudi deepspeed tests (1gaudi)`
- Likely cause: Required runner group 'itac-bm-emr-gaudi3-dell-1gaudi' not found

### Doctests (`.github/workflows/doctests.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47251523098 — dark (conclusion: `failure`), 2026-12-04 02:25 UTC
- Dark since: 2026-12-04 02:25 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### vLLM Integration Tests (`.github/workflows/vllm-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47257258320 — dark (conclusion: `failure`), 2026-12-04 03:11 UTC
- Dark since: 2026-12-04 03:11 UTC (first run of the current streak)
- Job / step: `Test vLLM transformers backend (shard 1 / 4)` → `Test: test_transformers (shard 1 / 4)`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
  native:	'хохохохохохохохохохохоforsхоforsforsfors puntu puntu puntu puntu puntu'	{100855: Logprob(logprob=-10.119807243347168, rank=1, decoded_token=[redacted] 5546: Logprob(logprob=-10.127619743347168, rank=2, decoded_toke…
  transformers:	'хохохохохохохохохохохо pride puntuхоforsforsforsfors puntu puntu puntu puntu'	{5546: Logprob(logprob=-10.127634048461914, rank=2, decoded_token=[redacted] 100855: Logprob(logprob=-10.127634048461914, rank=1…
    check_logprobs_close(
-- Docs: https://docs.pytest.org/en/stable/how-to/capture-warnings.html
=========================== short test summary info ============================
FAILED tests/models/transformers/test_backend.py::test_output_head_loads_checkpoint[modernbert-decoder-ModernBertDecoderForCausalLM-overrides0] - RuntimeError: Cannot access accelerator device when none is available.
============ 1 failed, 63 passed, 11 warnings in 528.64s (0:08:48) =============
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/550cbab0-ef91-11f1-8ee6-89b96aad9239.sh], exit code 1
```

</details>

### SGLang Integration Tests (`.github/workflows/sglang-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/47257639004 — dark (conclusion: `failure`), 2026-12-04 03:14 UTC
- Dark since: 2026-12-04 03:14 UTC (first run of the current streak)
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
======== 3 failed, 96 passed, 20 warnings, 19 subtests passed in 9.06s =========
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/b8e360e0-ef99-11f1-a5c9-7361ef507009.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
