<!-- dark-draft: D4Vinci/Scrapling -->
<!-- draft-state: ready -->
# Upstream issue draft: D4Vinci/Scrapling

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/D4Vinci/Scrapling/issues/new
- **Stars:** 108652 · **Generated:** 2026-12-09T12:47:44.899Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Tests" workflow failing on main since 2026-12-08
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Tests** workflow (`.github/workflows/tests.yml`) on `main` has been failing since 2026-12-08. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/D4Vinci/Scrapling/actions/runs/48061046309 — dark (conclusion: `failure`), 2026-12-08 12:34 UTC
- Dark since: 2026-12-08 12:34 UTC (first run of the current streak)
- Job / step: `tests (3.11, macos-latest, py311)` → `Run tests`
- Likely cause: evaluation failed :( (638.48 seconds)

<details><summary>End of the job log</summary>

```
=========================== short test summary info ============================
FAILED fetchers/test_cloudflare_readiness.py::test_async_widget_with_pending_request - AssertionError: None
assert False
========== 1 failed, 166 passed, 2459 deselected in 630.60s (0:10:30) ==========
py311: exit 1 (632.16 seconds) /Users/runner/work/Scrapling/Scrapling/tests> pytest --cov=scrapling --cov-report=xml -m browser --verbose pid=1395
  py311: FAIL code 1 (634.59=setup[2.44]+cmd[632.16] seconds)
  evaluation failed :( (638.48 seconds)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Scrapling!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
