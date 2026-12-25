<!-- dark-draft: langflow-ai/langflow -->
<!-- draft-state: ready -->
# Upstream issue draft: langflow-ai/langflow

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langflow-ai/langflow/issues/new
- **Stars:** 157496 · **Generated:** 2026-12-25T18:36:20.961Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("GP Download Translations", "Nightly Build")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### GP Download Translations (`.github/workflows/gp-download.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/51682685696 — dark (conclusion: `failure`), 2026-12-24 23:00 UTC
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

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/51692951272 — dark (conclusion: `failure`), 2026-12-25 00:19 UTC
- Dark since: 2026-12-25 00:19 UTC (first run of the current streak)
- Job / step: `Run Backend Unit Tests / build / Unit Tests - Python 3.11 - Group 2` → `Run unit tests`
- Likely cause: test_cancelled_callers_join_the_active_flush (src/backend/tests/unit/services/jobs/test_jobs_event_batching.py:228)

<details><summary>End of the job log</summary>

```
[gw0] [ 69%] PASSED src/backend/tests/unit/services/data_subjects/test_retained_legacy_copies_erase.py::test_should_tell_an_owners_legacy_directory_from_internal_storage[SQLite/00000000-0000-0000-0000-000000000001-False]
src/backend/tests/unit/services/data_subjects/test_upgrade_backup_erase.py::test_should_report_no_backup_without_local_knowledge_storage
[gw0] [ 69%] PASSED src/backend/tests/unit/services/data_subjects/test_upgrade_backup_erase.py::test_should_report_no_backup_without_local_knowledge_storage
src/backend/tests/unit/services/data_subjects/test_upgrade_reports.py::test_ambiguous_reused_owner_name_holds_account_erasure_for_manual_review[missing-owner-id]
[gw0] [ 69%] PASSED src/backend/tests/unit/services/data_subjects/test_upgrade_reports.py::test_ambiguous_reused_owner_name_holds_account_erasure_for_manual_review[missing-owner-id]
src/backend/tests/unit/services/data_subjects/test_upgrade_reports.py::test_erasing_maintenance_setter_preserves_the_active_freeze
[gw0] [ 69%] PASSED src/backend/tests/unit/services/data_subjects/test_upgrade_reports.py::test_erasing_maintenance_setter_preserves_the_active_freeze
##[error]test_cancelled_callers_join_the_active_flush
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langflow!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
