<!-- dark-draft: eslint/eslint -->
<!-- draft-state: ready -->
# Upstream issue draft: eslint/eslint

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/eslint/eslint/issues/new
- **Stars:** 27832 · **Generated:** 2027-01-01T00:52:52.184Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Test Ecosystem Plugins" workflow failing on main since 2027-01-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Test Ecosystem Plugins** workflow (`.github/workflows/ecosystem-tests.yml`) on `main` has been failing since 2027-01-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/eslint/eslint/actions/runs/53061548120 — dark (conclusion: `failure`), 2027-01-01 00:22 UTC
- Dark since: 2027-01-01 00:22 UTC (first run of the current streak)
- Job / step: `Test Ecosystem Plugin (@typescript-eslint/typescript-eslint)` → `Test Ecosystem Plugins`
- Likely cause: Failed tasks:

<details><summary>End of the job log</summary>

```
Failed tasks:
- parser:test
Output of 45 successful tasks were not shown. Run with --verbose or --output-style=static to see it.
[ELIFECYCLE] Test failed. See above for more details.
    at runCommand (file:///home/runner/work/eslint/eslint/tools/test-ecosystem/index.mjs:84:26)
    at runTests (file:///home/runner/work/eslint/eslint/tools/test-ecosystem/index.mjs:134:2)
    at async file:///home/runner/work/eslint/eslint/tools/test-ecosystem/index.mjs:159:3
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining eslint!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
