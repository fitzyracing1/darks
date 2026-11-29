<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169331 · **Generated:** 2026-11-29T00:57:10.775Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** workflow failed to start (config/permissions on their side)
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Self-hosted runner (nightly-past-ci-caller)", "PR CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Self-hosted runner (nightly-past-ci-caller) (`.github/workflows/self-nightly-past-ci-caller.yml`)

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/46153879562 — dark (conclusion: `startup_failure`), 2026-11-28 14:17 UTC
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

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
