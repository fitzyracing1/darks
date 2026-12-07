<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 15966 · **Generated:** 2026-12-07T00:56:25.347Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- security-scan (`.github/workflows/security-scan.yml`): [issue #38522](https://github.com/open-metadata/OpenMetadata/issues/38522) "security-scan fails on ubuntu-latest (Ubuntu 26.04): E: Package 'wkhtmltopdf' has no installation candidate"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 6 workflows dark on main ("monitor-slack-link", "py-cli-e2e-tests-v2", "SonarCloud UI Nightly", +3 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/47722706418 — dark (conclusion: `failure`), 2026-12-07 00:29 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (29582/29880)
Updating files: 100% (29880/29880)
Updating files: 100% (29880/29880), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
419dcdb6bb642f602d6e69424b1017f587098ca6
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### py-cli-e2e-tests-v2 (`.github/workflows/py-cli-e2e-tests-v2.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/47596420999 — dark (conclusion: `failure`), 2026-12-06 02:05 UTC
- Dark since: 2026-12-05 02:05 UTC (first run of the current streak)
- Job / step: `backend / Build backend image` → `Build and pack backend image`
- Likely cause: [ERROR]   mvn <args> -rf :openmetadata-mcp

<details><summary>End of the job log</summary>

```
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/DependencyResolutionException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :openmetadata-mcp
##[error]Process completed with exit code 1.
```

</details>

### SonarCloud UI Nightly (`.github/workflows/ui-sonarcloud-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/47601327453 — dark (conclusion: `failure`), 2026-12-06 03:03 UTC
- Dark since: 2026-12-05 03:03 UTC (first run of the current streak)
- Job / step: `Coverage + Sonar` → `Run Browser Test Coverage`
- Likely cause: Tests  1 failed | 2023 passed | 154 skipped (2178)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 61.7% ( 61157/99117 )
Branches     : 43.16% ( 26481/61346 )
Functions    : 54.44% ( 15816/29052 )
Lines        : 62.01% ( 59895/96584 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

### ci-nightly (`.github/workflows/ci-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/47591632502 — dark (conclusion: `failure`), 2026-12-06 01:09 UTC
- Dark since: 2026-12-06 01:09 UTC (first run of the current streak)
- Job / step: `Build backend image / Build backend image` → `Build and pack backend image`
- Likely cause: [ERROR]   mvn <args> -rf :openmetadata-mcp

<details><summary>End of the job log</summary>

```
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/DependencyResolutionException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :openmetadata-mcp
##[error]Process completed with exit code 1.
```

</details>

### Storybook nightly build (`.github/workflows/storybook-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/47596395015 — dark (conclusion: `failure`), 2026-12-06 02:05 UTC
- Dark since: 2026-12-06 02:05 UTC (first run of the current streak)
- Job / step: `build-and-push` → `Build and push`
- Likely cause: buildx failed with: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132

<details><summary>End of the job log</summary>

```
  32 | >>> RUN YARN_HTTP_TIMEOUT=120000 yarn install --immutable
  33 |
  34 |     # Copy the rest of the source tree.
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132
builder-5a9d24b7-c6ee-4452-a6b0-fe2bfffa31a5/builder-5a9d24b7-c6ee-4452-a6b0-fe2bfffa31a50/r80csgly083u8u1l6c9ep10ui
Build summary disabled
##[error]buildx failed with: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132
```

</details>

### Postgresql PR Playwright E2E Tests (`.github/workflows/playwright-postgresql-e2e.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/47599086011 — dark (conclusion: `failure`), 2026-12-06 02:36 UTC
- Dark since: 2026-12-06 02:36 UTC (first run of the current streak)
- Job / step: `playwright / playwright-ci (ingestion-01, ingestion-01.json, 1, ingestion, true)` → `Run Playwright tests`
- Likely cause: 1 timed out

<details><summary>End of the job log</summary>

```
    playwright/output/test-results/Flow-ServiceForm-Service-f-e8940-elects-are-working-properly-Ingestion-retry1/trace.zip
    Usage:
        npx playwright show-trace playwright/output/test-results/Flow-ServiceForm-Service-f-e8940-elects-are-working-properly-Ingestion-retry1/trace.zip
    ────────────────────────────────────────────────────────────────────────────────────────────────
  1 failed
    [Ingestion] › playwright/e2e/Flow/ServiceForm.spec.ts:94:7 › Service form functionality › Superset › Verify form selects are working properly @ingestion
  49 passed (19.9m)
##[error]1 timed out
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
