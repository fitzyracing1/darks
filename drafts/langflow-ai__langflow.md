<!-- dark-draft: langflow-ai/langflow -->
<!-- draft-state: ready -->
# Upstream issue draft: langflow-ai/langflow

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langflow-ai/langflow/issues/new
- **Stars:** 157069 · **Generated:** 2026-12-02T18:51:00.767Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("Deploy Storybook to GitHub Pages", "GP Download Translations", "Nightly Build", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Deploy Storybook to GitHub Pages (`.github/workflows/deploy-storybook.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/46696186712 — dark (conclusion: `failure`), 2026-12-01 16:51 UTC
- Dark since: 2026-09-16 01:11 UTC (first run of the current streak)
- Job / step: `Deploy Storybook` → `Deploy to GitHub Pages`
- Likely cause: Error: Failed to create deployment (status: 400) with build version 2a5a4360e4192a658f0a53fdc48f6d0f0acbe4ea. Request ID 7809:C8AB1:F09D44:2F4B2A6:6B0EFBB9 Responded with: Missing environment. Ensure your workflow's deployment job has an en

<details><summary>End of the job log</summary>

```
Found 1 artifact(s)
Creating Pages deployment with payload:
{
	"artifact_id": 15514366886,
	"pages_build_version": "2a5a4360e4192a658f0a53fdc48f6d0f0acbe4ea",
	"oidc_token": "***"
}
##[error]Creating Pages deployment failed
```

</details>

### GP Download Translations (`.github/workflows/gp-download.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/46765631428 — dark (conclusion: `failure`), 2026-12-01 23:00 UTC
- Dark since: 2026-11-16 23:01 UTC (first run of the current streak)
- Job / step: `Download translations from Globalization Pipeline` → `Download translations from GP`
- Likely cause: FAILED languages: ['fr', 'ja', 'es', 'de', 'pt', 'zh-Hans', 'tr']

<details><summary>End of the job log</summary>

```
Downloading 'pt' translations...
  Error downloading 'pt': 401 Client Error: Unauthorized for url: https://g11n-pipeline-api.straker.global/translate/rest/langflow-test/v2/bundles/langflow-ui/pt
Downloading 'zh-Hans' translations...
  Error downloading 'zh-Hans': 401 Client Error: Unauthorized for url: https://g11n-pipeline-api.straker.global/translate/rest/langflow-test/v2/bundles/langflow-ui/zh-Hans
Downloading 'tr' translations...
  Error downloading 'tr': 403 Client Error: Forbidden for url: https://g11n-pipeline-api.straker.global/translate/rest/langflow-test/v2/bundles/langflow-ui/tr
FAILED languages: ['fr', 'ja', 'es', 'de', 'pt', 'zh-Hans', 'tr']
##[error]Process completed with exit code 1.
```

</details>

### Nightly Build (`.github/workflows/nightly_build.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/46779088707 — dark (conclusion: `failure`), 2026-12-02 00:27 UTC
- Dark since: 2026-11-18 00:22 UTC (first run of the current streak)
- Job / step: `create-nightly-tag` → `Commit tag`
- Likely cause: GitHub's workflow permission check still timed out after 4 attempts.

<details><summary>End of the job log</summary>

```
error: failed to push some refs to 'https://github.com/langflow-ai/langflow'
+ grep -Fq 'Unable to determine if workflow can be created or updated due to timeout' /tmp/tmp.mLPwMrWToF
+ (( attempt == max_attempts ))
+ echo 'GitHub'\''s workflow permission check still timed out after 4 attempts.'
GitHub's workflow permission check still timed out after 4 attempts.
+ exit 1
+ rm -f /tmp/tmp.mLPwMrWToF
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

### A11y / IBM Equal Access Scans (`.github/workflows/a11y-scan.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/46794174888 — dark (conclusion: `failure`), 2026-12-02 02:19 UTC
- Dark since: 2026-12-02 02:19 UTC (first run of the current streak)
- Job / step: `Python route scan (real backend, nightly)` → `Run Python Route Scan`
- Likely cause: No files were found with the provided path: python-route-scan. No artifacts will be uploaded.

<details><summary>End of the job log</summary>

```
    )
    ^
  File "/home/runner/work/_temp/setup-uv-cache/archive-v0/mV_WoL5xtigwAk2M/lib/python3.13/site-packages/playwright/_impl/_connection.py", line 563, in wrap_api_call
    raise rewrite_error(error, f"{parsed_st['apiName']}: {error}") from None
playwright._impl._errors.TimeoutError: Page.goto: Timeout 45000ms exceeded.
Call log:
  - navigating to "http://localhost:3000/flows", waiting until "domcontentloaded"
##[error]Process completed with exit code 1.
```

</details>

### Mend (`.github/workflows/mend.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/46913594362 — dark (conclusion: `failure`), 2026-12-02 15:21 UTC
- Dark since: 2026-12-02 15:21 UTC (first run of the current streak)
- Job / step: `mend-scan` → `Run Mend Scan`
- Likely cause: [ERROR] [2026-12-02 15:25:42,253 +0000] - Process finished with exit code ERROR (-1)

<details><summary>End of the job log</summary>

```
======================================================================================================================================================
Fetch Configuration                                  COMPLETED                  00:00:00.334               --------
======================================================================================================================================================
Elapsed running time:                                                           00:00:00.334
======================================================================================================================================================
Process finished with exit code ERROR (-1)
[ERROR] [2026-12-02 15:25:42,253 +0000] - Process finished with exit code ERROR (-1)
##[error]Process completed with exit code 255.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langflow!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
