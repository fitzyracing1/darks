<!-- dark-draft: PrefectHQ/fastmcp -->
<!-- draft-state: ready -->
# Upstream issue draft: PrefectHQ/fastmcp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/PrefectHQ/fastmcp/issues/new
- **Stars:** 28983 · **Generated:** 2026-12-14T18:42:08.876Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("TypeScript release", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### TypeScript release (`.github/workflows/ts-release.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/49358320881 — dark (conclusion: `failure`), 2026-12-14 18:17 UTC
- Dark since: 2026-12-14 13:37 UTC (first run of the current streak)
- Job / step: `TS release` → `Create Release PR or publish to npm`
- Likely cause: GitHub Actions is not permitted to create or approve pull requests. - https://docs.github.com/rest/pulls/pulls#create-a-pull-request

<details><summary>End of the job log</summary>

```
5 vulnerabilities (1 low, 3 moderate, 1 high)
To address issues that do not require attention, run:
  npm audit fix
To address all issues (including breaking changes), run:
  npm audit fix --force
Run `npm audit` for details.
Creating pull request
##[error]GitHub Actions is not permitted to create or approve pull requests. - https://docs.github.com/rest/pulls/pulls#create-a-pull-request
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/PrefectHQ/fastmcp/actions/runs/49358320988 — dark (conclusion: `failure`), 2026-12-14 18:17 UTC
- Dark since: 2026-12-14 18:17 UTC (first run of the current streak)
- Job / step: `Python / Tests: Python 3.14 on ubuntu-latest` → `Run unit tests`
- Likely cause: = 1 failed, 12791 passed, 6 skipped, 3 xfailed, 145 warnings in 123.53s (0:02:03) =

<details><summary>End of the job log</summary>

```
0.58s call     tests/server/test_stdio_stateless.py::test_call_without_initialize[False]
0.58s call     tests/server/test_stdio_stateless.py::test_call_without_initialize[True]
0.55s call     tests/client/transports/test_config_timeout.py::test_entry_timeout_limits_requests[stdio-False-2]
0.54s call     tests/client/transports/test_config_timeout.py::test_entry_timeout_limits_requests[sse-False-2]
=========================== short test summary info ============================
FAILED tests/client/test_sse.py::TestTimeout::test_timeout - anyio.BrokenResourceError
= 1 failed, 12791 passed, 6 skipped, 3 xfailed, 145 warnings in 123.53s (0:02:03) =
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fastmcp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
