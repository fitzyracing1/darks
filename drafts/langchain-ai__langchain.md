<!-- dark-draft: langchain-ai/langchain -->
<!-- draft-state: ready -->
# Upstream issue draft: langchain-ai/langchain

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langchain-ai/langchain/issues/new
- **Stars:** 150821 · **Generated:** 2026-12-15T12:46:19.302Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on master ("⏰ Integration Tests", "🔧 CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### ⏰ Integration Tests (`.github/workflows/integration_tests.yml`)

- Latest run on `master`: https://github.com/langchain-ai/langchain/actions/runs/49292956869 — dark (conclusion: `failure`), 2026-12-14 13:05 UTC
- Dark since: 2026-10-09 13:10 UTC (first run of the current streak)
- Job / step: `🐍 Python 3.11: libs/partners/xai` → `🚀 Run Integration Tests`
- Likely cause: ======= 39 failed, 2 passed, 12 skipped, 2 xfailed, 2 warnings in 26.57s =======

<details><summary>End of the job log</summary>

```
FAILED tests/integration_tests/test_chat_models_standard.py::TestXAIStandard::test_message_with_name - langchain_openai.chat_models.base.OpenAIInvalidRequestError: Error code: 400 - {'code': 'invalid-argument', 'error':…
FAILED tests/integration_tests/test_chat_models_standard.py::TestXAIStandard::test_unicode_tool_call_integration - langchain_openai.chat_models.base.OpenAIInvalidRequestError: Error code: 400 - {'code': 'invalid-argumen…
FAILED tests/integration_tests/test_chat_models_standard.py::TestXAIStandard::test_agent_loop[model1] - langchain_openai.chat_models.base.OpenAIInvalidRequestError: Error code: 400 - {'code': 'invalid-argument', 'error'…
FAILED tests/integration_tests/test_chat_models_standard.py::TestXAIStandard::test_agent_loop[model0] - langchain_openai.chat_models.base.OpenAIInvalidRequestError: Error code: 400 - {'code': 'invalid-argument', 'error'…
FAILED tests/integration_tests/test_chat_models_standard.py::TestXAIStandard::test_tool_calling[model0] - langchain_openai.chat_models.base.OpenAIInvalidRequestError: Error code: 400 - {'code': 'invalid-argument', 'erro…
======= 39 failed, 2 passed, 12 skipped, 2 xfailed, 2 warnings in 26.57s =======
make: *** [Makefile:22: integration_tests] Error 1
##[error]Process completed with exit code 2.
```

</details>

### 🔧 CI (`.github/workflows/check_diffs.yml`)

- Latest run on `master`: https://github.com/langchain-ai/langchain/actions/runs/49391775446 — dark (conclusion: `failure`), 2026-12-14 21:01 UTC
- Dark since: 2026-12-14 21:01 UTC (first run of the current streak)
- Job / step: `test (libs/core, 3.12) / Python 3.12` → `🧪 Run Core Unit Tests`
- Likely cause: 1 failed, 2793 passed, 13 skipped, 9 xfailed, 1 xpassed, 12 warnings in 18.41s

<details><summary>End of the job log</summary>

```
0.54s call     tests/unit_tests/runnables/test_runnable.py::test_map_stream
=========================== short test summary info ============================
FAILED tests/unit_tests/runnables/test_runnable.py::test_runnable_gen_context_config - AssertionError: assert 1 == 2
 +  where 1 = len([RunTree(id=00000000-0000-4000-8000-000000000000, name='gen', run_type='chain', dotted_order='20261214T210157614366Z00000000-0000-4000-8000-000000000000')])
 +    where [RunTree(id=00000000-0000-4000-8000-000000000000, name='gen', run_type='chain', dotted_order='20261214T210157614366Z00000000-0000-4000-8000-000000000000')] = <tests.unit_tests.runnables.test_runnable.FakeTra…
1 failed, 2793 passed, 13 skipped, 9 xfailed, 1 xpassed, 12 warnings in 18.41s
make: *** [Makefile:14: test] Error 1
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langchain!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
