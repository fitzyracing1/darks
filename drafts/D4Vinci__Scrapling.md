<!-- dark-draft: D4Vinci/Scrapling -->
<!-- draft-state: ready -->
# Upstream issue draft: D4Vinci/Scrapling

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/D4Vinci/Scrapling/issues/new
- **Stars:** 110369 · **Generated:** 2026-12-23T18:36:51.411Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Tests" workflow failing on main since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Tests** workflow (`.github/workflows/tests.yml`) on `main` has been failing since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/D4Vinci/Scrapling/actions/runs/51298549344 — dark (conclusion: `failure`), 2026-12-23 09:31 UTC
- Dark since: 2026-12-17 17:13 UTC (first run of the current streak)
- Job / step: `tests (3.11, macos-latest, py311)` → `Run tests`
- Likely cause: evaluation failed :( (636.31 seconds)

<details><summary>End of the job log</summary>

```
Coverage XML written to file coverage.xml
=========================== short test summary info ============================
FAILED ai/test_ai_mcp.py::TestRequestProfiles::test_profile_schemas_share_the_enum_and_keep_titles - KeyError: 'title'
========== 1 failed, 1381 passed, 1342 deselected in 95.45s (0:01:35) ==========
py311: exit 1 (97.22 seconds) /Users/runner/work/Scrapling/Scrapling/tests> pytest --cov=scrapling --cov-report=xml -m 'asyncio and not browser' --verbose --cov-append pid=16433
  py311: FAIL code 1 (630.22=setup[26.61]+cmd[506.39,97.22] seconds)
  evaluation failed :( (636.31 seconds)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Scrapling!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
