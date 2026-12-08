<!-- dark-draft: langchain-ai/langchain -->
<!-- draft-state: ready -->
# Upstream issue draft: langchain-ai/langchain

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langchain-ai/langchain/issues/new
- **Stars:** 150491 · **Generated:** 2026-12-08T00:53:55.442Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "⏰ Integration Tests" workflow failing on master since 2026-10-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **⏰ Integration Tests** workflow (`.github/workflows/integration_tests.yml`) on `master` has been failing since 2026-10-09. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/langchain-ai/langchain/actions/runs/47826683090 — dark (conclusion: `failure`), 2026-12-07 13:05 UTC
- Dark since: 2026-10-09 13:10 UTC (first run of the current streak)
- Job / step: `🐍 Python 3.11: libs/partners/xai` → `🚀 Run Integration Tests`
- Likely cause: ============= 39 failed, 2 passed, 12 skipped, 2 xfailed in 27.73s =============

<details><summary>End of the job log</summary>

```
FAILED tests/integration_tests/test_chat_models_standard.py::TestXAIStandard::test_message_with_name - langchain_openai.chat_models.base.OpenAIInvalidRequestError: Error code: 400 - {'code': 'invalid-argument', 'error':…
FAILED tests/integration_tests/test_chat_models_standard.py::TestXAIStandard::test_agent_loop[model1] - langchain_openai.chat_models.base.OpenAIInvalidRequestError: Error code: 400 - {'code': 'invalid-argument', 'error'…
FAILED tests/integration_tests/test_chat_models_standard.py::TestXAIStandard::test_tool_calling[model0] - langchain_openai.chat_models.base.OpenAIInvalidRequestError: Error code: 400 - {'code': 'invalid-argument', 'erro…
FAILED tests/integration_tests/test_chat_models_standard.py::TestXAIStandard::test_agent_loop[model0] - langchain_openai.chat_models.base.OpenAIInvalidRequestError: Error code: 400 - {'code': 'invalid-argument', 'error'…
FAILED tests/integration_tests/test_chat_models_standard.py::TestXAIStandard::test_unicode_tool_call_integration - langchain_openai.chat_models.base.OpenAIInvalidRequestError: Error code: 400 - {'code': 'invalid-argumen…
============= 39 failed, 2 passed, 12 skipped, 2 xfailed in 27.73s =============
make: *** [Makefile:22: integration_tests] Error 1
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langchain!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
