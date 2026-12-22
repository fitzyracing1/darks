<!-- dark-draft: react/react -->
<!-- draft-state: ready -->
# Upstream issue draft: react/react

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/react/react/issues/new
- **Stars:** 251532 · **Generated:** 2026-12-22T00:48:04.744Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("(DevTools) Regression Tests", "(Runtime) Release From CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### (DevTools) Regression Tests (`.github/workflows/devtools_regression_tests.yml`)

- Latest run on `main`: https://github.com/react/react/actions/runs/50931102368 — dark (conclusion: `failure`), 2026-12-22 00:02 UTC
- Dark since: 2026-12-20 00:02 UTC (first run of the current streak)
- Job / step: `Run DevTools e2e tests for versions (16.0)` → `Run ./scripts/ci/download_devtools_regression_build.js 16.0`
- Likely cause: Error: Cannot find module 'child-process-promise'

<details><summary>End of the job log</summary>

```
    at Module._compile (node:internal/modules/cjs/loader:1929:14) {
  code: 'MODULE_NOT_FOUND',
  requireStack: [
    '/home/runner/work/react/react/scripts/ci/download_devtools_regression_build.js'
  ]
}
Node.js v24.22.1
##[error]Process completed with exit code 1.
```

</details>

### (Runtime) Release From CI (`.github/workflows/runtime_release_from_ci.yml`)

- Latest run on `main`: https://github.com/react/react/actions/runs/50843571130 — dark (conclusion: `failure`), 2026-12-21 16:14 UTC
- Dark since: 2026-12-21 16:14 UTC (first run of the current streak)
- Job / step: `Publish release` → `Stage canary artifacts`
- Likely cause: ChildProcessError:

<details><summary>End of the job log</summary>

```
`gh attestation verify artifacts_combined.zip --repo=react/react` (exited with error code 1)
ChildProcessError:
    at callback (/home/runner/work/react/react/scripts/release/node_modules/child-process-promise/lib/index.js:33:27)
    at ChildProcess.exithandler (node:child_process:429:5)
    at ChildProcess.emit (node:events:514:28)
    at maybeClose (node:internal/child_process:1172:16)
    at ChildProcess._handle.onexit (node:internal/child_process:335:5)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining react!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
