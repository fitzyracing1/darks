<!-- dark-draft: zhouxiaoka/autoclip -->
<!-- draft-state: ready -->
# Upstream issue draft: zhouxiaoka/autoclip

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/zhouxiaoka/autoclip/issues/new
- **Stars:** 22354 · **Generated:** 2026-12-06T00:56:59.879Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Provider E2E Gate" workflow failing on main since 2026-12-05
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Provider E2E Gate** workflow (`.github/workflows/provider-e2e-gate.yml`) on `main` has been failing since 2026-12-05. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/zhouxiaoka/autoclip/actions/runs/47553312568 — dark (conclusion: `failure`), 2026-12-05 18:22 UTC
- Dark since: 2026-12-05 18:22 UTC (first run of the current streak)
- Job / step: `mock-e2e` → `Run mock provider e2e`
- Likely cause: provider-e2e: fault injection did not match the expected UpstreamErrorType or outcome

<details><summary>End of the job log</summary>

```
Using cached duckdb-1.5.6-cp311-cp311-manylinux_2_26_x86_64.manylinux_2_28_x86_64.whl (21.5 MB)
Downloading playwright-1.65.3-py3-none-manylinux1_x86_64.whl (54.4 MB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 54.4/54.4 MB 124.2 MB/s  0:00:00
Using cached wheel-0.48.0-py3-none-any.whl (33 kB)
Installing collected packages: wheel, ruff, playwright, numpy, duckdb, opencv-python-headless
Successfully installed duckdb-1.5.6 numpy-2.2.6 opencv-python-headless-4.13.0.92 playwright-1.65.3 ruff-0.16.9 wheel-0.48.0
provider-e2e: fault injection did not match the expected UpstreamErrorType or outcome
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining autoclip!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
