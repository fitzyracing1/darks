<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16070 · **Generated:** 2026-12-17T06:42:03.659Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- security-scan (`.github/workflows/security-scan.yml`): [issue #38522](https://github.com/open-metadata/OpenMetadata/issues/38522) "security-scan fails on ubuntu-latest (Ubuntu 26.04): E: Package 'wkhtmltopdf' has no installation candidate", [issue #40486](https://github.com/open-metadata/OpenMetadata/issues/40486) "security-scan has not run Snyk since 2026-11-05: wkhtmltopdf is gone from ubuntu-latest (Ubuntu 26.04)"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("monitor-slack-link", "UI Browser Tests", "ci-nightly", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49990444259 — dark (conclusion: `failure`), 2026-12-17 06:15 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (30338/30644)
Updating files: 100% (30644/30644)
Updating files: 100% (30644/30644), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
3c3778d2633aec82c56c40b5f5c0d26895ef1fae
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### UI Browser Tests (`.github/workflows/ui-browser-tests.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49988429753 — dark (conclusion: `failure`), 2026-12-17 06:01 UTC
- Dark since: 2026-12-16 18:01 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 5)` → `Fail if tests failed`
- Likely cause: Tests  2 failed | 857 passed | 44 skipped (903)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 57.41% ( 56026/97581 )
Branches     : 38.78% ( 23602/60849 )
Functions    : 48.81% ( 13965/28606 )
Lines        : 57.78% ( 54923/95042 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

### ci-nightly (`.github/workflows/ci-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49948146598 — dark (conclusion: `failure`), 2026-12-17 01:10 UTC
- Dark since: 2026-12-17 01:10 UTC (first run of the current streak)
- Job / step: `it-postgres-opensearch / Integration Test Lane (postgres-opensearch, rdf)` → `Run Integration Tests (postgres-opensearch)`
- Likely cause: {"head":{"vars":["p","o"]},"results":{"bindings":[{"p":{"type":"uri","value":"urn:agent-sparql-it:d25f892ba0:label"},"o":{"type":"literal","value":"orders","xml:lang":"en"}},{"p":{"type":"uri","value":"urn:agent-sparql-it:d25f892ba0:count"} (openmetadata-integration-tests/src/test/java/org/openmetadata/it/tests/AgentSparqlResourceIT.java:494)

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

### py-cli-e2e-tests-v1 (`.github/workflows/py-cli-e2e-tests-v1.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49957525162 — dark (conclusion: `failure`), 2026-12-17 02:14 UTC
- Dark since: 2026-12-17 02:14 UTC (first run of the current streak)
- Job / step: `py-cli-e2e-tests-v1 / py-cli-e2e-tests (powerbi)` → `Run connector E2E`
- Likely cause: ======== 2 failed, 1 passed, 1 skipped, 8 warnings in 128.18s (0:02:08) ========

<details><summary>End of the job log</summary>

```
1.13s setup    tests/cli_e2e/test_cli_powerbi.py::PowerBICliTest::test_not_including
(8 durations < 0.005s hidden.  Use -vv to show these durations.)
=========================== short test summary info ============================
FAILED tests/cli_e2e/test_cli_powerbi.py::PowerBICliTest::test_vanilla_ingestion - AssertionError: False is not true
FAILED tests/cli_e2e/test_cli_powerbi.py::PowerBICliTest::test_filter_mix - AssertionError: False is not true
======== 2 failed, 1 passed, 1 skipped, 8 warnings in 128.18s (0:02:08) ========
nox > Session cli-e2e aborted: CLI E2E tests exited with code 1 (took 2 minutes).
##[error]Process completed with exit code 1.
```

</details>

### Postgresql PR Playwright E2E Tests (`.github/workflows/playwright-postgresql-e2e.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49960493957 — dark (conclusion: `failure`), 2026-12-17 02:35 UTC
- Dark since: 2026-12-17 02:35 UTC (first run of the current streak)
- Job / step: `playwright / playwright-ci (chromium-03, chromium-03.json, 3, chromium, false)` → `Run Playwright tests`
- Likely cause: 1 failed

<details><summary>End of the job log</summary>

```
    playwright/output/test-results/Pages-Lineage-LineageLarge-21e5b-e-it-processes-52-550-edges-Basic-retry1/trace.zip
    Usage:
        npx playwright show-trace playwright/output/test-results/Pages-Lineage-LineageLarge-21e5b-e-it-processes-52-550-edges-Basic-retry1/trace.zip
    ────────────────────────────────────────────────────────────────────────────────────────────────
  1 failed
    [Basic] › playwright/e2e/Pages/Lineage/LineageLargeResponse.spec.ts:142:7 › Lineage tab with a very large lineage response › keeps the page responsive while it processes 52,550 edges @basic @migrated-browser
  234 passed (18.8m)
##[error]1 failed
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
