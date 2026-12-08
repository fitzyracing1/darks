<!-- dark-draft: huggingface/transformers -->
<!-- draft-state: ready -->
# Upstream issue draft: huggingface/transformers

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/huggingface/transformers/issues/new
- **Stars:** 169742 · **Generated:** 2026-12-08T12:45:02.939Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** self-hosted runner problem — maintainers usually know

## Suggested title

<!-- BEGIN TITLE -->
CI: "PR CI" workflow failing on main since 2026-12-08
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **PR CI** workflow (`.github/workflows/pr-ci-caller.yml`) on `main` has been failing since 2026-12-08. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/huggingface/transformers/actions/runs/48056437270 — dark (conclusion: `failure`), 2026-12-08 12:07 UTC
- Dark since: 2026-12-08 12:07 UTC (first run of the current streak)
- Job / step: `pr-ci / tests_non_model / tests_non_model [shard 0/8]` → `Run tests`
- Likely cause: Executing the custom container implementation failed. Please contact your self hosted runner administrator.

<details><summary>End of the job log</summary>

```
SKIPPED [1] tests/cli/test_serve.py:847: test is slow
SKIPPED [1] tests/cli/test_serve.py:1361: test is slow
SKIPPED [1] tests/cli/test_serve.py:1370: test is slow
SKIPPED [1] tests/cli/test_serve.py:1035: test is slow
FAILED tests/generation/test_candidate_generator.py::TestUniversalSpeculativeDecoding::test_mismatched_vocabularies - RuntimeError: cannot reshape tensor of 0 elements into shape [1, 0, -1, 8] because the unspecified di…
= 1 failed, 328 passed, 410 skipped, 15 warnings, 3 rerun in 292.34s (0:04:52) =
OTEL TRACE END trace_id=a3d11b1d14c958b35c16836cf13b3a46 service=pytest-observability job=tests_non_model exporter_version=0.1.0+g5482b69 exit_code=1
##[error]Error: failed to run script step: command terminated with non-zero exit code: error executing command [sh -e /__w/_temp/78032e60-f300-11f1-8847-9d100f7cf2a2.sh], exit code 1
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining transformers!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
