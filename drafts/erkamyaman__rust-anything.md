<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 13854 · **Generated:** 2026-12-04T18:40:59.978Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/47371915113 — dark (conclusion: `failure`), 2026-12-04 16:04 UTC
- Dark since: 2026-12-03 16:47 UTC (first run of the current streak)
- Job / step: `check` → `Run cargo test`
- Likely cause: error: test failed, to rerun pass '--test cli_help'

<details><summary>End of the job log</summary>

```
thread 'website_cli_help_matches_the_binary' (99154) panicked at tests/cli_help.rs:109:5:
website/content/cli-help.json is out of date (`rust-anything obligations` --help differs): run `UPDATE_CLI_HELP=1 cargo test --test cli_help` or `npm run cli-help` in website/
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    website_cli_help_matches_the_binary
test result: FAILED. 1 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.18s
error: test failed, to rerun pass `--test cli_help`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
