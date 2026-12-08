<!-- dark-draft: langgenius/dify -->
<!-- draft-state: ready -->
# Upstream issue draft: langgenius/dify

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langgenius/dify/issues/new
- **Stars:** 162640 · **Generated:** 2026-12-08T12:45:02.939Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("DB Compatibility Matrix", "Build and Push API & Web")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### DB Compatibility Matrix (`.github/workflows/db-compatibility-matrix.yml`)

- Latest run on `main`: https://github.com/langgenius/dify/actions/runs/47968937456 — dark (conclusion: `failure`), 2026-12-08 02:12 UTC
- Dark since: 2026-12-08 02:12 UTC (first run of the current streak)
- Job / step: `MySQL 8.0 Integration` → `Run MySQL Container Integration Tests`
- Likely cause: ==== 1 failed, 2075 passed, 31 skipped, 343 warnings in 1943.21s (0:32:23) =====

<details><summary>End of the job log</summary>

```
- generated xml file: /home/runner/work/dify/dify/test-results/mysql-8.0-integration.xml -
=========================== short test summary info ============================
FAILED api/tests/e2e_tests/containers/repositories/knowledge/test_dataset_creation.py::test_template_locks_cover_and_workflow_files_in_reclamation_order[True] - sqlalchemy.exc.OperationalError: (pymysql.err.OperationalE…
[SQL: DELETE FROM upload_files WHERE upload_files.id = %(id_1)s]
[parameters: {'id_1': '561e3a76-97ba-42cf-a8ac-c3ed101b00f1'}]
(Background on this error at: https://sqlalche.me/e/20/e3q8)
==== 1 failed, 2075 passed, 31 skipped, 343 warnings in 1943.21s (0:32:23) =====
##[error]Process completed with exit code 1.
```

</details>

### Build and Push API & Web (`.github/workflows/build-push.yml`)

- Latest run on `main`: https://github.com/langgenius/dify/actions/runs/48047272473 — dark (conclusion: `failure`), 2026-12-08 11:11 UTC
- Dark since: 2026-12-08 10:51 UTC (first run of the current streak)
- Job / step: `build (build-agent-local-sandbox-amd64, DIFY_AGENT_LOCAL_SANDBOX_IMAGE_NAME, local-sandbox, {{def...` → `Build Docker image`
- Likely cause: The strategy configuration was canceled because "build.build-web-amd64_DIFY_WEB_" failed

<details><summary>End of the job log</summary>

```
      ]
    }
  }
}
[command]/opt/hostedtoolcache/depot/latest/x64/depot version
depot version 2.103.40 (2026-12-08)
https://github.com/depot/cli/releases/tag/v2.103.40
##[error]Step canceled by GitHub (see: https://depot.dev/docs/github-actions/troubleshooting#error-step-canceled-by-github)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dify!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
