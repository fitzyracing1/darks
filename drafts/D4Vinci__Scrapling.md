<!-- dark-draft: D4Vinci/Scrapling -->
<!-- draft-state: ready -->
# Upstream issue draft: D4Vinci/Scrapling

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/D4Vinci/Scrapling/issues/new
- **Stars:** 108277 · **Generated:** 2026-12-06T18:38:05.019Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Tests" workflow failing on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Tests** workflow (`.github/workflows/tests.yml`) on `main` has been failing since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/D4Vinci/Scrapling/actions/runs/47098486572 — dark (conclusion: `failure`), 2026-12-03 11:42 UTC
- Dark since: 2026-12-03 00:11 UTC (first run of the current streak)
- Job / step: `tests (3.13, macos-latest, py313)` → `Run tests`
- Likely cause: evaluation failed :( (479.29 seconds)

<details><summary>End of the job log</summary>

```
=========================== short test summary info ============================
FAILED fetchers/test_cloudflare_readiness.py::test_async_widget_with_pending_request - AssertionError: None
assert False
========== 1 failed, 163 passed, 2190 deselected in 472.33s (0:07:52) ==========
py313: exit 1 (473.72 seconds) /Users/runner/work/Scrapling/Scrapling/tests> pytest --cov=scrapling --cov-report=xml -m browser --verbose pid=1333
  py313: FAIL code 1 (476.20=setup[2.48]+cmd[473.72] seconds)
  evaluation failed :( (479.29 seconds)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Scrapling!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
