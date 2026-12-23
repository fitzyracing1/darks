<!-- dark-draft: rokartur/rscode -->
<!-- draft-state: ready -->
# Upstream issue draft: rokartur/rscode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rokartur/rscode/issues/new
- **Stars:** 15072 · **Generated:** 2026-12-23T06:44:08.805Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-21
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-21. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/rokartur/rscode/actions/runs/51194931074 — dark (conclusion: `failure`), 2026-12-22 23:12 UTC
- Dark since: 2026-12-21 20:54 UTC (first run of the current streak)
- Job / step: `test (macos arm64)` → `cargo test`
- Likely cause: test result: ok. 31 passed; 0 failed; 1 ignored; 0 measured; 0 filtered out; finished in 63.50s

<details><summary>End of the job log</summary>

```
test work_dir::tests::an_archive_entry_leaving_the_target_fails_the_download ... ok
test work_dir::tests::every_download_kind_unpacks_into_its_target ... ok
test tests::an_extension_on_api_0_5_runs_a_command_and_adds_to_another_server_s_configuration ... ok
error: 1 target failed:
test tests::stopping_an_extension_interrupts_its_running_call ... ok
    `-p app --bin rscode`
test result: ok. 31 passed; 0 failed; 1 ignored; 0 measured; 0 filtered out; finished in 63.50s
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rscode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
