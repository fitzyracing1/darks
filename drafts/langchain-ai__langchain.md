<!-- dark-draft: langchain-ai/langchain -->
<!-- draft-state: ready -->
# Upstream issue draft: langchain-ai/langchain

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langchain-ai/langchain/issues/new
- **Stars:** 150452 · **Generated:** 2026-12-07T00:56:25.347Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on master ("⏰ Integration Tests", "🔧 CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### ⏰ Integration Tests (`.github/workflows/integration_tests.yml`)

- Latest run on `master`: https://github.com/langchain-ai/langchain/actions/runs/47652758134 — dark (conclusion: `failure`), 2026-12-06 13:03 UTC
- Dark since: 2026-10-09 13:10 UTC (first run of the current streak)
- Job / step: `🐍 Python 3.14: libs/partners/openai` → `🚀 Run Integration Tests`
- Likely cause: = 12 failed, 438 passed, 138 skipped, 2 xpassed, 28 warnings in 408.86s (0:06:48) =

<details><summary>End of the job log</summary>

```
No match for the request (<Request (GET) https://openaipublic.blob.core.windows.net/encodings/cl100k_base.tiktoken>) was found.
No similar requests, that have not been played, found.
FAILED tests/integration_tests/embeddings/test_base_standard.py::TestOpenAIStandard::test_aembed_documents - vcr.errors.CannotOverwriteExistingCassetteException: Can't overwrite existing cassette ('tests/cassettes/test_…
No match for the request (<Request (GET) https://openaipublic.blob.core.windows.net/encodings/cl100k_base.tiktoken>) was found.
No similar requests, that have not been played, found.
= 12 failed, 438 passed, 138 skipped, 2 xpassed, 28 warnings in 408.86s (0:06:48) =
make: *** [Makefile:38: integration_tests] Error 1
##[error]Process completed with exit code 2.
```

</details>

### 🔧 CI (`.github/workflows/check_diffs.yml`)

- Latest run on `master`: https://github.com/langchain-ai/langchain/actions/runs/47721974296 — dark (conclusion: `failure`), 2026-12-07 00:22 UTC
- Dark since: 2026-12-07 00:22 UTC (first run of the current streak)
- Job / step: `test (libs/core, 3.14) / Python 3.14` → `🧪 Run Core Unit Tests`
- Likely cause: 1 failed, 2741 passed, 21 skipped, 9 xfailed, 1 xpassed, 15 warnings in 18.94s

<details><summary>End of the job log</summary>

```
        'error',
        'start',
        'start',
        'start',
    ]
1 failed, 2741 passed, 21 skipped, 9 xfailed, 1 xpassed, 15 warnings in 18.94s
make: *** [Makefile:14: test] Error 1
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langchain!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
