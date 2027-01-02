<!-- dark-draft: tailwindlabs/tailwindcss -->
<!-- draft-state: ready -->
# Upstream issue draft: tailwindlabs/tailwindcss

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tailwindlabs/tailwindcss/issues/new
- **Stars:** 99459 · **Generated:** 2027-01-02T00:47:09.018Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Integration Tests" workflow failing on main since 2026-12-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Integration Tests** workflow (`.github/workflows/integration-tests.yml`) on `main` has been failing since 2026-12-09. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/tailwindlabs/tailwindcss/actions/runs/53218560046 — dark (conclusion: `failure`), 2027-01-01 23:48 UTC
- Dark since: 2026-12-09 17:26 UTC (first run of the current streak)
- Job / step: `Windows /  upgrade` → `Test upgrade`
- Likely cause: AssertionError: expected 1 to be 42 // Object.is equality (integrations/upgrade/index.test.ts:3386)

<details><summary>End of the job log</summary>

```
    3388|     expect(await fs.read('src/keep.php')).toBe(originalKeepFile)
 ❯ utils.ts:632:14
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[1/2]⎯
 FAIL  upgrade/upgrade-errors.test.ts > upgrades half-upgraded v3 project to v4 (bun)
Error: Command failed: npx bun install
The system cannot find the path specified.
⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯⎯[2/2]⎯
##[error]AssertionError: expected 1 to be 42 // Object.is equality
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining tailwindcss!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
