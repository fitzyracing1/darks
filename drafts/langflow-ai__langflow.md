<!-- dark-draft: langflow-ai/langflow -->
<!-- draft-state: ready -->
# Upstream issue draft: langflow-ai/langflow

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langflow-ai/langflow/issues/new
- **Stars:** 157231 · **Generated:** 2026-12-12T06:49:45.236Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("GP Download Translations", "Nightly Build")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### GP Download Translations (`.github/workflows/gp-download.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/48894194879 — dark (conclusion: `failure`), 2026-12-11 23:01 UTC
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

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/48905598391 — dark (conclusion: `failure`), 2026-12-12 00:25 UTC
- Dark since: 2026-12-08 00:21 UTC (first run of the current streak)
- Job / step: `Run Backend Unit Tests / build / Unit Tests - Python 3.11 - Group 4` → `Run unit tests`
- Likely cause: test_standalone_lfx_bundles_extra_requires_patched_legacy_metadata (src/backend/tests/unit/test_security_dependency_floors.py:388)

<details><summary>End of the job log</summary>

```
[gw1] [ 93%] PASSED src/backend/tests/unit/test_redis_job_queue_service.py::test_task_service_launch_does_not_trigger_polling_watchdog
src/backend/tests/unit/test_security_cors.py::TestCORSConfiguration::test_default_cors_settings_secure_future
[gw1] [ 93%] SKIPPED src/backend/tests/unit/test_security_cors.py::TestCORSConfiguration::test_default_cors_settings_secure_future
src/backend/tests/unit/test_security_cors.py::TestCORSConfiguration::test_cors_origins_contain_wildcard[origins6-False]
[gw1] [ 93%] PASSED src/backend/tests/unit/test_security_cors.py::TestCORSConfiguration::test_cors_origins_contain_wildcard[origins6-False]
src/backend/tests/unit/test_security_cors.py::TestRefreshTokenSecurity::test_refresh_cookie_defaults_support_same_site_http
[gw1] [ 93%] PASSED src/backend/tests/unit/test_security_cors.py::TestRefreshTokenSecurity::test_refresh_cookie_defaults_support_same_site_http
##[error]test_standalone_lfx_bundles_extra_requires_patched_legacy_metadata
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langflow!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
