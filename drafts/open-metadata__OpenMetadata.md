<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16033 · **Generated:** 2026-12-15T06:52:27.288Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("monitor-slack-link", "py-cli-e2e-tests-v1", "UI Bundle Budget Nightly")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49478505120 — dark (conclusion: `failure`), 2026-12-15 06:21 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (30166/30470)
Updating files: 100% (30470/30470)
Updating files: 100% (30470/30470), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
7c7f57911771795c2ddb3dc813bf84e170d8f537
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### py-cli-e2e-tests-v1 (`.github/workflows/py-cli-e2e-tests-v1.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49445569400 — dark (conclusion: `failure`), 2026-12-15 02:18 UTC
- Dark since: 2026-12-15 02:18 UTC (first run of the current streak)
- Job / step: `py-cli-e2e-tests-v1 / py-cli-e2e-tests (quicksight)` → `Run connector E2E`
- Likely cause: ======================== 7 warnings, 4 errors in 3.29s =========================

<details><summary>End of the job log</summary>

```
=========================== short test summary info ============================
ERROR tests/cli_e2e/test_cli_quicksight.py::QuicksightCliTest::test_not_including - metadata.ingestion.connections.test_connections.SourceConnectionException: Failed to run the test connection step: GetDashboards
ERROR tests/cli_e2e/test_cli_quicksight.py::QuicksightCliTest::test_vanilla_ingestion - metadata.ingestion.connections.test_connections.SourceConnectionException: Failed to run the test connection step: GetDashboards
ERROR tests/cli_e2e/test_cli_quicksight.py::QuicksightCliTest::test_filter_mix - metadata.ingestion.connections.test_connections.SourceConnectionException: Failed to run the test connection step: GetDashboards
ERROR tests/cli_e2e/test_cli_quicksight.py::QuicksightCliTest::test_lineage - metadata.ingestion.connections.test_connections.SourceConnectionException: Failed to run the test connection step: GetDashboards
======================== 7 warnings, 4 errors in 3.29s =========================
nox > Session cli-e2e aborted: CLI E2E tests exited with code 1 (took 16 seconds).
##[error]Process completed with exit code 1.
```

</details>

### UI Bundle Budget Nightly (`.github/workflows/ui-bundle-budget-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49447282336 — dark (conclusion: `failure`), 2026-12-15 02:30 UTC
- Dark since: 2026-12-15 02:30 UTC (first run of the current streak)
- Job / step: `Bundle budget` → `Check bundle budgets`
- Likely cause: Error: Bundle budget exceeded: src/components/discovery/personal-space/PersonaFullscreenPortal/PersonaFullscreenPortal.tsx statically loads the query builder (@react-awesome-query-builder), which only src/pages/Configur…

<details><summary>End of the job log</summary>

```
    at ModuleJobSync.runSync (node:internal/modules/esm/module_job:717:43)
    at node:internal/modules/esm/loader:383:11
    at TracingChannel.traceSync (node:diagnostics_channel:557:14)
    at ModuleLoader.importForEntryPoint (node:internal/modules/esm/loader:372:21)
    at Module.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:184:34)
    at node:internal/main/run_main_module:33:47
Node.js v26.15.0
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
