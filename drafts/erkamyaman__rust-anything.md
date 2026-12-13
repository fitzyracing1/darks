<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 16493 · **Generated:** 2026-12-13T18:41:08.830Z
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

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/49132320318 — dark (conclusion: `skipped`), 2026-12-13 16:10 UTC
- Dark since: 2026-12-12 21:01 UTC (first run of the current streak)
- Likely cause: run skipped

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/49132320309 — dark (conclusion: `failure`), 2026-12-13 16:10 UTC
- Dark since: 2026-12-13 09:19 UTC (first run of the current streak)
- Job / step: `check` → `Run cargo test`
- Likely cause: error: test failed, to rerun pass '--test selftest'

<details><summary>End of the job log</summary>

```
  left: "gate: literals, runtime, held-out"
 right: "gate: literals, runtime"
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    selftest_catches_what_it_claims_and_names_what_it_does_not
test result: FAILED. 5 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 153.37s
error: test failed, to rerun pass `--test selftest`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
