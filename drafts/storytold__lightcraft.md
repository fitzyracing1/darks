<!-- dark-draft: storytold/lightcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/lightcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/lightcraft/issues/new
- **Stars:** 16712 · **Generated:** 2026-12-05T00:54:11.061Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "FreeBSD" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **FreeBSD** workflow (`.github/workflows/freebsd.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/47265174219 — dark (conclusion: `failure`), 2026-12-04 04:15 UTC
- Dark since: 2026-12-01 04:23 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: error: test failed, to rerun pass '-p lightcraft-ui-egui --lib'

<details><summary>End of the job log</summary>

```
---- tests::preview_limit::in_the_loupe::a_compare_window_lines_up_with_its_pane stdout ----
thread 'tests::preview_limit::in_the_loupe::a_compare_window_lines_up_with_its_pane' (135619) panicked at crates/ui-egui/src/tests/preview_limit.rs:1592:108:
tile pixels
failures:
    tests::preview_limit::in_the_loupe::a_compare_window_lines_up_with_its_pane
test result: FAILED. 3288 passed; 1 failed; 7 ignored; 0 measured; 0 filtered out; finished in 2907.15s
error: test failed, to rerun pass `-p lightcraft-ui-egui --lib`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining lightcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
