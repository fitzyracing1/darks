<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 17478 · **Generated:** 2026-12-19T06:41:04.461Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-18
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-18. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/50391018538 — dark (conclusion: `failure`), 2026-12-18 21:21 UTC
- Dark since: 2026-12-18 15:28 UTC (first run of the current streak)
- Job / step: `check` → `Run cargo test`
- Likely cause: error: test failed, to rerun pass '--lib'

<details><summary>End of the job log</summary>

```
Caused by:
    Too many levels of symbolic links (os error 40))
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    spec::tests::case_hash_skips_directory_symlink_cycles
test result: FAILED. 3153 passed; 1 failed; 3 ignored; 0 measured; 0 filtered out; finished in 88.74s
error: test failed, to rerun pass `--lib`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
