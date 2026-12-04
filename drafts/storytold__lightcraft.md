<!-- dark-draft: storytold/lightcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/lightcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/lightcraft/issues/new
- **Stars:** 16713 · **Generated:** 2026-12-04T18:40:59.978Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("FreeBSD", "SonarCloud")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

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

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/47387842274 — dark (conclusion: `cancelled`), 2026-12-04 17:31 UTC
- Dark since: 2026-12-04 17:06 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining lightcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
