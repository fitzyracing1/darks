<!-- dark-draft: langgenius/dify -->
<!-- draft-state: ready -->
# Upstream issue draft: langgenius/dify

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langgenius/dify/issues/new
- **Stars:** 163852 · **Generated:** 2026-12-28T06:52:34.343Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("DB Compatibility Matrix", "Run Full VDB Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### DB Compatibility Matrix (`.github/workflows/db-compatibility-matrix.yml`)

- Latest run on `main`: https://github.com/langgenius/dify/actions/runs/52207761633 — dark (conclusion: `failure`), 2026-12-28 02:12 UTC
- Dark since: 2026-12-26 02:10 UTC (first run of the current streak)
- Job / step: `MySQL 8.0 Integration` → `Run MySQL Container Integration Tests`
- Likely cause: ===== 2032 passed, 31 skipped, 343 warnings, 9 errors in 130.23s (0:02:10) =====

<details><summary>End of the job log</summary>

```
ERROR api/tests/e2e_tests/containers/repositories/test_agent_call_repository.py::test_external_continuation_preserves_invocation_on_postgres[agent_app] - AssertionError: assert 'mysql' == 'postgresql'
  - postgresql
  + mysql
ERROR api/tests/e2e_tests/containers/repositories/test_agent_call_repository.py::test_external_continuation_preserves_invocation_on_postgres[workflow] - AssertionError: assert 'mysql' == 'postgresql'
  - postgresql
  + mysql
===== 2032 passed, 31 skipped, 343 warnings, 9 errors in 130.23s (0:02:10) =====
##[error]Process completed with exit code 1.
```

</details>

### Run Full VDB Tests (`.github/workflows/vdb-tests-full.yml`)

- Latest run on `main`: https://github.com/langgenius/dify/actions/runs/52213645045 — dark (conclusion: `failure`), 2026-12-28 03:00 UTC
- Dark since: 2026-12-28 03:00 UTC (first run of the current streak)
- Job / step: `Full VDB Tests (3.13)` → `Test Vector Stores`
- Likely cause: E   ModuleNotFoundError: No module named 'openai'

<details><summary>End of the job log</summary>

```
api/providers/vdb/vdb-tencent/tests/e2e_tests/conftest.py:14: in <module>
    from xinference_client.types import Embedding
api/.venv/lib/python3.13/site-packages/xinference_client/types.py:19: in <module>
    from ._compat import (
api/.venv/lib/python3.13/site-packages/xinference_client/_compat.py:56: in <module>
    from openai.types.chat.chat_completion_named_tool_choice_param import (
E   ModuleNotFoundError: No module named 'openai'
##[error]Process completed with exit code 4.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dify!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
