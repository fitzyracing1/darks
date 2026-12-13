<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16024 · **Generated:** 2026-12-13T06:48:57.839Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- security-scan (`.github/workflows/security-scan.yml`): [issue #38522](https://github.com/open-metadata/OpenMetadata/issues/38522) "security-scan fails on ubuntu-latest (Ubuntu 26.04): E: Package 'wkhtmltopdf' has no installation candidate"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 6 workflows dark on main ("monitor-slack-link", "ci-nightly", "Storybook nightly build", +3 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49076000090 — dark (conclusion: `failure`), 2026-12-13 06:18 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (29892/30193)
Updating files: 100% (30193/30193)
Updating files: 100% (30193/30193), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
7a754be8082168320b709117f742d5409884c8fb
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### ci-nightly (`.github/workflows/ci-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49050274094 — dark (conclusion: `failure`), 2026-12-13 01:17 UTC
- Dark since: 2026-12-13 01:17 UTC (first run of the current streak)
- Job / step: `it-mysql-elasticsearch / Integration Test Lane (mysql-elasticsearch, global-state)` → `Run Integration Tests (mysql-elasticsearch)`
- Likely cause: Condition with lambda expression in org.openmetadata.it.tests.NativeOntologyEveryPackInstallIT was not fulfilled within 20 minutes. (openmetadata-integration-tests/src/test/java/org/openmetadata/it/tests/NativeOntologyEveryPackInstallIT.java:116)

<details><summary>End of the job log</summary>

```
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-failsafe-plugin:3.6.1:verify (verify) on project openmetadata-integration-tests: There was a timeout in the fork -> [Help 1]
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

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49054558954 — dark (conclusion: `failure`), 2026-12-13 02:06 UTC
- Dark since: 2026-12-13 02:06 UTC (first run of the current streak)
- Job / step: `build-and-push` → `Build and push`
- Likely cause: buildx failed with: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132

<details><summary>End of the job log</summary>

```
  34 | >>> RUN YARN_HTTP_TIMEOUT=120000 yarn install --immutable
  35 |
  36 |     # Copy the rest of the source tree.
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132
builder-97a4c6b1-921d-4c98-959b-b9e2670139f0/builder-97a4c6b1-921d-4c98-959b-b9e2670139f00/o8t7r6w8ad21rtv3qhi5wyvv5
Build summary disabled
##[error]buildx failed with: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132
```

</details>

### UI Bundle Budget Nightly (`.github/workflows/ui-bundle-budget-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49056672712 — dark (conclusion: `failure`), 2026-12-13 02:30 UTC
- Dark since: 2026-12-13 02:30 UTC (first run of the current streak)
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

### Postgresql PR Playwright E2E Tests (`.github/workflows/playwright-postgresql-e2e.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49058111336 — dark (conclusion: `failure`), 2026-12-13 02:46 UTC
- Dark since: 2026-12-13 02:46 UTC (first run of the current streak)
- Job / step: `playwright / playwright-ci (chromium-02, chromium-02.json, 3, chromium, false)` → `Run Playwright tests`
- Likely cause: 1 failed

<details><summary>End of the job log</summary>

```
    Usage:
        npx playwright show-trace playwright/output/test-results/Pages-GlossaryWithoutPrope-2280f-gs-writes-no-property-field-chromium-retry1/trace.zip
    ────────────────────────────────────────────────────────────────────────────────────────────────
  1 failed
    [chromium] › playwright/e2e/Pages/GlossaryWithoutProperties.spec.ts:283:3 › Glossary without properties behaves as before › editing the description, the owners and the tags writes no property field
  9 did not run
  174 passed (13.7m)
##[error]1 failed
```

</details>

### UI Browser Tests (`.github/workflows/ui-browser-tests.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/49074607765 — dark (conclusion: `failure`), 2026-12-13 06:02 UTC
- Dark since: 2026-12-13 06:02 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 5)` → `Fail if tests failed`
- Likely cause: Tests  1 failed | 694 passed | 44 skipped (739)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 53.99% ( 48753/90296 )
Branches     : 34.94% ( 19853/56810 )
Functions    : 44.77% ( 11777/26304 )
Lines        : 54.37% ( 47848/88000 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
