<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16122 · **Generated:** 2026-12-20T06:40:22.542Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("monitor-slack-link", "ci-nightly", "Storybook nightly build", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/50590002814 — dark (conclusion: `failure`), 2026-12-20 06:14 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (30595/30904)
Updating files: 100% (30904/30904)
Updating files: 100% (30904/30904), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
503fb3133b545e3ad83e20cd323e7f1f84fb2cee
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### ci-nightly (`.github/workflows/ci-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/50563346772 — dark (conclusion: `failure`), 2026-12-20 01:09 UTC
- Dark since: 2026-12-20 01:09 UTC (first run of the current streak)
- Job / step: `it-mysql-elasticsearch / Integration Test Lane (mysql-elasticsearch, parallel-4)` → `Run Integration Tests (mysql-elasticsearch)`
- Likely cause: release read of 3 classes 62 ==> expected: <true> but was: <false> (openmetadata-integration-tests/src/test/java/org/openmetadata/it/tests/OntologyTableMappingsIT.java:673)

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

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/50568298088 — dark (conclusion: `failure`), 2026-12-20 02:04 UTC
- Dark since: 2026-12-20 02:04 UTC (first run of the current streak)
- Job / step: `build-and-push` → `Build and push`
- Likely cause: buildx failed with: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132

<details><summary>End of the job log</summary>

```
  34 | >>> RUN YARN_HTTP_TIMEOUT=120000 yarn install --immutable
  35 |
  36 |     # Copy the rest of the source tree.
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132
builder-528580e1-e9a9-4892-a3d4-1e4ab43ebb09/builder-528580e1-e9a9-4892-a3d4-1e4ab43ebb090/259sbz71t6wh9y47me3mz6cn3
Build summary disabled
##[error]buildx failed with: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132
```

</details>

### py-cli-e2e-tests-v1 (`.github/workflows/py-cli-e2e-tests-v1.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/50569078613 — dark (conclusion: `failure`), 2026-12-20 02:12 UTC
- Dark since: 2026-12-20 02:12 UTC (first run of the current streak)
- Job / step: `py-cli-e2e-tests-v1 / py-cli-e2e-tests (oracle)` → `Run connector E2E`
- Likely cause: ======= 1 failed, 11 passed, 1 skipped, 7 warnings in 271.77s (0:04:31) ========

<details><summary>End of the job log</summary>

```
7.25s setup    tests/cli_e2e/test_cli_oracle.py::OracleCliTest::test_vanilla_ingestion
0.02s teardown tests/cli_e2e/test_cli_oracle.py::OracleCliTest::test_data_quality
(9 durations < 0.005s hidden.  Use -vv to show these durations.)
=========================== short test summary info ============================
FAILED tests/cli_e2e/test_cli_oracle.py::OracleCliTest::test_vanilla_ingestion - AssertionError: 1 != 0
======= 1 failed, 11 passed, 1 skipped, 7 warnings in 271.77s (0:04:31) ========
nox > Session cli-e2e aborted: CLI E2E tests exited with code 1 (took 5 minutes).
##[error]Process completed with exit code 1.
```

</details>

### UI Coverage Trend (`.github/workflows/ui-coverage-trend.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/50579177511 — dark (conclusion: `failure`), 2026-12-20 04:08 UTC
- Dark since: 2026-12-20 04:08 UTC (first run of the current streak)
- Job / step: `UI coverage trend` → `Fail if Jest failed`
- Likely cause: Jest failed on main; the coverage above includes the failing run.

<details><summary>End of the job log</summary>

```
      164 |             interpolationTokens(englishValue)
      165 |           );
      at toBe (src/utils/MetricEntityUtils/MetricTranslations.test.ts:162:38)
Test Suites: 1 failed, 2348 passed, 2349 total
Tests:       1 failed, 73354 passed, 73355 total
Snapshots:   0 total
Time:        1104.52 s
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
