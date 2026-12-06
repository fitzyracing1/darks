<!-- dark-draft: langchain-ai/langchain -->
<!-- draft-state: ready -->
# Upstream issue draft: langchain-ai/langchain

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langchain-ai/langchain/issues/new
- **Stars:** 150439 · **Generated:** 2026-12-06T06:43:27.750Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "⏰ Integration Tests" workflow failing on master since 2026-10-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **⏰ Integration Tests** workflow (`.github/workflows/integration_tests.yml`) on `master` has been failing since 2026-10-09. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/langchain-ai/langchain/actions/runs/47522950464 — dark (conclusion: `failure`), 2026-12-05 13:03 UTC
- Dark since: 2026-10-09 13:10 UTC (first run of the current streak)
- Job / step: `🐍 Python 3.11: libs/partners/google-vertexai` → `🚀 Run Integration Tests`
- Likely cause: = 1 failed, 121 passed, 154 skipped, 4 xfailed, 4 xpassed, 11 warnings, 2 retried in 659.61s (0:10:59) =

<details><summary>End of the job log</summary>

```
29.86s call     tests/integration_tests/test_standard.py::TestGemini_15_AIStandard::test_image_inputs
25.40s call     tests/integration_tests/test_chat_models.py::test_multimodal_pdf_input_gcs
=========================== short test summary info ============================
FAILED tests/integration_tests/test_chat_models.py::test_chat_vertexai_gemini_function_calling_with_multiple_parts - AssertionError: assert 1 == 3
 +  where 1 = len([{'args': {'question': 'primary color of sparrow, hawk, crow'}, 'id': '7c2be179-7480-48f1-b9b5-e72fdc6335ec', 'name': 'search', 'type': 'tool_call'}])
= 1 failed, 121 passed, 154 skipped, 4 xfailed, 4 xpassed, 11 warnings, 2 retried in 659.61s (0:10:59) =
make: *** [Makefile:18: integration_tests] Error 1
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langchain!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
