<!-- dark-draft: rokartur/rscode -->
<!-- draft-state: ready -->
# Upstream issue draft: rokartur/rscode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rokartur/rscode/issues/new
- **Stars:** 16736 · **Generated:** 2026-12-29T01:00:23.114Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** latest run was skipped, not failed — probably not worth filing

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Publish Extensions", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Publish Extensions (`.github/workflows/publish-extensions.yml`)

- Latest run on `main`: https://github.com/rokartur/rscode/actions/runs/52216465032 — dark (conclusion: `skipped`), 2026-12-28 03:23 UTC
- Dark since: 2026-12-28 03:23 UTC (first run of the current streak)
- Likely cause: run skipped

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/rokartur/rscode/actions/runs/52413408874 — dark (conclusion: `failure`), 2026-12-29 00:02 UTC
- Dark since: 2026-12-29 00:02 UTC (first run of the current streak)
- Job / step: `test (macos arm64)` → `cargo test`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
test work_dir::tests::an_archive_entry_leaving_the_target_fails_the_download ... ok
test work_dir::tests::every_download_kind_unpacks_into_its_target ... ok
test tests::options_configuration_and_labels_come_from_the_extension ... ok
test tests::stopping_an_extension_interrupts_its_running_call ... ok
test result: ok. 31 passed; 0 failed; 1 ignored; 0 measured; 0 filtered out; finished in 6.55s
error: 1 target failed:
    `-p files --lib`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rscode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
