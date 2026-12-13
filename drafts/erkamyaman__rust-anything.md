<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 16434 · **Generated:** 2026-12-13T12:43:40.955Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("contributor cards", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### contributor cards (`.github/workflows/contributor-cards.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/49108311612 — dark (conclusion: `skipped`), 2026-12-13 12:15 UTC
- Dark since: 2026-12-12 21:01 UTC (first run of the current streak)
- Likely cause: run skipped

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/49098039464 — dark (conclusion: `failure`), 2026-12-13 10:24 UTC
- Dark since: 2026-12-13 09:19 UTC (first run of the current streak)
- Job / step: `check` → `Run cargo test`
- Likely cause: error: test failed, to rerun pass '--test skill'

<details><summary>End of the job log</summary>

```
thread 'every_integration_suite_is_in_an_area_of_the_test_script' (203504) panicked at tests/skill.rs:137:5:
scripts/test-area.sh: suites in no area ["app_capture"], names with no suite []
failures:
    contributing_lists_every_integration_test_suite
    every_integration_suite_is_in_an_area_of_the_test_script
test result: FAILED. 14 passed; 2 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.02s
error: test failed, to rerun pass `--test skill`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
