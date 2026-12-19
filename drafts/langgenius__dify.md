<!-- dark-draft: langgenius/dify -->
<!-- draft-state: ready -->
# Upstream issue draft: langgenius/dify

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langgenius/dify/issues/new
- **Stars:** 163346 · **Generated:** 2026-12-19T18:34:09.980Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Build and Push API & Web", "DB Compatibility Matrix", "Post-Merge Checks")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Build and Push API & Web (`.github/workflows/build-push.yml`)

- Latest run on `main`: https://github.com/langgenius/dify/actions/runs/50521963506 — dark (conclusion: `failure`), 2026-12-19 18:12 UTC
- Dark since: 2026-12-19 00:44 UTC (first run of the current streak)
- Job / step: `build (build-web-amd64, DIFY_WEB_IMAGE_NAME, web, {{defaultContext}}, web/Dockerfile, linux/amd64...` → `Build Docker image`
- Likely cause: The strategy configuration was canceled because "build.build-api-amd64_DIFY_API_" failed

<details><summary>End of the job log</summary>

```
#17 CACHED
#13 [packages 1/9] WORKDIR /app
#13 CACHED
#18 [builder 2/5] COPY --from=packages /app/ .
#18 CANCELED
Build Summary: https://depot.dev/orgs/mx7lpzp5dl/projects/smkxz53ddb/builds/8snbqtzds6
failed to solve: Canceled: context canceled
##[error]failed with: failed to solve: Canceled: context canceled
```

</details>

### DB Compatibility Matrix (`.github/workflows/db-compatibility-matrix.yml`)

- Latest run on `main`: https://github.com/langgenius/dify/actions/runs/50429892464 — dark (conclusion: `failure`), 2026-12-19 02:10 UTC
- Dark since: 2026-12-19 02:10 UTC (first run of the current streak)
- Job / step: `MySQL 8.4 Integration` → `Run MySQL Container Integration Tests`
- Likely cause: ===== 1 failed, 2062 passed, 31 skipped, 343 warnings in 406.65s (0:06:46) =====

<details><summary>End of the job log</summary>

```
- generated xml file: /home/runner/work/dify/dify/test-results/mysql-8.4-integration.xml -
=========================== short test summary info ============================
FAILED api/tests/e2e_tests/containers/repositories/knowledge/test_dataset_creation.py::test_template_locks_cover_and_workflow_files_in_reclamation_order[True] - sqlalchemy.exc.OperationalError: (pymysql.err.OperationalE…
[SQL: DELETE FROM upload_files WHERE upload_files.id = %(id_1)s]
[parameters: {'id_1': '4672eda7-d3b6-4566-af48-69158ffbd94d'}]
(Background on this error at: https://sqlalche.me/e/20/e3q8)
===== 1 failed, 2062 passed, 31 skipped, 343 warnings in 406.65s (0:06:46) =====
##[error]Process completed with exit code 1.
```

</details>

### Post-Merge Checks (`.github/workflows/post-merge.yml`)

- Latest run on `main`: https://github.com/langgenius/dify/actions/runs/50521963483 — dark (conclusion: `failure`), 2026-12-19 18:12 UTC
- Dark since: 2026-12-19 17:26 UTC (first run of the current streak)
- Job / step: `External Runtime E2E / Web Full-Stack E2E` → `Run prepared and external runtime E2E tests`
- Likely cause: 4 seed tasks blocked. Re-run with --allow-blocked only when partial readiness is intentional.

<details><summary>End of the job log</summary>

```
 Container docker-ssrf_proxy-1  Removed
 Container docker-sandbox-1  Removed
 Network docker_ssrf_proxy_network  Removing
 Network docker_default  Removing
 Network docker_ssrf_proxy_network  Removed
 Network docker_default  Removed
4 seed tasks blocked. Re-run with --allow-blocked only when partial readiness is intentional.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dify!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
