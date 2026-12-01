<!-- dark-draft: langflow-ai/langflow -->
<!-- draft-state: ready -->
# Upstream issue draft: langflow-ai/langflow

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langflow-ai/langflow/issues/new
- **Stars:** 157040 · **Generated:** 2026-12-01T01:12:16.654Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("Deploy Storybook to GitHub Pages", "GP Download Translations", "Nightly Build", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Deploy Storybook to GitHub Pages (`.github/workflows/deploy-storybook.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/45445024191 — dark (conclusion: `failure`), 2026-11-24 17:07 UTC
- Dark since: 2026-09-16 01:11 UTC (first run of the current streak)
- Job / step: `Deploy Storybook` → `Deploy to GitHub Pages`
- Likely cause: Error: Failed to create deployment (status: 400) with build version 6c9aea6f5d5f47a76a25e8e3e1b4779a4f83d522. Request ID 409B:49A4E:19EFC81:51EDA6E:6B05C4DC Responded with: Missing environment. Ensure your workflow's deployment job has an e

<details><summary>End of the job log</summary>

```
Found 1 artifact(s)
Creating Pages deployment with payload:
{
	"artifact_id": 14943824757,
	"pages_build_version": "6c9aea6f5d5f47a76a25e8e3e1b4779a4f83d522",
	"oidc_token": "***"
}
##[error]Creating Pages deployment failed
```

</details>

### GP Download Translations (`.github/workflows/gp-download.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/46532629876 — dark (conclusion: `failure`), 2026-11-30 23:00 UTC
- Dark since: 2026-11-16 23:01 UTC (first run of the current streak)
- Job / step: `Download translations from Globalization Pipeline` → `Download translations from GP`
- Likely cause: FAILED languages: ['fr', 'ja', 'es', 'de', 'pt', 'zh-Hans', 'tr']

<details><summary>End of the job log</summary>

```
Downloading 'pt' translations...
  Error downloading 'pt': 403 Client Error: Forbidden for url: https://g11n-pipeline-api.straker.global/translate/rest/langflow-test/v2/bundles/langflow-ui/pt
Downloading 'zh-Hans' translations...
  Error downloading 'zh-Hans': 403 Client Error: Forbidden for url: https://g11n-pipeline-api.straker.global/translate/rest/langflow-test/v2/bundles/langflow-ui/zh-Hans
Downloading 'tr' translations...
  Error downloading 'tr': 403 Client Error: Forbidden for url: https://g11n-pipeline-api.straker.global/translate/rest/langflow-test/v2/bundles/langflow-ui/tr
FAILED languages: ['fr', 'ja', 'es', 'de', 'pt', 'zh-Hans', 'tr']
##[error]Process completed with exit code 1.
```

</details>

### Nightly Build (`.github/workflows/nightly_build.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/46546013696 — dark (conclusion: `failure`), 2026-12-01 00:32 UTC
- Dark since: 2026-11-18 00:22 UTC (first run of the current streak)
- Job / step: `create-nightly-tag` → `Commit tag`
- Likely cause: GitHub's workflow permission check still timed out after 4 attempts.

<details><summary>End of the job log</summary>

```
error: failed to push some refs to 'https://github.com/langflow-ai/langflow'
+ grep -Fq 'Unable to determine if workflow can be created or updated due to timeout' /tmp/tmp.HBRlkdYjge
+ (( attempt == max_attempts ))
+ echo 'GitHub'\''s workflow permission check still timed out after 4 attempts.'
GitHub's workflow permission check still timed out after 4 attempts.
+ exit 1
+ rm -f /tmp/tmp.HBRlkdYjge
##[error]Process completed with exit code 1.
```

</details>

### Mend (`.github/workflows/mend.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/46362462061 — dark (conclusion: `failure`), 2026-11-30 05:52 UTC
- Dark since: 2026-11-27 17:03 UTC (first run of the current streak)
- Job / step: `mend-scan` → `Export Python deps for Mend`
- Likely cause: your requirements are unsatisfiable.

<details><summary>End of the job log</summary>

```
Trying to restore cache from GitHub Actions cache with key: setup-uv-2-x86_64-unknown-linux-gnu-ubuntu-26.04-3.12.16-be95da31be1baf32d25a8995254a454b8e8f20dfb3c8162ec547963fb44abd7a
No GitHub Actions cache found for key: setup-uv-2-x86_64-unknown-linux-gnu-ubuntu-26.04-3.12.16-be95da31be1baf32d25a8995254a454b8e8f20dfb3c8162ec547963fb44abd7a
  × No solution found when resolving dependencies:
  ╰─▶ Because there is no version of ibm-db{platform_machine != 'aarch64' or
      sys_platform != 'linux'}==3.2.9 and you require ibm-db{platform_machine
      != 'aarch64' or sys_platform != 'linux'}==3.2.9, we can conclude that
      your requirements are unsatisfiable.
##[error]Process completed with exit code 1.
```

</details>

### A11y / IBM Equal Access Scans (`.github/workflows/a11y-scan.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/46339805848 — dark (conclusion: `failure`), 2026-11-30 02:16 UTC
- Dark since: 2026-11-30 02:16 UTC (first run of the current streak)
- Job / step: `Python route scan (real backend, nightly)` → `Run Python Route Scan`
- Likely cause: No files were found with the provided path: python-route-scan. No artifacts will be uploaded.

<details><summary>End of the job log</summary>

```
    )
    ^
  File "/home/runner/work/_temp/setup-uv-cache/archive-v0/hskMNdTCV_yRUO66/lib/python3.13/site-packages/playwright/_impl/_connection.py", line 563, in wrap_api_call
    raise rewrite_error(error, f"{parsed_st['apiName']}: {error}") from None
playwright._impl._errors.TimeoutError: Page.goto: Timeout 45000ms exceeded.
Call log:
  - navigating to "http://localhost:3000/flows", waiting until "domcontentloaded"
##[error]Process completed with exit code 1.
```

</details>

### Cross-Bundle Test (`.github/workflows/cross-bundle-test.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/46365407844 — dark (conclusion: `failure`), 2026-11-30 06:18 UTC
- Dark since: 2026-11-30 06:18 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Store pytest durations (`.github/workflows/store_pytest_durations.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/46369111544 — dark (conclusion: `failure`), 2026-11-30 06:49 UTC
- Dark since: 2026-11-30 06:49 UTC (first run of the current streak)
- Job / step: `measure (main) / Unit Tests - Python 3.14 - Group 8` → `Run unit tests`
- Likely cause: Event loop is closed

<details><summary>End of the job log</summary>

```
[gw0] [ 93%] PASSED src/backend/tests/unit/test_process.py::test_tweak_no_node_id_numeric
src/backend/tests/unit/test_process.py::test_tweaks_schema_accepts_numerics
[gw0] [ 93%] PASSED src/backend/tests/unit/test_process.py::test_tweaks_schema_accepts_numerics
src/backend/tests/unit/test_process.py::test_apply_tweaks_dict_field_type
[gw0] [ 93%] PASSED src/backend/tests/unit/test_process.py::test_apply_tweaks_dict_field_type
src/backend/tests/unit/test_redis_job_queue_service.py::test_redis_service_owner_local_cancel_flushes_sentinel_to_consumer_before_first_event
[gw1] [ 93%] PASSED src/backend/tests/unit/test_message_history_pagination.py::test_history_window_bounds[messages/shared-query4-200-0]
##[error]test_redis_service_owner_local_cancel_flushes_sentinel_to_consumer_before_first_event
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langflow!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
