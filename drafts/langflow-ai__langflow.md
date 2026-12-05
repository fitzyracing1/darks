<!-- dark-draft: langflow-ai/langflow -->
<!-- draft-state: ready -->
# Upstream issue draft: langflow-ai/langflow

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/langflow-ai/langflow/issues/new
- **Stars:** 157107 · **Generated:** 2026-12-05T12:38:43.768Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("GP Download Translations", "Nightly Build", "A11y / IBM Equal Access Scans")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### GP Download Translations (`.github/workflows/gp-download.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/47443169767 — dark (conclusion: `failure`), 2026-12-04 23:00 UTC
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

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/47453833072 — dark (conclusion: `failure`), 2026-12-05 00:22 UTC
- Dark since: 2026-11-18 00:22 UTC (first run of the current streak)
- Job / step: `Run Frontend Tests - Linux / Live provider smoke tests` → `Run live-provider smoke tests`
- Likely cause: 1 failed

<details><summary>End of the job log</summary>

```
Removing the temp database
tempDbPath /home/runner/work/langflow/langflow/src/frontend/temp
Temp database directory does not exist, skipping removal
  1 failed
    [chromium] › tests/live/admin-upgrade-repair.spec.ts:16:5 › distinguishes report imports and explains running-version history @release @database
  2 skipped
  4 passed (4.9m)
##[error]Process completed with exit code 1.
```

</details>

### A11y / IBM Equal Access Scans (`.github/workflows/a11y-scan.yml`)

- Latest run on `main`: https://github.com/langflow-ai/langflow/actions/runs/47466290142 — dark (conclusion: `failure`), 2026-12-05 02:14 UTC
- Dark since: 2026-12-05 02:14 UTC (first run of the current streak)
- Job / step: `Playwright scan runner (shard 1)` → `Run IBM Equal Access Scans`
- Likely cause: [chromium] › tests/a11y/auth-pages.a11y.spec.ts:241:11 › auth page accessibility › scans auth-signup-error-toast (dark) @release @workspace

<details><summary>End of the job log</summary>

```
    [chromium] › tests/a11y/auth-pages.a11y.spec.ts:241:11 › auth page accessibility › scans auth-login-validation (dark) @release @workspace
    [chromium] › tests/a11y/auth-pages.a11y.spec.ts:241:11 › auth page accessibility › scans auth-login-error-toast (dark) @release @workspace
    [chromium] › tests/a11y/auth-pages.a11y.spec.ts:241:11 › auth page accessibility › scans auth-signup-empty (dark) @release @workspace
    [chromium] › tests/a11y/auth-pages.a11y.spec.ts:241:11 › auth page accessibility › scans auth-signup-mobile (dark) @release @workspace
    [chromium] › tests/a11y/auth-pages.a11y.spec.ts:241:11 › auth page accessibility › scans auth-signup-mismatch (dark) @release @workspace
    [chromium] › tests/a11y/auth-pages.a11y.spec.ts:241:11 › auth page accessibility › scans auth-signup-error-toast (dark) @release @workspace
  13 passed (20.9m)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining langflow!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
