<!-- dark-draft: eslint/eslint -->
<!-- draft-state: ready -->
# Upstream issue draft: eslint/eslint

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/eslint/eslint/issues/new
- **Stars:** 27707 · **Generated:** 2026-12-18T06:41:44.184Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Test Ecosystem Plugins" workflow failing on main since 2026-12-18
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Test Ecosystem Plugins** workflow (`.github/workflows/ecosystem-tests.yml`) on `main` has been failing since 2026-12-18. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/eslint/eslint/actions/runs/50191277130 — dark (conclusion: `failure`), 2026-12-18 00:19 UTC
- Dark since: 2026-12-18 00:19 UTC (first run of the current streak)
- Job / step: `Test Ecosystem Plugin (@eslint/json)` → `Test Ecosystem Plugins`
- Likely cause: npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-12-18T00_20_15_016Z-debug-0.log

<details><summary>End of the job log</summary>

```
npm error path /home/runner/work/eslint/eslint/ecosystem/eslint-json
npm error command failed
npm error command sh -c npm run build
npm error A complete log of this run can be found in: /home/runner/.npm/_logs/2026-12-18T00_20_15_016Z-debug-0.log
    at runCommand (file:///home/runner/work/eslint/eslint/tools/test-ecosystem/index.mjs:84:26)
    at runTests (file:///home/runner/work/eslint/eslint/tools/test-ecosystem/index.mjs:109:2)
    at async file:///home/runner/work/eslint/eslint/tools/test-ecosystem/index.mjs:159:3
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining eslint!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
