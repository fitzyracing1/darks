<!-- dark-draft: react/react -->
<!-- draft-state: ready -->
# Upstream issue draft: react/react

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/react/react/issues/new
- **Stars:** 252544 · **Generated:** 2026-12-09T12:47:44.899Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("(Runtime) ESLint Plugin E2E", "(DevTools) Regression Tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### (Runtime) ESLint Plugin E2E (`.github/workflows/runtime_eslint_plugin_e2e.yml`)

- Latest run on `main`: https://github.com/react/react/actions/runs/47927834658 — dark (conclusion: `failure`), 2026-12-07 21:52 UTC
- Dark since: 2026-12-07 21:52 UTC (first run of the current streak)
- Job / step: `ESLint v7` → `Run yarn --cwd compiler install --frozen-lockfile`
- Likely cause: error /home/runner/work/react/react/compiler/node_modules/snap: Command failed.

<details><summary>End of the job log</summary>

```
Exit code: 126
Command: ./scripts/link-react-compiler-runtime.sh && perl -p -i -e 's/react\.element/react.transitional.element/' ../../node_modules/fbt/lib/FbtReactUtil.js && perl -p -i -e 's/didWarnAboutUsingAct = false;/didWarnAbout…
Arguments:
Directory: /home/runner/work/react/react/compiler/node_modules/snap
Output:
./scripts/link-react-compiler-runtime.sh: /tmp/yarn--1796680460811-0.47496202301146406/yarn: /bin/sh: bad interpreter: Text file busy
info Visit https://yarnpkg.com/en/docs/cli/install for documentation about this command.
##[error]Process completed with exit code 126.
```

</details>

### (DevTools) Regression Tests (`.github/workflows/devtools_regression_tests.yml`)

- Latest run on `main`: https://github.com/react/react/actions/runs/48192401890 — dark (conclusion: `failure`), 2026-12-09 00:02 UTC
- Dark since: 2026-12-08 00:03 UTC (first run of the current streak)
- Job / step: `Run DevTools tests for versions (17.0)` → `Run ./scripts/ci/download_devtools_regression_build.js 17.0 --replaceBuild`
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

If this is already known or expected, feel free to close. Thanks for maintaining react!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
