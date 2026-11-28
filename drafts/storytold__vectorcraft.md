<!-- dark-draft: storytold/vectorcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/vectorcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/vectorcraft/issues/new
- **Stars:** 12169 · **Generated:** 2026-11-28T18:36:47.612Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("SonarCloud", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/vectorcraft/actions/runs/46173138332 — dark (conclusion: `cancelled`), 2026-11-28 17:56 UTC
- Dark since: 2026-11-27 22:28 UTC (first run of the current streak)
- Likely cause: run cancelled

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/vectorcraft/actions/runs/46167805213 — dark (conclusion: `failure`), 2026-11-28 16:56 UTC
- Dark since: 2026-11-28 16:03 UTC (first run of the current streak)
- Job / step: `gate / test 2/5 (ubuntu-24.04)` → `Gate`
- Likely cause: error: ci failed at 'test'

<details><summary>End of the job log</summary>

```
        FAIL [   0.087s] (6014/9986) vectorcraft-engine tests::paintopacity::a_bad_target_is_refused_with_an_id_or_selected_characters
warning: 3969/9986 tests were not run due to test failure (run with --no-fail-fast to run all tests, or run with --max-fail)
error: test run failed
CI summary:
  FAIL  test: cargo nextest run -p vectorcraft-engine --lib --bins --tests: exited with exit status: 100
  skip  doctests
error: ci failed at `test`
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining vectorcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
