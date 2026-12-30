<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16210 · **Generated:** 2026-12-30T06:43:41.127Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("ci-nightly", "Storybook nightly build", "UI Bundle Budget Nightly", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### ci-nightly (`.github/workflows/ci-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/52652202851 — dark (conclusion: `failure`), 2026-12-30 01:10 UTC
- Dark since: 2026-12-30 01:10 UTC (first run of the current streak)
- Job / step: `it-mysql-elasticsearch / Integration Test Lane (mysql-elasticsearch, parallel-6)` → `Run Integration Tests (mysql-elasticsearch)`
- Likely cause: An exception with message [Flowable runtime task for workflow-managed task 'd018f55a-f803-47b7-a51a-29b0fd418bf5' is unavailable; retry the resolution] was thrown while processing request. (openmetadata-integration-tests/src/test/java/org/openmetadata/it/tests/ApprovalTaskPreviewIT.java:783)

<details><summary>End of the job log</summary>

```
[ERROR] -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
##[error]Process completed with exit code 1.
```

</details>

### Storybook nightly build (`.github/workflows/storybook-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/52659747870 — dark (conclusion: `failure`), 2026-12-30 02:04 UTC
- Dark since: 2026-12-30 02:04 UTC (first run of the current streak)
- Job / step: `build-and-push` → `Build and push`
- Likely cause: buildx failed with: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132

<details><summary>End of the job log</summary>

```
  34 | >>> RUN YARN_HTTP_TIMEOUT=120000 yarn install --immutable
  35 |
  36 |     # Copy the rest of the source tree.
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132
builder-cda9a1c7-5c8c-43b1-a806-926bf14dd4c8/builder-cda9a1c7-5c8c-43b1-a806-926bf14dd4c80/ze9mxpcqannssk5g1f6pkcw3l
Build summary disabled
##[error]buildx failed with: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132
```

</details>

### UI Bundle Budget Nightly (`.github/workflows/ui-bundle-budget-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/52662520285 — dark (conclusion: `failure`), 2026-12-30 02:24 UTC
- Dark since: 2026-12-30 02:24 UTC (first run of the current streak)
- Job / step: `Bundle budget` → `Check bundle budgets`
- Likely cause: Error: Bundle budget exceeded: ELKLayout.worker-Cs_BgxMQ.js is 1937507 bytes (maximum 1835008);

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

### UI Browser Tests (`.github/workflows/ui-browser-tests.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/52691287806 — dark (conclusion: `failure`), 2026-12-30 06:01 UTC
- Dark since: 2026-12-30 06:01 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 5)` → `Fail if tests failed`
- Likely cause: Tests  1 failed | 851 passed | 29 skipped (881)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 53.79% ( 62775/116685 )
Branches     : 36.51% ( 27093/74197 )
Functions    : 45.41% ( 15510/34151 )
Lines        : 54.12% ( 61439/113508 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
