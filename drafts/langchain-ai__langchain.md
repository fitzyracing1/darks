<!-- dark-draft: langchain-ai/langchain -->
<!-- draft-state: ready -->
# Upstream issue draft: langchain-ai/langchain

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langchain-ai/langchain/issues/new
- **Stars:** 151453 · **Generated:** 2027-01-02T18:33:31.683Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "⏰ Integration Tests" workflow failing on master since 2026-10-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **⏰ Integration Tests** workflow (`.github/workflows/integration_tests.yml`) on `master` has been failing since 2026-10-09. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/langchain-ai/langchain/actions/runs/53301155626 — dark (conclusion: `failure`), 2027-01-02 13:03 UTC
- Dark since: 2026-10-09 13:10 UTC (first run of the current streak)
- Job / step: `🐍 Python 3.11: libs/partners/openai` → `🚀 Run Integration Tests`
- Likely cause: = 2 failed, 448 passed, 138 skipped, 2 xpassed, 24 warnings, 2 retried in 367.84s (0:06:07) =

<details><summary>End of the job log</summary>

```
 +  where 0 = <built-in method get of dict object at 0x7f5b3eb20bc0>('flex_reasoning', 0)
 +    where <built-in method get of dict object at 0x7f5b3eb20bc0> = {'audio': 0, 'flex_reasoning': 0, 'flex': 12}.get
 +      where {'audio': 0, 'flex_reasoning': 0, 'flex': 12} = <built-in method get of dict object at 0x7f5b3c66afc0>('output_token_details', {})
 +        where <built-in method get of dict object at 0x7f5b3c66afc0> = {'input_tokens': 7, 'output_tokens': 12, 'total_tokens': 19, 'input_token_details': {'audio': 0, 'flex_cache_read': 0, 'flex_cache_creation': 0, '…
 +          where {'input_tokens': 7, 'output_tokens': 12, 'total_tokens': 19, 'input_token_details': {'audio': 0, 'flex_cache_read': 0, 'flex_cache_creation': 0, 'flex': 7}, ...} = AIMessageChunk(content='Hello! How ca…
= 2 failed, 448 passed, 138 skipped, 2 xpassed, 24 warnings, 2 retried in 367.84s (0:06:07) =
make: *** [Makefile:38: integration_tests] Error 1
##[error]Process completed with exit code 2.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langchain!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
