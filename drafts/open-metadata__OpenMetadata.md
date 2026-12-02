<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 15937 · **Generated:** 2026-12-02T06:59:43.589Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("monitor-slack-link", "ci-nightly", "Storybook nightly build", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/46824264426 — dark (conclusion: `failure`), 2026-12-02 06:23 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (28217/28502)
Updating files: 100% (28502/28502)
Updating files: 100% (28502/28502), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
653ad71135f731cd540ad6c853a41cd1d9869a41
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### ci-nightly (`.github/workflows/ci-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/46786795034 — dark (conclusion: `failure`), 2026-12-02 01:23 UTC
- Dark since: 2026-12-02 01:23 UTC (first run of the current streak)
- Job / step: `Maven SonarCloud CI` → `Publish Java Sonar analysis`
- Likely cause: [ERROR]   mvn <args> -rf :openmetadata-integration-tests

<details><summary>End of the job log</summary>

```
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoExecutionException
[ERROR]
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   mvn <args> -rf :openmetadata-integration-tests
##[error]Process completed with exit code 1.
```

</details>

### Storybook nightly build (`.github/workflows/storybook-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/46792707154 — dark (conclusion: `failure`), 2026-12-02 02:07 UTC
- Dark since: 2026-12-02 02:07 UTC (first run of the current streak)
- Job / step: `build-and-push` → `Build and push`
- Likely cause: buildx failed with: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132

<details><summary>End of the job log</summary>

```
  32 | >>> RUN YARN_HTTP_TIMEOUT=120000 yarn install --immutable
  33 |
  34 |     # Copy the rest of the source tree.
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132
builder-eb4324df-704b-409b-8f06-d60ceb9462cc/builder-eb4324df-704b-409b-8f06-d60ceb9462cc0/lub5mk23nkszx13ldmoe21e1d
Build summary disabled
##[error]buildx failed with: failed to build: failed to solve: process "/bin/sh -c YARN_HTTP_TIMEOUT=120000 yarn install --immutable" did not complete successfully: exit code: 132
```

</details>

### py-cli-e2e-tests-v2 (`.github/workflows/py-cli-e2e-tests-v2.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/46792803334 — dark (conclusion: `failure`), 2026-12-02 02:08 UTC
- Dark since: 2026-12-02 02:08 UTC (first run of the current streak)
- Job / step: `py-cli-e2e-tests-v2 / py-cli-e2e-tests (mysql)` → `Run CLI E2E v2 tests`
- Likely cause: ============= 4 failed, 26 passed, 8 warnings in 426.68s (0:07:06) =============

<details><summary>End of the job log</summary>

```
assert 4.0 == 5
 +  where 4.0 = TableProfile(timestamp=Timestamp(root=1796178656340), columnCount=2.0, rowCount=4.0, sizeInByte=16384.0, createDateTime=datetime.datetime(2026, 12, 2, 2, 30, 35, tzinfo=TzInfo(0)), customMetrics=None, pr…
 +    where TableProfile(timestamp=Timestamp(root=1796178656340), columnCount=2.0, rowCount=4.0, sizeInByte=16384.0, createDateTime=datetime.datetime(2026, 12, 2, 2, 30, 35, tzinfo=TzInfo(0)), customMetrics=None, profil…
FAILED tests/cli_e2e_v2/mysql/test_***mples.py::test_persisted_native_***mple_values[original] - AssertionError: ***mples for e2e_d1e5d414add54d97bf87d0d0dcf9d9c4.default.e2emysql3455e411b0f74a3fbcf4d516097f9d4f.all_typ…
FAILED tests/cli_e2e_v2/mysql/test_***mples.py::test_persisted_native_***mple_values[updated] - AssertionError: ***mples for e2e_57163e1965c5445b858cad11bf37dff4.default.e2emysqlc41bcbf56ebf4aedb958fe77bd46e3a7.all_type…
============= 4 failed, 26 passed, 8 warnings in 426.68s (0:07:06) =============
nox > Session cli-e2e aborted: CLI E2E tests exited with code 1 (took 7 minutes).
##[error]Process completed with exit code 1.
```

</details>

### SonarCloud UI Nightly (`.github/workflows/ui-sonarcloud-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/46799867603 — dark (conclusion: `failure`), 2026-12-02 03:04 UTC
- Dark since: 2026-12-02 03:04 UTC (first run of the current streak)
- Job / step: `Coverage + Sonar` → `Retry 'SonarCloud Branch Scan'`
- Likely cause: [ERROR] Bootstrapper: An error occurred: Error: Scanner engine failed with code 1

<details><summary>End of the job log</summary>

```
Caused by: io.grpc.StatusRuntimeException: UNAVAILABLE: HTTP/2 error code: NO_ERROR
Received Goaway
	at io.grpc.Status.asRuntimeException(Status.java:532)
	at io.grpc.stub.ClientCalls$BlockingResponseStream.hasNext(ClientCalls.java:731)
	at org.sonar.plugins.javascript.bridge.BridgeServerImpl.analyzeProject(BridgeServerImpl.java:492)
	... 20 common frames omitted
[ERROR] Bootstrapper: An error occurred: Error: Scanner engine failed with code 1
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
