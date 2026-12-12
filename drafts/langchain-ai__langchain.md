<!-- dark-draft: langchain-ai/langchain -->
<!-- draft-state: ready -->
# Upstream issue draft: langchain-ai/langchain

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langchain-ai/langchain/issues/new
- **Stars:** 150673 · **Generated:** 2026-12-12T00:59:08.209Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "⏰ Integration Tests" workflow failing on master since 2026-10-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **⏰ Integration Tests** workflow (`.github/workflows/integration_tests.yml`) on `master` has been failing since 2026-10-09. Here is what I saw, in case it's useful:

- Latest run on `master`: https://github.com/langchain-ai/langchain/actions/runs/48788555850 — dark (conclusion: `failure`), 2026-12-11 13:05 UTC
- Dark since: 2026-10-09 13:10 UTC (first run of the current streak)
- Job / step: `🐍 Python 3.14: libs/partners/google-genai` → `🚀 Run Integration Tests`
- Likely cause: The job has exceeded the maximum execution time of 30m0s

<details><summary>End of the job log</summary>

```
plugins: xdist-3.8.0, timeout-2.4.0, benchmark-5.2.3, langsmith-0.14.17, anyio-4.14.2, syrupy-5.4.0, mock-3.16.0, socket-0.8.1, codspeed-4.3.0, asyncio-1.4.0, retry-1.7.0, recording-0.13.4
asyncio: mode=Mode.AUTO, debug=False, asyncio_default_fixture_loop_scope=None, asyncio_default_test_loop_scope=function
created: 4/4 workers
4 workers [258 items]
ss...............................................x.X....sss............. [ 27%]
...........s........R.RR.R.F.F.R.R.x..s............R.....FFRRRFRFFFRRRFR [ 51%]
FFFRRRFRFFFRRRFRFFFRRRFRFFFRRRF.RFFFRRRFRFFFRRRFRFFFRRRFRFFFRRRFRFFFRRRF [ 65%]
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langchain!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
