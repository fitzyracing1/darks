<!-- dark-draft: langflow-ai/langflow -->
<!-- draft-state: ready -->
# Upstream issue draft: langflow-ai/langflow

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langflow-ai/langflow/issues/new
- **Stars:** 157295 · **Generated:** 2026-12-16T00:52:06.672Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("GP Download Translations", "Nightly Build", "Store pytest durations", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### GP Download Translations (`.github/workflows/gp-download.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/49669271240 — dark (conclusion: `failure`), 2026-12-15 23:00 UTC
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

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/49428986758 — dark (conclusion: `failure`), 2026-12-15 00:26 UTC
- Dark since: 2026-12-08 00:21 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Store pytest durations (`.github/workflows/store_pytest_durations.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/49231175104 — dark (conclusion: `failure`), 2026-12-14 06:57 UTC
- Dark since: 2026-12-14 06:57 UTC (first run of the current streak)
- Job / step: `measure (release-1.15.0) / Unit Tests - Python 3.11 - Group 6` → `Run unit tests`
- Likely cause: Event loop is closed

<details><summary>End of the job log</summary>

```
[gw0] [ 36%] PASSED src/backend/tests/unit/components/bundles/google/test_google_bq_sql_executor_component.py::TestBigQueryExecutorComponent::test_query_with_parameters
src/backend/tests/unit/components/bundles/google/test_google_search_api.py::TestGoogleSearchAPICore::test_search_google_error_handling
[gw0] [ 36%] PASSED src/backend/tests/unit/components/bundles/google/test_google_search_api.py::TestGoogleSearchAPICore::test_search_google_error_handling
src/backend/tests/unit/components/data_source/test_api_request_component.py::TestAPIRequestComponent::test_component_versions[1.0.19]
[gw0] [ 36%] SKIPPED src/backend/tests/unit/components/data_source/test_api_request_component.py::TestAPIRequestComponent::test_component_versions[1.0.19]
src/backend/tests/unit/components/data_source/test_api_request_component.py::TestAPIRequestComponent::test_invalid_urls
[gw0] [ 36%] PASSED src/backend/tests/unit/components/data_source/test_api_request_component.py::TestAPIRequestComponent::test_invalid_urls
##[error]TestAPIRequestSSRFProtection.test_ssrf_protection_allows_public_urls
```

</details>

### A11y / IBM Equal Access Scans (`.github/workflows/a11y-scan.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/49445481090 — dark (conclusion: `failure`), 2026-12-15 02:17 UTC
- Dark since: 2026-12-15 02:17 UTC (first run of the current streak)
- Job / step: `Python route scan (real backend, nightly)` → `Run Python Route Scan`
- Likely cause: No files were found with the provided path: python-route-scan. No artifacts will be uploaded.

<details><summary>End of the job log</summary>

```
    )
    ^
  File "/home/runner/work/_temp/setup-uv-cache/archive-v0/tnrKWqSjAdG0nW1a/lib/python3.13/site-packages/playwright/_impl/_connection.py", line 563, in wrap_api_call
    raise rewrite_error(error, f"{parsed_st['apiName']}: {error}") from None
playwright._impl._errors.TimeoutError: Page.goto: Timeout 45000ms exceeded.
Call log:
  - navigating to "http://localhost:3000/flows", waiting until "domcontentloaded"
##[error]Process completed with exit code 1.
```

</details>

### Deploy Storybook to GitHub Pages (`.github/workflows/deploy-storybook.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/49638610260 — dark (conclusion: `failure`), 2026-12-15 20:22 UTC
- Dark since: 2026-12-15 20:22 UTC (first run of the current streak)
- Job / step: `Deploy Storybook` → `Deploy to GitHub Pages`
- Likely cause: Error: Failed to create deployment (status: 400) with build version b9ba7fa3c00f41809ed0ba8e012e84b2f302e741. Request ID D401:2EC216:592024:1005E06:6B21A224 Responded with: Missing environment. Ensure your workflow's deployment job has an e

<details><summary>End of the job log</summary>

```
Found 1 artifact(s)
Creating Pages deployment with payload:
{
	"artifact_id": 16925054934,
	"pages_build_version": "b9ba7fa3c00f41809ed0ba8e012e84b2f302e741",
	"oidc_token": "***"
}
##[error]Creating Pages deployment failed
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langflow!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
