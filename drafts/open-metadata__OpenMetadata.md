<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16181 · **Generated:** 2026-12-27T12:38:10.107Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("UI Browser Tests", "security-scan", "ci-nightly", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### UI Browser Tests (`.github/workflows/ui-browser-tests.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/52105423389 — dark (conclusion: `failure`), 2026-12-27 12:01 UTC
- Dark since: 2026-12-27 00:03 UTC (first run of the current streak)
- Job / step: `browser tests + coverage (shard 5)` → `Fail if tests failed`
- Likely cause: Tests  1 failed | 850 passed | 29 skipped (880)

<details><summary>End of the job log</summary>

```
 % Coverage report from istanbul
=============================== Coverage summary ===============================
Statements   : 53.68% ( 62568/116546 )
Branches     : 36.37% ( 26756/73547 )
Functions    : 45.38% ( 15383/33897 )
Lines        : 54.01% ( 61270/113431 )
================================================================================
##[error]Process completed with exit code 1.
```

</details>

### security-scan (`.github/workflows/security-scan.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/52030990512 — dark (conclusion: `failure`), 2026-12-27 00:23 UTC
- Dark since: 2026-12-27 00:23 UTC (first run of the current streak)
- Job / step: `security-scan` → `Fail on high/critical Snyk findings`
- Likely cause: Snyk found 26 high/critical vulnerabilities (see Job Summary)

<details><summary>End of the job log</summary>

```
#26 unpacking to docker.io/library/openmetadata-server:scan
#26 unpacking to docker.io/library/openmetadata-server:scan 2.7s done
#26 DONE 16.7s
snyk container test openmetadata-server:scan --file=docker/development/Dockerfile --severity-threshold=high --json > security-report/server-docker-scan.json | true;
snyk test --all-projects --severity-threshold=high --json > security-report/server-dep-scan.json | true;
snyk code test --all-projects --severity-threshold=high --json > security-report/server-code-scan.json | true;
snyk test --file=openmetadata-ui/src/main/resources/ui/yarn.lock --severity-threshold=high --json > security-report/ui-dep-scan.json | true;
##[error]Snyk found 26 high/critical vulnerabilities (see Job Summary)
```

</details>

### ci-nightly (`.github/workflows/ci-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/52036069717 — dark (conclusion: `failure`), 2026-12-27 01:09 UTC
- Dark since: 2026-12-27 01:09 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### UI Bundle Budget Nightly (`.github/workflows/ui-bundle-budget-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/52043978524 — dark (conclusion: `failure`), 2026-12-27 02:23 UTC
- Dark since: 2026-12-27 02:23 UTC (first run of the current streak)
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

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
