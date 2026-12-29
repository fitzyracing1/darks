<!-- dark-draft: langflow-ai/langflow -->
<!-- draft-state: ready -->
# Upstream issue draft: langflow-ai/langflow

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langflow-ai/langflow/issues/new
- **Stars:** 157574 · **Generated:** 2026-12-29T06:46:10.302Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("GP Download Translations", "A11y / IBM Equal Access Scans", "Nightly Build", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### GP Download Translations (`.github/workflows/gp-download.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/52404195602 — dark (conclusion: `failure`), 2026-12-28 23:00 UTC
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

### A11y / IBM Equal Access Scans (`.github/workflows/a11y-scan.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/52432363891 — dark (conclusion: `failure`), 2026-12-29 02:21 UTC
- Dark since: 2026-12-26 02:12 UTC (first run of the current streak)
- Job / step: `Playwright scan runner (shard 1)` → `Run IBM Equal Access Scans`
- Likely cause: [chromium] › tests/a11y/auth-pages.a11y.spec.ts:241:11 › auth page accessibility › scans auth-admin-login-error-toast (dark) @release @workspace

<details><summary>End of the job log</summary>

```
    [chromium] › tests/a11y/auth-pages.a11y.spec.ts:241:11 › auth page accessibility › scans auth-admin-login-empty (light) @release @workspace
    [chromium] › tests/a11y/auth-pages.a11y.spec.ts:241:11 › auth page accessibility › scans auth-login-empty (dark) @release @workspace
    [chromium] › tests/a11y/auth-pages.a11y.spec.ts:241:11 › auth page accessibility › scans auth-signup-empty (dark) @release @workspace
    [chromium] › tests/a11y/auth-pages.a11y.spec.ts:241:11 › auth page accessibility › scans auth-signup-mismatch (dark) @release @workspace
    [chromium] › tests/a11y/auth-pages.a11y.spec.ts:241:11 › auth page accessibility › scans auth-admin-login-empty (dark) @release @workspace
    [chromium] › tests/a11y/auth-pages.a11y.spec.ts:241:11 › auth page accessibility › scans auth-admin-login-error-toast (dark) @release @workspace
  20 passed (15.8m)
##[error]Process completed with exit code 1.
```

</details>

### Nightly Build (`.github/workflows/nightly_build.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/52416510027 — dark (conclusion: `failure`), 2026-12-29 00:24 UTC
- Dark since: 2026-12-28 00:21 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### Store pytest durations (`.github/workflows/store_pytest_durations.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/52242192118 — dark (conclusion: `failure`), 2026-12-28 06:46 UTC
- Dark since: 2026-12-28 06:46 UTC (first run of the current streak)
- Job / step: `measure (release-1.15.0) / Unit Tests - Python 3.14 - Group 10` → `Run unit tests`
- Likely cause: test_cancel_in_flight_job (src/backend/tests/unit/services/background_execution/test_executor.py:63)

<details><summary>End of the job log</summary>

```
[gw1] [ 58%] PASSED src/backend/tests/unit/services/authorization/test_visibility_scope_prefilter.py::test_scope_predicate_unions_owner_explicit_workspace_and_project_grants
src/backend/tests/unit/services/authorization/test_visibility_scope_prefilter.py::test_excluded_resource_ids_wins_over_global_wildcard_but_not_ownership
[gw1] [ 58%] PASSED src/backend/tests/unit/services/authorization/test_visibility_scope_prefilter.py::test_excluded_resource_ids_wins_over_global_wildcard_but_not_ownership
src/backend/tests/unit/services/authorization/test_visibility_scope_prefilter.py::test_personal_project_exclusion_preserves_additive_grants_and_pagination[global-project]
[gw1] [ 58%] PASSED src/backend/tests/unit/services/authorization/test_visibility_scope_prefilter.py::test_personal_project_exclusion_preserves_additive_grants_and_pagination[global-project]
src/backend/tests/unit/services/authorization/test_visibility_scope_prefilter.py::test_personal_project_exclusion_preserves_additive_grants_and_pagination[workspace-flow]
[gw1] [ 58%] PASSED src/backend/tests/unit/services/authorization/test_visibility_scope_prefilter.py::test_personal_project_exclusion_preserves_additive_grants_and_pagination[workspace-flow]
##[error]test_respects_max_concurrency
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langflow!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
