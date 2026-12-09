<!-- dark-draft: langgenius/dify -->
<!-- draft-state: ready -->
# Upstream issue draft: langgenius/dify

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langgenius/dify/issues/new
- **Stars:** 162703 · **Generated:** 2026-12-09T06:53:56.685Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "DB Compatibility Matrix" workflow failing on main since 2026-12-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **DB Compatibility Matrix** workflow (`.github/workflows/db-compatibility-matrix.yml`) on `main` has been failing since 2026-12-09. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/langgenius/dify/actions/runs/48211227873 — dark (conclusion: `failure`), 2026-12-09 02:12 UTC
- Dark since: 2026-12-09 02:12 UTC (first run of the current streak)
- Job / step: `MySQL 8.0 Integration` → `Run MySQL Container Integration Tests`
- Likely cause: ==== 1 failed, 2075 passed, 31 skipped, 343 warnings in 1918.17s (0:31:58) =====

<details><summary>End of the job log</summary>

```
- generated xml file: /home/runner/work/dify/dify/test-results/mysql-8.0-integration.xml -
=========================== short test summary info ============================
FAILED api/tests/e2e_tests/containers/repositories/knowledge/test_dataset_creation.py::test_template_locks_cover_and_workflow_files_in_reclamation_order[True] - sqlalchemy.exc.OperationalError: (pymysql.err.OperationalE…
[SQL: DELETE FROM upload_files WHERE upload_files.id = %(id_1)s]
[parameters: {'id_1': '69821a26-b041-49ae-b540-bdbb9f1a7c19'}]
(Background on this error at: https://sqlalche.me/e/20/e3q8)
==== 1 failed, 2075 passed, 31 skipped, 343 warnings in 1918.17s (0:31:58) =====
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dify!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
