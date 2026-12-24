<!-- dark-draft: langchain-ai/langchain -->
<!-- draft-state: ready -->
# Upstream issue draft: langchain-ai/langchain

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langchain-ai/langchain/issues/new
- **Stars:** 151139 · **Generated:** 2026-12-24T12:38:57.998Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "⏰ Integration Tests" workflow failing on master since 2026-10-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **⏰ Integration Tests** workflow (`.github/workflows/integration_tests.yml`) on `master` has been failing since 2026-10-09. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/langchain-ai/langchain/actions/runs/51339068792 — dark (conclusion: `failure`), 2026-12-23 13:03 UTC
- Dark since: 2026-10-09 13:10 UTC (first run of the current streak)
- Job / step: `🐍 Python 3.14: libs/partners/aws` → `🚀 Run Integration Tests`
- Likely cause: = 248 failed, 265 passed, 267 skipped, 12 xfailed, 5 xpassed, 4 warnings in 174.18s (0:02:54) =

<details><summary>End of the job log</summary>

```
FAILED tests/integration_tests/tools/test_nova.py::TestNovaStreaming::test_reasoning_with_different_effort_levels - botocore.exceptions.ClientError: An error occurred (403) when calling the ConverseStream operation: gat…
FAILED tests/integration_tests/middleware/test_prompt_caching.py::test_middleware_converse_nova_system_prompt - botocore.exceptions.ClientError: An error occurred (403) when calling the Converse operation: gateway guard…
During task with name 'model' and id '05ffd6e7-25c2-0e4f-fe2b-81c2a1d558c4'
FAILED tests/integration_tests/middleware/test_prompt_caching.py::test_middleware_converse_nova_system_prompt_and_tools - botocore.exceptions.ClientError: An error occurred (403) when calling the Converse operation: gat…
During task with name 'model' and id 'd6723003-bc3e-f6e7-fb29-ed666adaf969'
= 248 failed, 265 passed, 267 skipped, 12 xfailed, 5 xpassed, 4 warnings in 174.18s (0:02:54) =
make: *** [Makefile:33: integration_tests] Error 1
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langchain!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
