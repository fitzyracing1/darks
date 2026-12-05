<!-- dark-draft: langchain-ai/langchain -->
<!-- draft-state: ready -->
# Upstream issue draft: langchain-ai/langchain

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langchain-ai/langchain/issues/new
- **Stars:** 150411 · **Generated:** 2026-12-05T12:38:43.768Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "⏰ Integration Tests" workflow failing on master since 2026-10-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **⏰ Integration Tests** workflow (`.github/workflows/integration_tests.yml`) on `master` has been failing since 2026-10-09. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/langchain-ai/langchain/actions/runs/47340235049 — dark (conclusion: `failure`), 2026-12-04 13:04 UTC
- Dark since: 2026-10-09 13:10 UTC (first run of the current streak)
- Job / step: `🐍 Python 3.11: libs/partners/google-genai` → `🚀 Run Integration Tests`
- Likely cause: = 1 failed, 213 passed, 20 skipped, 2 xfailed, 1 xpassed, 38 warnings, 2 retried in 584.65s (0:09:44) =

<details><summary>End of the job log</summary>

```
	 +  where {'safety_ratings': [], 'model_provider': 'google_genai', 'finish_reason': 'STOP', 'model_name': 'gemini-3.1-pro-preview', ...} = AIMessageChunk(content=[{'type': 'text', 'text': '{"winner":"Spain","final_matc…
=========================== end of test retry report ===========================
=========================== short test summary info ============================
FAILED tests/integration_tests/test_chat_models.py::test_structured_output_with_google_search[google_ai-True] - assert 'grounding_metadata' in {'safety_ratings': [], 'model_provider': 'google_genai', 'finish_reason': 'S…
 +  where {'safety_ratings': [], 'model_provider': 'google_genai', 'finish_reason': 'STOP', 'model_name': 'gemini-3.1-pro-preview', ...} = AIMessageChunk(content=[{'type': 'text', 'text': '{"winner":"Spain","final_match…
= 1 failed, 213 passed, 20 skipped, 2 xfailed, 1 xpassed, 38 warnings, 2 retried in 584.65s (0:09:44) =
make: *** [Makefile:18: integration_tests] Error 1
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langchain!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
