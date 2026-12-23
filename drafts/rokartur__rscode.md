<!-- dark-draft: rokartur/rscode -->
<!-- draft-state: ready -->
# Upstream issue draft: rokartur/rscode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rokartur/rscode/issues/new
- **Stars:** 14959 · **Generated:** 2026-12-23T00:49:30.775Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-21
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-21. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/rokartur/rscode/actions/runs/51127961892 — dark (conclusion: `failure`), 2026-12-22 17:50 UTC
- Dark since: 2026-12-21 20:54 UTC (first run of the current streak)
- Job / step: `test (macos arm64)` → `cargo test`
- Likely cause: test result: ok. 31 passed; 0 failed; 1 ignored; 0 measured; 0 filtered out; finished in 80.96s

<details><summary>End of the job log</summary>

```
test work_dir::tests::an_archive_entry_leaving_the_target_fails_the_download ... ok
test work_dir::tests::every_download_kind_unpacks_into_its_target ... ok
test tests::options_configuration_and_labels_come_from_the_extension ... ok
test tests::stopping_an_extension_interrupts_its_running_call ... ok
error: 1 target failed:
    `-p app --bin rscode`
test result: ok. 31 passed; 0 failed; 1 ignored; 0 measured; 0 filtered out; finished in 80.96s
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rscode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
