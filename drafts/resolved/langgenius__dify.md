<!-- dark-draft: langgenius/dify -->
<!-- draft-state: resolved -->
# Upstream issue draft: langgenius/dify

- **Status:** resolved — lit again (2026-12-30); nothing to file
- **Would be filed at:** https://github.com/langgenius/dify/issues/new
- **Stars:** 163942 · **Generated:** 2026-12-29T18:39:01.569Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "DB Compatibility Matrix" workflow failing on main since 2026-12-29
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **DB Compatibility Matrix** workflow (`.github/workflows/db-compatibility-matrix.yml`) on `main` has been failing since 2026-12-29. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/langgenius/dify/actions/runs/52431896720 — dark (conclusion: `failure`), 2026-12-29 02:17 UTC
- Dark since: 2026-12-29 02:17 UTC (first run of the current streak)
- Job / step: `MySQL 8.4 Integration` → `Run MySQL Container Integration Tests`
- Likely cause: ===== 2032 passed, 31 skipped, 343 warnings, 9 errors in 137.72s (0:02:17) =====

<details><summary>End of the job log</summary>

```
ERROR api/tests/e2e_tests/containers/repositories/test_agent_call_repository.py::test_external_continuation_preserves_invocation_on_postgres[agent_app] - AssertionError: assert 'mysql' == 'postgresql'
  - postgresql
  + mysql
ERROR api/tests/e2e_tests/containers/repositories/test_agent_call_repository.py::test_external_continuation_preserves_invocation_on_postgres[workflow] - AssertionError: assert 'mysql' == 'postgresql'
  - postgresql
  + mysql
===== 2032 passed, 31 skipped, 343 warnings, 9 errors in 137.72s (0:02:17) =====
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dify!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
