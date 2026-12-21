<!-- dark-draft: langflow-ai/langflow -->
<!-- draft-state: ready -->
# Upstream issue draft: langflow-ai/langflow

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langflow-ai/langflow/issues/new
- **Stars:** 157404 · **Generated:** 2026-12-21T12:40:06.397Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("GP Download Translations", "Nightly Build", "A11y / IBM Equal Access Scans", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### GP Download Translations (`.github/workflows/gp-download.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/50691942235 — dark (conclusion: `failure`), 2026-12-20 23:00 UTC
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
  Error downloading 'tr': 401 Client Error: Unauthorized for url: https://g11n-pipeline-api.straker.global/translate/rest/langflow-test/v2/bundles/langflow-ui/tr
FAILED languages: ['fr', 'ja', 'es', 'de', 'pt', 'zh-Hans', 'tr']
##[error]Process completed with exit code 1.
```

</details>

### Nightly Build (`.github/workflows/nightly_build.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/50700496191 — dark (conclusion: `failure`), 2026-12-21 00:23 UTC
- Dark since: 2026-12-19 00:18 UTC (first run of the current streak)
- Job / step: `Run Frontend Tests - Linux / Live provider smoke tests` → `Run live-provider smoke tests`
- Likely cause: 1 failed

<details><summary>End of the job log</summary>

```
Removing the temp database
tempDbPath /home/runner/work/langflow/langflow/src/frontend/temp
Temp database directory does not exist, skipping removal
  1 failed
    [chromium] › tests/live/llm-provider-smoke.spec.ts:9:5 › live OpenAI Basic Prompting reaches terminal success with output @release @starter-projects
  2 skipped
  4 passed (6.8m)
##[error]Process completed with exit code 1.
```

</details>

### A11y / IBM Equal Access Scans (`.github/workflows/a11y-scan.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/50712758528 — dark (conclusion: `failure`), 2026-12-21 02:13 UTC
- Dark since: 2026-12-21 02:13 UTC (first run of the current streak)
- Job / step: `Python route scan (real backend, nightly)` → `Run Python Route Scan`
- Likely cause: No files were found with the provided path: python-route-scan. No artifacts will be uploaded.

<details><summary>End of the job log</summary>

```
    )
    ^
  File "/home/runner/work/_temp/setup-uv-cache/archive-v0/ol9lqJmHxqpo6IkQ/lib/python3.13/site-packages/playwright/_impl/_connection.py", line 563, in wrap_api_call
    raise rewrite_error(error, f"{parsed_st['apiName']}: {error}") from None
playwright._impl._errors.TimeoutError: Page.goto: Timeout 45000ms exceeded.
Call log:
  - navigating to "http://localhost:3000/flows", waiting until "domcontentloaded"
##[error]Process completed with exit code 1.
```

</details>

### Store pytest durations (`.github/workflows/store_pytest_durations.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/50745354972 — dark (conclusion: `failure`), 2026-12-21 06:44 UTC
- Dark since: 2026-12-21 06:44 UTC (first run of the current streak)
- Job / step: `measure (main) / Unit Tests - Python 3.14 - Group 8` → `Run unit tests`
- Likely cause: TestAPIRequestSSRFProtection.test_ssrf_protection_allows_public_urls (src/backend/tests/unit/components/data_source/test_api_request_component.py:610)

<details><summary>End of the job log</summary>

```
[gw0] [ 35%] PASSED src/backend/tests/unit/components/bundles/google/test_google_bq_sql_executor_component.py::TestBigQueryExecutorComponent::test_execute_sql_success
src/backend/tests/unit/components/bundles/google/test_google_search_api.py::TestGoogleSearchAPICore::test_search_google_success
[gw0] [ 35%] PASSED src/backend/tests/unit/components/bundles/google/test_google_search_api.py::TestGoogleSearchAPICore::test_search_google_success
src/backend/tests/unit/components/data_source/test_api_request_component.py::TestAPIRequestComponent::test_make_request_timeout
[gw0] [ 35%] PASSED src/backend/tests/unit/components/data_source/test_api_request_component.py::TestAPIRequestComponent::test_make_request_timeout
src/backend/tests/unit/components/data_source/test_api_request_component.py::TestAPIRequestComponent::test_response_info_content_disposition_path_traversal
[gw0] [ 35%] PASSED src/backend/tests/unit/components/data_source/test_api_request_component.py::TestAPIRequestComponent::test_response_info_content_disposition_path_traversal
##[error]TestAPIRequestSSRFProtection.test_ssrf_protection_allows_public_urls
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langflow!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
