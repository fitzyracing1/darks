<!-- dark-draft: langgenius/dify -->
<!-- draft-state: ready -->
# Upstream issue draft: langgenius/dify

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langgenius/dify/issues/new
- **Stars:** 163725 · **Generated:** 2026-12-26T06:41:59.733Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("DB Compatibility Matrix", "CodeQL")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### DB Compatibility Matrix (`.github/workflows/db-compatibility-matrix.yml`)

- Latest run on `main`: https://github.com/langgenius/dify/actions/runs/51882120374 — dark (conclusion: `failure`), 2026-12-26 02:10 UTC
- Dark since: 2026-12-26 02:10 UTC (first run of the current streak)
- Job / step: `MySQL 8.0 Integration` → `Run MySQL Container Integration Tests`
- Likely cause: ===== 2032 passed, 31 skipped, 343 warnings, 9 errors in 133.34s (0:02:13) =====

<details><summary>End of the job log</summary>

```
ERROR api/tests/e2e_tests/containers/repositories/test_agent_call_repository.py::test_external_continuation_preserves_invocation_on_postgres[agent_app] - AssertionError: assert 'mysql' == 'postgresql'
  - postgresql
  + mysql
ERROR api/tests/e2e_tests/containers/repositories/test_agent_call_repository.py::test_external_continuation_preserves_invocation_on_postgres[workflow] - AssertionError: assert 'mysql' == 'postgresql'
  - postgresql
  + mysql
===== 2032 passed, 31 skipped, 343 warnings, 9 errors in 133.34s (0:02:13) =====
##[error]Process completed with exit code 1.
```

</details>

### CodeQL (`.github/workflows/codeql.yml`)

- Latest run on `main`: https://github.com/langgenius/dify/actions/runs/51910059542 — dark (conclusion: `cancelled`), 2026-12-26 06:35 UTC
- Dark since: 2026-12-26 06:26 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining dify!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
