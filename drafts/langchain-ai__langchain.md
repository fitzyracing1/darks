<!-- dark-draft: langchain-ai/langchain -->
<!-- draft-state: ready -->
# Upstream issue draft: langchain-ai/langchain

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langchain-ai/langchain/issues/new
- **Stars:** 150381 · **Generated:** 2026-12-04T12:44:49.524Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "⏰ Integration Tests" workflow failing on master since 2026-10-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **⏰ Integration Tests** workflow (`.github/workflows/integration_tests.yml`) on `master` has been failing since 2026-10-09. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/langchain-ai/langchain/actions/runs/47112234447 — dark (conclusion: `failure`), 2026-12-03 13:06 UTC
- Dark since: 2026-10-09 13:10 UTC (first run of the current streak)
- Job / step: `🐍 Python 3.11: libs/partners/anthropic` → `🚀 Run Integration Tests`
- Likely cause: = 15 failed, 128 passed, 11 skipped, 7 warnings, 16 retried in 88.91s (0:01:28) =

<details><summary>End of the job log</summary>

```
FAILED tests/integration_tests/test_chat_models.py::test_files_api_pdf[anthropic] - langchain_anthropic.chat_models.AnthropicConnectionError: Connection error.
FAILED tests/integration_tests/test_chat_models.py::test_async_shared_client - langchain_anthropic.chat_models.AnthropicConnectionError: Connection error.
FAILED tests/integration_tests/test_standard.py::TestAnthropicStandard::test_unicode_tool_call_integration - langchain_anthropic.chat_models.AnthropicConnectionError: Connection error.
FAILED tests/integration_tests/test_chat_models.py::test_fine_grained_tool_streaming - langchain_anthropic.chat_models.AnthropicConnectionError: Connection error.
FAILED tests/integration_tests/test_standard.py::test_native_structured_output[pydantic] - langchain_anthropic.chat_models.AnthropicConnectionError: Connection error.
= 15 failed, 128 passed, 11 skipped, 7 warnings, 16 retried in 88.91s (0:01:28) =
make: *** [Makefile:24: integration_tests] Error 1
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langchain!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
