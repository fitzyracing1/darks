<!-- dark-draft: eslint/eslint -->
<!-- draft-state: ready -->
# Upstream issue draft: eslint/eslint

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/eslint/eslint/issues/new
- **Stars:** 27710 · **Generated:** 2026-12-18T18:36:04.820Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Test Ecosystem Plugins", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Test Ecosystem Plugins (`.github/workflows/ecosystem-tests.yml`)

- Latest run on `main`: https://github.com/eslint/eslint/actions/runs/50337557426 — dark (conclusion: `failure`), 2026-12-18 16:24 UTC
- Dark since: 2026-12-18 00:19 UTC (first run of the current streak)
- Job / step: `Test Ecosystem Plugin (@eslint/css)` → `Test Ecosystem Plugins`
- Likely cause: npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-12-18T16_25_06_826Z-debug-0.log

<details><summary>End of the job log</summary>

```
npm error path /home/runner/work/eslint/eslint/ecosystem/eslint-css
npm error command failed
npm error command sh -c npm run build
npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-12-18T16_25_06_826Z-debug-0.log
    at runCommand (file:///home/runner/work/eslint/eslint/tools/test-ecosystem/index.mjs:84:26)
    at runTests (file:///home/runner/work/eslint/eslint/tools/test-ecosystem/index.mjs:109:2)
    at async file:///home/runner/work/eslint/eslint/tools/test-ecosystem/index.mjs:159:3
##[error]Process completed with exit code 1.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/eslint/eslint/actions/runs/50337557918 — dark (conclusion: `failure`), 2026-12-18 16:24 UTC
- Dark since: 2026-12-18 16:24 UTC (first run of the current streak)
- Job / step: `Verify Files` → `Lint Files`
- Likely cause: '../../../linter/code-path-analysis/code-path' module is restricted from being used (lib/languages/js/source-code/source-code.js:18)

<details><summary>End of the job log</summary>

```
npm warn install-scripts   jpegtran-bin@5.0.2 (postinstall: node lib/install.js)
npm warn install-scripts   optipng-bin@7.0.1 (postinstall: node lib/install.js)
npm warn install-scripts   @parcel/watcher@2.6.0 (install: node scripts/build-from-source.js)
npm warn install-scripts
npm warn install-scripts Run `npm install-scripts ls` to review, or `npm install-scripts approve <pkg>` to allow.
Validating JavaScript files
/home/runner/work/eslint/eslint/lib/languages/js/source-code/source-code.js
##[error]  18:21  error  '../../../linter/code-path-analysis/code-path' module is restricted from being used  n/no-restricted-require
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining eslint!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
