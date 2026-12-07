<!-- dark-draft: langflow-ai/langflow -->
<!-- draft-state: ready -->
# Upstream issue draft: langflow-ai/langflow

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langflow-ai/langflow/issues/new
- **Stars:** 157143 · **Generated:** 2026-12-07T18:41:48.851Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("GP Download Translations", "Nightly Build", "Store pytest durations")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### GP Download Translations (`.github/workflows/gp-download.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/47713552385 — dark (conclusion: `failure`), 2026-12-06 23:00 UTC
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

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/47722064373 — dark (conclusion: `failure`), 2026-12-07 00:23 UTC
- Dark since: 2026-11-18 00:22 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Store pytest durations (`.github/workflows/store_pytest_durations.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/47766801609 — dark (conclusion: `failure`), 2026-12-07 06:49 UTC
- Dark since: 2026-12-07 06:49 UTC (first run of the current streak)
- Job / step: `measure (release-1.14.0) / Unit Tests - Python 3.14 - Group 3` → `Run unit tests`
- Likely cause: test_registered_listener_adapter_baselines_delivers_dedupes_and_pauses (src/backend/tests/unit/services/triggers/test_confluence_lifecycle.py:364)

<details><summary>End of the job log</summary>

```
[gw0] [ 80%] PASSED src/backend/tests/unit/services/warm_registry/test_warm_registry_reconcile.py::test_enabled_lifespan_warms_and_cancels_loop
src/backend/tests/unit/test_api_key_source.py::TestCheckKeyFromEnv::test_unicode_in_key
[gw0] [ 80%] PASSED src/backend/tests/unit/test_api_key_source.py::TestCheckKeyFromEnv::test_unicode_in_key
src/backend/tests/unit/test_async_helpers.py::TestRunUntilComplete::test_run_until_complete_nested_async_operations
[gw0] [ 80%] PASSED src/backend/tests/unit/test_async_helpers.py::TestRunUntilComplete::test_run_until_complete_nested_async_operations
src/backend/tests/unit/test_auth_jwt_algorithms.py::TestAuthSettingsAlgorithms::test_rs256_generates_rsa_key_pair
[gw0] [ 80%] PASSED src/backend/tests/unit/test_auth_jwt_algorithms.py::TestAuthSettingsAlgorithms::test_rs256_generates_rsa_key_pair
##[error]test_registered_listener_adapter_baselines_delivers_dedupes_and_pauses
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langflow!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
