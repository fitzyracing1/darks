<!-- dark-draft: D4Vinci/Scrapling -->
<!-- draft-state: ready -->
# Upstream issue draft: D4Vinci/Scrapling

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/D4Vinci/Scrapling/issues/new
- **Stars:** 110232 · **Generated:** 2026-12-22T12:39:26.553Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Tests" workflow failing on main since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Tests** workflow (`.github/workflows/tests.yml`) on `main` has been failing since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/D4Vinci/Scrapling/actions/runs/50774596218 — dark (conclusion: `failure`), 2026-12-21 09:54 UTC
- Dark since: 2026-12-17 17:13 UTC (first run of the current streak)
- Job / step: `tests (3.11, macos-latest, py311)` → `Run tests`
- Likely cause: evaluation failed :( (642.26 seconds)

<details><summary>End of the job log</summary>

```
Coverage XML written to file coverage.xml
=========================== short test summary info ============================
FAILED ai/test_ai_mcp.py::TestRequestProfiles::test_profile_schemas_share_the_enum_and_keep_titles - KeyError: 'title'
========== 1 failed, 1381 passed, 1342 deselected in 97.39s (0:01:37) ==========
py311: exit 1 (99.36 seconds) /Users/runner/work/Scrapling/Scrapling/tests> pytest --cov=scrapling --cov-report=xml -m 'asyncio and not browser' --verbose --cov-append pid=16359
  py311: FAIL code 1 (638.30=setup[23.57]+cmd[515.37,99.36] seconds)
  evaluation failed :( (642.26 seconds)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Scrapling!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
