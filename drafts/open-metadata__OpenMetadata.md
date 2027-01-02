<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16229 · **Generated:** 2027-01-02T06:40:42.435Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("UI Bundle Budget Nightly", "ci-nightly")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### UI Bundle Budget Nightly (`.github/workflows/ui-bundle-budget-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/53235371110 — dark (conclusion: `failure`), 2027-01-02 02:23 UTC
- Dark since: 2026-12-30 02:24 UTC (first run of the current streak)
- Job / step: `Bundle budget` → `Check bundle budgets`
- Likely cause: Error: Bundle budget exceeded: src/pages/ContextCenterPage/ContextCenterNewArticlePage/ContextCenterNewArticlePage.tsx statically loads the rich-text editor (tiptap), which only src/pages/ContextCenterPage/ContextCenter…

<details><summary>End of the job log</summary>

```
    at ModuleJobSync.runSync (node:internal/modules/esm/module_job:717:43)
    at node:internal/modules/esm/loader:383:11
    at TracingChannel.traceSync (node:diagnostics_channel:557:14)
    at ModuleLoader.importForEntryPoint (node:internal/modules/esm/loader:372:21)
    at Module.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:184:34)
    at node:internal/main/run_main_module:33:47
Node.js v26.15.1
##[error]Process completed with exit code 1.
```

</details>

### ci-nightly (`.github/workflows/ci-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/53227499261 — dark (conclusion: `failure`), 2027-01-02 01:09 UTC
- Dark since: 2027-01-01 01:10 UTC (first run of the current streak)
- Job / step: `python-cli-e2e / py-cli-e2e-tests (redshift)` → `Run Redshift CLI E2E v2 tests`
- Likely cause: ============ 1 failed, 26 passed, 26 warnings in 614.14s (0:10:14) =============

<details><summary>End of the job log</summary>

```
63.85s call     tests/cli_e2e_v2/redshift/test_***mples.py::test_reingest_replaces_persisted_***mples
61.73s call     tests/cli_e2e_v2/redshift/test_***mples.py::test_persisted_native_***mple_values[original]
=========================== short test summary info ============================
FAILED tests/cli_e2e_v2/redshift/test_profiles.py::test_profiler_sums_bigints_past_int64 - ingestion.tests.cli_e2e_v2.runtime.cli.CliExecutionError: CLI exit=1, success=False, errors=1, warnings=0; expected exit=0, succ…
============ 1 failed, 26 passed, 26 warnings in 614.14s (0:10:14) =============
Combined 34 files, skipped 10
nox > Session cli-e2e aborted: CLI E2E tests exited with code 1 (took 11 minutes).
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
