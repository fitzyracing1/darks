<!-- dark-draft: langgenius/dify -->
<!-- draft-state: ready -->
# Upstream issue draft: langgenius/dify

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langgenius/dify/issues/new
- **Stars:** 163016 · **Generated:** 2026-12-14T07:03:35.058Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("DB Compatibility Matrix", "Run Full VDB Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### DB Compatibility Matrix (`.github/workflows/db-compatibility-matrix.yml`)

- Latest run on `main`: https://github.com/langgenius/dify/actions/runs/49197206387 — dark (conclusion: `failure`), 2026-12-14 02:15 UTC
- Dark since: 2026-12-12 02:14 UTC (first run of the current streak)
- Job / step: `MySQL 8.0 Integration` → `Run MySQL Container Integration Tests`
- Likely cause: ===== 1 failed, 2080 passed, 31 skipped, 343 warnings in 392.95s (0:06:32) =====

<details><summary>End of the job log</summary>

```
- generated xml file: /home/runner/work/dify/dify/test-results/mysql-8.0-integration.xml -
=========================== short test summary info ============================
FAILED api/tests/e2e_tests/containers/repositories/knowledge/test_dataset_creation.py::test_template_locks_cover_and_workflow_files_in_reclamation_order[True] - sqlalchemy.exc.OperationalError: (pymysql.err.OperationalE…
[SQL: DELETE FROM upload_files WHERE upload_files.id = %(id_1)s]
[parameters: {'id_1': 'a3f91089-48ed-4e0e-96de-aecd6af22aa5'}]
(Background on this error at: https://sqlalche.me/e/20/e3q8)
===== 1 failed, 2080 passed, 31 skipped, 343 warnings in 392.95s (0:06:32) =====
##[error]Process completed with exit code 1.
```

</details>

### Run Full VDB Tests (`.github/workflows/vdb-tests-full.yml`)

- Latest run on `main`: https://github.com/langgenius/dify/actions/runs/49202391021 — dark (conclusion: `failure`), 2026-12-14 03:01 UTC
- Dark since: 2026-12-14 03:01 UTC (first run of the current streak)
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
