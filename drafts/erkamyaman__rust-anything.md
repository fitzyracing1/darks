<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 17721 · **Generated:** 2026-12-20T18:37:50.633Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-18
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-18. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/50620166709 — dark (conclusion: `failure`), 2026-12-20 11:38 UTC
- Dark since: 2026-12-18 15:28 UTC (first run of the current streak)
- Job / step: `check` → `Run cargo test`
- Likely cause: test result: FAILED. 26 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 328.15s

<details><summary>End of the job log</summary>

```
  src/calc.ts:3:7 `existsSync("[hidden]")` was never true
thread 'inputs_that_cannot_be_recorded_fail_instead_of_reading_as_a_pass' (244294) panicked at tests/held_out.rs:71:26:
called `Result::unwrap()` on an `Err` value: no library for `calc_rs` in /tmp/rust-anything-held-out-hang-223418/rust/unit/target/release
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    inputs_that_cannot_be_recorded_fail_instead_of_reading_as_a_pass
test result: FAILED. 26 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 328.15s
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
