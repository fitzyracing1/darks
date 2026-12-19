<!-- dark-draft: open-metadata/OpenMetadata -->
<!-- draft-state: ready -->
# Upstream issue draft: open-metadata/OpenMetadata

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/open-metadata/OpenMetadata/issues/new
- **Stars:** 16115 · **Generated:** 2026-12-19T06:41:04.461Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("monitor-slack-link", "security-scan", "ci-nightly", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### monitor-slack-link (`.github/workflows/monitor-slack-link.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/50453149776 — dark (conclusion: `failure`), 2026-12-19 06:14 UTC
- Dark since: 2026-11-06 22:08 UTC (first run of the current streak)
- Job / step: `monitor-slack-link` → `Set up Python 3.9`
- Likely cause: The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.

<details><summary>End of the job log</summary>

```
Updating files:  99% (30582/30890)
Updating files: 100% (30890/30890)
Updating files: 100% (30890/30890), done.
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
e4f776a3e19203696058381e7f1e9069683df9f1
Version 3.9 was not found in the local cache
##[error]The version '3.9' with architecture 'x64' was not found for Ubuntu 26.04.
```

</details>

### security-scan (`.github/workflows/security-scan.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/50417229279 — dark (conclusion: `failure`), 2026-12-19 00:20 UTC
- Dark since: 2026-12-19 00:20 UTC (first run of the current streak)
- Job / step: `security-scan` → `Fail on high/critical Snyk findings`
- Likely cause: Snyk found 29 high/critical vulnerabilities (see Job Summary)

<details><summary>End of the job log</summary>

```
#26 unpacking to docker.io/library/openmetadata-server:scan
#26 unpacking to docker.io/library/openmetadata-server:scan 2.3s done
#26 DONE 16.1s
snyk container test openmetadata-server:scan --file=docker/development/Dockerfile --severity-threshold=high --json > security-report/server-docker-scan.json | true;
snyk test --all-projects --severity-threshold=high --json > security-report/server-dep-scan.json | true;
snyk code test --all-projects --severity-threshold=high --json > security-report/server-code-scan.json | true;
snyk test --file=openmetadata-ui/src/main/resources/ui/yarn.lock --severity-threshold=high --json > security-report/ui-dep-scan.json | true;
##[error]Snyk found 29 high/critical vulnerabilities (see Job Summary)
```

</details>

### ci-nightly (`.github/workflows/ci-nightly.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/50423240803 — dark (conclusion: `failure`), 2026-12-19 01:09 UTC
- Dark since: 2026-12-19 01:09 UTC (first run of the current streak)
- Job / step: `it-postgres-elasticsearch-redis / Integration Test Lane (postgres-elasticsearch-redis, parallel)` → `Run Integration Tests (postgres-elasticsearch-redis)`
- Likely cause: steady writes must not hold off recovery ==> expected: <true> but was: <false> (openmetadata-integration-tests/src/test/java/org/openmetadata/service/cache/RedisCacheProviderUnconfirmedWritesIT.java:338)

<details><summary>End of the job log</summary>

```
[ERROR] Failed to execute goal org.apache.maven.plugins:maven-failsafe-plugin:3.7.0:verify (verify) on project openmetadata-integration-tests: There was a timeout in the fork -> [Help 1]
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
##[error]Process completed with exit code 124.
```

</details>

### py-cli-e2e-tests-v1 (`.github/workflows/py-cli-e2e-tests-v1.yml`)

- Latest run on `main`: https://github.com/open-metadata/OpenMetadata/actions/runs/50430082269 — dark (conclusion: `failure`), 2026-12-19 02:12 UTC
- Dark since: 2026-12-19 02:12 UTC (first run of the current streak)
- Job / step: `py-cli-e2e-tests-v1 / py-cli-e2e-tests (redshift)` → `Run connector E2E`
- Likely cause: ======= 1 failed, 11 passed, 1 skipped, 7 warnings in 280.37s (0:04:40) ========

<details><summary>End of the job log</summary>

```
1.77s call     tests/cli_e2e/test_cli_redshift.py::RedshiftCliTest::test_u***ge
0.03s teardown tests/cli_e2e/test_cli_redshift.py::RedshiftCliTest::test_profiler_with_time_partition
(6 durations < 0.005s hidden.  Use -vv to show these durations.)
=========================== short test summary info ============================
FAILED tests/cli_e2e/test_cli_redshift.py::RedshiftCliTest::test_vanilla_ingestion - AssertionError: 2 != 0
======= 1 failed, 11 passed, 1 skipped, 7 warnings in 280.37s (0:04:40) ========
nox > Session cli-e2e aborted: CLI E2E tests exited with code 1 (took 5 minutes).
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining OpenMetadata!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
