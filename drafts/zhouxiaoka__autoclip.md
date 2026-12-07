<!-- dark-draft: zhouxiaoka/autoclip -->
<!-- draft-state: ready -->
# Upstream issue draft: zhouxiaoka/autoclip

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/zhouxiaoka/autoclip/issues/new
- **Stars:** 22966 · **Generated:** 2026-12-07T18:41:48.851Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Provider E2E Gate" workflow failing on main since 2026-12-07
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Provider E2E Gate** workflow (`.github/workflows/provider-e2e-gate.yml`) on `main` has been failing since 2026-12-07. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/zhouxiaoka/autoclip/actions/runs/47890446631 — dark (conclusion: `failure`), 2026-12-07 18:25 UTC
- Dark since: 2026-12-07 18:25 UTC (first run of the current streak)
- Job / step: `live-e2e` → `Run live providers or skip when keys are unset`
- Likely cause: provider-e2e: provider failure: gemini 1 case(s) failed error_class=bad_endpoint http_status=404; provider failure: gemini succeed 0/1

<details><summary>End of the job log</summary>

```
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 54.4/54.4 MB 289.3 MB/s  0:00:00
Using cached wheel-0.48.0-py3-none-any.whl (33 kB)
Installing collected packages: wheel, ruff, playwright, numpy, duckdb, opencv-python-headless
Successfully installed duckdb-1.5.6 numpy-2.2.6 opencv-python-headless-4.13.0.92 playwright-1.65.3 ruff-0.16.9 wheel-0.48.0
fatal: couldn't find remote ref provider-e2e-cases
provider-e2e: fetched 0 case-library artifacts
provider-e2e: provider failure: gemini 1 case(s) failed error_class=bad_endpoint http_status=404; provider failure: gemini succeed 0/1
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining autoclip!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
