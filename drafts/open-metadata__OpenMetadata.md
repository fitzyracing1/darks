<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 15960 · **Generated:** 2026-12-05T12:38:43.768Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- security-scan (`.github/workflows/security-scan.yml`): [issue #38522](https://github.com/open-metadata/OpenMetadata/issues/38522) "security-scan fails on ubuntu-latest (Ubuntu 26.04): E: Package 'wkhtmltopdf' has no installation candidate"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("monitor-slack-link", "ci-nightly", "py-cli-e2e-tests-v2", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/47518459479 — dark (conclusion: `failure`), 2026-12-05 12:13 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (28659/28948)
Updating files: 100% (28948/28948)
Updating files: 100% (28948/28948), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
156ea637e7aa75cc75d3b7b087ce73c114f00bd1
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### ci-nightly (`.github/workflows/ci-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/47459658460 — dark (conclusion: `failure`), 2026-12-05 01:11 UTC
- Dark since: 2026-12-05 01:11 UTC (first run of the current streak)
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

### py-cli-e2e-tests-v2 (`.github/workflows/py-cli-e2e-tests-v2.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/47465418784 — dark (conclusion: `failure`), 2026-12-05 02:05 UTC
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

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/47471050359 — dark (conclusion: `failure`), 2026-12-05 03:03 UTC
- Dark since: 2026-12-05 03:03 UTC (first run of the current streak)
- Job / step: `Coverage + Sonar` → `Run Browser Test Coverage`
- Likely cause: AssertionError: API calls without an MSW handler: expected [ 'GET /api/v1/audit/logs' ] to deeply equal [] (openmetadata-ui/src/main/resources/ui/src/test/browser/setup.ts:99)

<details><summary>End of the job log</summary>

```
    100|   }
    101| });
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[2/2]⎯
 Test Files  2 failed | 274 passed (276)
      Tests  2 failed | 2022 passed | 154 skipped (2178)
   Start at  03:24:06
   Duration  4104.47s (transform 0ms, setup 44.82s, import 114.97s, tests 9694.65s, environment 0ms)
##[error]AssertionError: API calls without an MSW handler: expected [ 'GET /api/v1/audit/logs' ] to deeply equal []
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
