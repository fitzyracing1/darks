<!-- dark-draft: EL4CTEO/fast-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: EL4CTEO/fast-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/EL4CTEO/fast-anything/issues/new
- **Stars:** 8807 · **Generated:** 2027-01-01T18:36:02.392Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "ci" workflow failing on main since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **ci** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/EL4CTEO/fast-anything/actions/runs/53174112858 — dark (conclusion: `failure`), 2027-01-01 17:34 UTC
- Dark since: 2026-12-30 21:03 UTC (first run of the current streak)
- Job / step: `oldest-node` → `Run cargo test --locked -p fa-lang-node -p fa-app -- --test-threads=3`
- Likely cause: error: test failed, to rerun pass '-p fa-lang-node --lib'

<details><summary>End of the job log</summary>

```
thread 'node_tests::profile_names_the_hot_function_and_the_class_method_with_their_shares' (7488) panicked at crates/fa-lang-node/src/node_tests.rs:560:5:
hot is 5% of 0.492145
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    node_tests::profile_names_the_hot_function_and_the_class_method_with_their_shares
test result: FAILED. 149 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 50.77s
error: test failed, to rerun pass `-p fa-lang-node --lib`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining fast-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
