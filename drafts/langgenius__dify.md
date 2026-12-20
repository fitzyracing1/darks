<!-- dark-draft: langgenius/dify -->
<!-- draft-state: ready -->
# Upstream issue draft: langgenius/dify

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langgenius/dify/issues/new
- **Stars:** 163368 · **Generated:** 2026-12-20T06:40:22.542Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Build and Push API & Web", "DB Compatibility Matrix")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Build and Push API & Web (`.github/workflows/build-push.yml`)

- Latest run on `main`: https://github.com/langgenius/dify/actions/runs/50591564846 — dark (conclusion: `failure`), 2026-12-20 06:31 UTC
- Dark since: 2026-12-19 00:44 UTC (first run of the current streak)
- Job / step: `build (build-agent-local-sandbox-arm64, DIFY_AGENT_LOCAL_SANDBOX_IMAGE_NAME, local-sandbox, {{def...` → `Build Docker image`
- Likely cause: The strategy configuration was canceled because "build.build-api-amd64_DIFY_API_" failed

<details><summary>End of the job log</summary>

```
#11 9.747 Setting up libcap2-bin (1:2.66-4+deb12u3+b1) ...
#11 9.771 Setting up zip (3.0-13+deb12u1) ...
#11 9.792 Setting up perl-modules-5.36 (5.36.0-7+deb12u4) ...
#11 9.815 Setting up librtmp1:arm64 (2.4+20151223.gitfa8646d.1-2+b2) ...
#11 CANCELED
Build Summary: https://depot.dev/orgs/mx7lpzp5dl/projects/smkxz53ddb/builds/sgb6nlz7vv
failed to solve: Canceled: context canceled
##[error]failed with: failed to solve: Canceled: context canceled
```

</details>

### DB Compatibility Matrix (`.github/workflows/db-compatibility-matrix.yml`)

- Latest run on `main`: https://github.com/langgenius/dify/actions/runs/50568871059 — dark (conclusion: `failure`), 2026-12-20 02:10 UTC
- Dark since: 2026-12-19 02:10 UTC (first run of the current streak)
- Job / step: `MySQL 8.0 Integration` → `Run MySQL Container Integration Tests`
- Likely cause: ===== 1 failed, 2062 passed, 31 skipped, 343 warnings in 468.15s (0:07:48) =====

<details><summary>End of the job log</summary>

```
- generated xml file: /home/runner/work/dify/dify/test-results/mysql-8.0-integration.xml -
=========================== short test summary info ============================
FAILED api/tests/e2e_tests/containers/repositories/knowledge/test_dataset_creation.py::test_template_locks_cover_and_workflow_files_in_reclamation_order[True] - sqlalchemy.exc.OperationalError: (pymysql.err.OperationalE…
[SQL: DELETE FROM upload_files WHERE upload_files.id = %(id_1)s]
[parameters: {'id_1': '3b36421a-69da-4ea5-91ff-ab0a82412052'}]
(Background on this error at: https://sqlalche.me/e/20/e3q8)
===== 1 failed, 2062 passed, 31 skipped, 343 warnings in 468.15s (0:07:48) =====
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dify!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
