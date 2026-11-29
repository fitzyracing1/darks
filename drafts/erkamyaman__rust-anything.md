<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 11348 · **Generated:** 2026-11-29T12:39:53.262Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-11-29
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-11-29. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/46258266321 — dark (conclusion: `failure`), 2026-11-29 11:38 UTC
- Dark since: 2026-11-29 11:38 UTC (first run of the current streak)
- Job / step: `macos` → `Run cargo test`
- Likely cause: error: test failed, to rerun pass '--test fuzz'

<details><summary>End of the job log</summary>

```
thread 'fuzz_finds_a_mismatch_the_recording_missed_and_keep_makes_gate_fail' (195380) panicked at tests/fuzz.rs:95:5:
the recorded cases all match
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    fuzz_finds_a_mismatch_the_recording_missed_and_keep_makes_gate_fail
test result: FAILED. 5 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 42.42s
error: test failed, to rerun pass `--test fuzz`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
