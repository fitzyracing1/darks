<!-- dark-draft: eslint/eslint -->
<!-- draft-state: ready -->
# Upstream issue draft: eslint/eslint

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/eslint/eslint/issues/new
- **Stars:** 27708 · **Generated:** 2026-12-18T12:38:32.097Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Test Ecosystem Plugins", "Types Integration CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Test Ecosystem Plugins (`.github/workflows/ecosystem-tests.yml`)

- Latest run on `main`: https://github.com/eslint/eslint/actions/runs/50257169892 — dark (conclusion: `failure`), 2026-12-18 08:28 UTC
- Dark since: 2026-12-18 00:19 UTC (first run of the current streak)
- Job / step: `Test Ecosystem Plugin (@eslint/css)` → `Test Ecosystem Plugins`
- Likely cause: npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-12-18T08_29_38_728Z-debug-0.log

<details><summary>End of the job log</summary>

```
npm error path /home/runner/work/eslint/eslint/ecosystem/eslint-css
npm error command failed
npm error command sh -c npm run build
npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-12-18T08_29_38_728Z-debug-0.log
    at runCommand (file:///home/runner/work/eslint/eslint/tools/test-ecosystem/index.mjs:84:26)
    at runTests (file:///home/runner/work/eslint/eslint/tools/test-ecosystem/index.mjs:109:2)
    at async file:///home/runner/work/eslint/eslint/tools/test-ecosystem/index.mjs:159:3
##[error]Process completed with exit code 1.
```

</details>

### Types Integration CI (`.github/workflows/types-integration.yml`)

- Latest run on `main`: https://github.com/eslint/eslint/actions/runs/50257169932 — dark (conclusion: `failure`), 2026-12-18 08:28 UTC
- Dark since: 2026-12-18 08:28 UTC (first run of the current streak)
- Job / step: `Types (@eslint/json)` → `Install Packages (@eslint/json)`
- Likely cause: JSDoc '@extends TextSourceCodeBase' does not match the 'extends TextSourceCodeBase' clause.

<details><summary>End of the job log</summary>

```
> npm run build:rules && npm run build:types && npm run build:update-rules-docs
> @eslint/json@2.1.2 build:rules
> node tools/build-rules.js
Recommended rules generated successfully.
Rules import file generated successfully.
> @eslint/json@2.1.2 build:types
> tsc
##[error]src/languages/json-source-code.js(98,14): error TS8023: JSDoc '@extends TextSourceCodeBase' does not match the 'extends TextSourceCodeBase' clause.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining eslint!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
