<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16023 · **Generated:** 2026-12-12T06:49:45.236Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("monitor-slack-link", "ci-nightly", "Storybook nightly build", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/48940887189 — dark (conclusion: `failure`), 2026-12-12 06:19 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (29814/30115)
Updating files: 100% (30115/30115)
Updating files: 100% (30115/30115), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
a85fd242af94ef23ccde7115752f7bac65f16882
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### ci-nightly (`.github/workflows/ci-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/48911641558 — dark (conclusion: `failure`), 2026-12-12 01:16 UTC
- Dark since: 2026-12-12 01:16 UTC (first run of the current streak)
- Job / step: `python-integration (3.12) / Integration Tests (postgres, shard-2, 3.12)` → `Run integration tests`
- Likely cause: tests/integration/auto_classification/databases/test_model_loading_failure.py . [ 12%]

<details><summary>End of the job log</summary>

```
tests/integration/profiler/test_table_metric_computer_clickhouse.py ...  [ 63%]
tests/integration/profiler/test_table_metric_computer_hive.py ..         [ 64%]
tests/integration/profiler/test_table_metric_computer_mssql.py ....      [ 66%]
tests/integration/profiler/test_table_metric_computer_mysql.py ....      [ 68%]
tests/integration/profiler/test_table_metric_computer_postgres.py ....   [ 70%]
tests/integration/profiler/test_table_metric_computer_timescale.py ....  [ 72%]
tests/integration/sources/database/exasol/test_queries.py
##[error]Process completed with exit code 143.
```

</details>

### Storybook nightly build (`.github/workflows/storybook-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/48917073672 — dark (conclusion: `failure`), 2026-12-12 02:06 UTC
- Dark since: 2026-12-12 02:06 UTC (first run of the current streak)
- Job / step: `build-and-push` → `Build and push`
- Likely cause: buildx failed with: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132

<details><summary>End of the job log</summary>

```
  34 | >>> RUN YARN_HTTP_TIMEOUT=120000 yarn install --immutable
  35 |
  36 |     # Copy the rest of the source tree.
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132
builder-bf4e019c-8964-4088-b9e2-4331ebeac767/builder-bf4e019c-8964-4088-b9e2-4331ebeac7670/i7z8fgefpfc16nedshwk6hneb
Build summary disabled
##[error]buildx failed with: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132
```

</details>

### UI Bundle Budget Nightly (`.github/workflows/ui-bundle-budget-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/48919448162 — dark (conclusion: `failure`), 2026-12-12 02:29 UTC
- Dark since: 2026-12-12 02:29 UTC (first run of the current streak)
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
