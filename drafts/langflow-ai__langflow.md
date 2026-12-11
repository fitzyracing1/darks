<!-- dark-draft: langflow-ai/langflow -->
<!-- draft-state: ready -->
# Upstream issue draft: langflow-ai/langflow

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langflow-ai/langflow/issues/new
- **Stars:** 157224 · **Generated:** 2026-12-11T06:53:18.257Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("GP Download Translations", "Nightly Build", "A11y / IBM Equal Access Scans")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### GP Download Translations (`.github/workflows/gp-download.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/48668193182 — dark (conclusion: `failure`), 2026-12-10 23:00 UTC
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

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/48681442744 — dark (conclusion: `failure`), 2026-12-11 00:25 UTC
- Dark since: 2026-12-08 00:21 UTC (first run of the current streak)
- Job / step: `Run Backend Unit Tests / build / Unit Tests - Python 3.11 - Group 3` → `Run unit tests`
- Likely cause: test_knowledge_component_embeds_without_lock_and_rechecks_before_write[duplicate] (src/backend/tests/unit/base/knowledge_bases/test_storage_review_regressions.py:132)

<details><summary>End of the job log</summary>

```
[gw0] [ 44%] PASSED src/backend/tests/unit/components/files_and_knowledge/test_file_component.py::TestFileComponentAsyncLoaderChain::test_s3_text_encoding_override_preserves_accents_and_metadata
src/backend/tests/unit/components/files_and_knowledge/test_file_component_image_processing.py::TestDoclingSubprocessErrors::test_docling_conversion_failure
[gw0] [ 45%] PASSED src/backend/tests/unit/components/files_and_knowledge/test_file_component_image_processing.py::TestDoclingSubprocessErrors::test_docling_conversion_failure
src/backend/tests/unit/components/files_and_knowledge/test_file_component_image_processing.py::TestImageFileTypes::test_image_extensions_are_docling_compatible[tiff]
[gw0] [ 45%] PASSED src/backend/tests/unit/components/files_and_knowledge/test_file_component_image_processing.py::TestImageFileTypes::test_image_extensions_are_docling_compatible[tiff]
src/backend/tests/unit/components/files_and_knowledge/test_file_component_image_processing.py::TestProcessFilesEdgeCases::test_process_files_docling_only_extension_without_advanced_mode
[gw0] [ 45%] PASSED src/backend/tests/unit/components/files_and_knowledge/test_file_component_image_processing.py::TestProcessFilesEdgeCases::test_process_files_docling_only_extension_without_advanced_mode
##[error]test_knowledge_component_embeds_without_lock_and_rechecks_before_write[duplicate]
```

</details>

### A11y / IBM Equal Access Scans (`.github/workflows/a11y-scan.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/48455490756 — dark (conclusion: `failure`), 2026-12-10 02:19 UTC
- Dark since: 2026-12-10 02:19 UTC (first run of the current streak)
- Job / step: `Python route scan (real backend, nightly)` → `Run Python Route Scan`
- Likely cause: No files were found with the provided path: python-route-scan. No artifacts will be uploaded.

<details><summary>End of the job log</summary>

```
    )
    ^
  File "/home/runner/work/_temp/setup-uv-cache/archive-v0/IzfGGAmDylrn58IY/lib/python3.13/site-packages/playwright/_impl/_connection.py", line 563, in wrap_api_call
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
