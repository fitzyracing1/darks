<!-- dark-draft: langflow-ai/langflow -->
<!-- draft-state: ready -->
# Upstream issue draft: langflow-ai/langflow

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langflow-ai/langflow/issues/new
- **Stars:** 157535 · **Generated:** 2026-12-27T00:52:20.466Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("GP Download Translations", "Nightly Build", "A11y / IBM Equal Access Scans")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### GP Download Translations (`.github/workflows/gp-download.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/52021802355 — dark (conclusion: `failure`), 2026-12-26 23:00 UTC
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

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/51869887677 — dark (conclusion: `failure`), 2026-12-26 00:19 UTC
- Dark since: 2026-12-25 00:19 UTC (first run of the current streak)
- Job / step: `Run Backend Unit Tests (Python 3.15) / unit-tests / Experimental / Unit Tests - Python 3.15 - Group 4` → `Run unit tests`
- Likely cause: TestSplitTextComponent.test_component_versions[1.1.0] (src/backend/tests/base.py:252)

<details><summary>End of the job log</summary>

```
[gw1] [ 38%] PASSED src/backend/tests/unit/components/data_source/test_table_loader_component.py::TestTableSchemaDemoComponent::test_load_table_data_empty
src/backend/tests/unit/components/data_source/test_table_schema_demo_component.py::TestTableSchemaDemoIntegration::test_column_schema_with_load_from_db_false
[gw1] [ 38%] PASSED src/backend/tests/unit/components/data_source/test_table_schema_demo_component.py::TestTableSchemaDemoIntegration::test_column_schema_with_load_from_db_false
[gw0] [ 38%] PASSED src/backend/tests/unit/api/v2/test_workflow_facade.py::TestStatusDurableResultError::test_completed_background_run_status_returns_completed
src/backend/tests/unit/api/v2/test_workflow_facade.py::TestIdempotentSubmit::test_repeated_idempotency_key_returns_same_job
src/backend/tests/unit/components/data_source/test_table_schema_demo_component.py::TestTableSchemaDemoIntegration::test_table_component_schema_serialization
[gw1] [ 38%] PASSED src/backend/tests/unit/components/data_source/test_table_schema_demo_component.py::TestTableSchemaDemoIntegration::test_table_component_schema_serialization
##[error]TestURLComponent.test_component_versions[1.1.1]
```

</details>

### A11y / IBM Equal Access Scans (`.github/workflows/a11y-scan.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/51882283578 — dark (conclusion: `failure`), 2026-12-26 02:12 UTC
- Dark since: 2026-12-26 02:12 UTC (first run of the current streak)
- Job / step: `Python route scan (real backend, nightly)` → `Run Python Route Scan`
- Likely cause: No files were found with the provided path: python-route-scan. No artifacts will be uploaded.

<details><summary>End of the job log</summary>

```
    )
    ^
  File "/home/runner/work/_temp/setup-uv-cache/archive-v0/oMhmYj4VNTWCHrBj/lib/python3.13/site-packages/playwright/_impl/_connection.py", line 563, in wrap_api_call
    raise rewrite_error(error, f"{parsed_st['apiName']}: {error}") from None
playwright._impl._errors.TimeoutError: Page.goto: Timeout 45000ms exceeded.
Call log:
  - navigating to "http://localhost:3000/flows", waiting until "domcontentloaded"
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langflow!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
