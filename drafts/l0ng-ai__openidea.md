<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 10672 · **Generated:** 2026-11-30T06:58:00.847Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Language smoke")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/46350525959 — dark (conclusion: `failure`), 2026-11-30 04:00 UTC
- Dark since: 2026-11-29 04:27 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-latest)` → `Run cargo nextest run --workspace --no-fail-fast`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.046s] (6926/6927) openidea::export_bindings export_command_snapshot
        PASS [   0.210s] (6927/6927) openidea::export_bindings export_bindings
────────────
     Summary [ 321.774s] 6927 tests run: 6925 passed (2 slow), 2 failed, 180 skipped
        FAIL [  34.665s] (1365/6927) ide-build jbuild::tests::leaves_gradle_projects_with_other_compilers_to_gradle
        FAIL [   0.064s] (6738/6927) openidea commands::tests::web_shell_commands_match_the_desktop_declarations
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Language smoke (`.github/workflows/language-smoke.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/46350525957 — dark (conclusion: `failure`), 2026-11-30 04:00 UTC
- Dark since: 2026-11-30 03:30 UTC (first run of the current streak)
- Job / step: `Language smoke (typescript)` → `Run ../../smoke-bin/language_smoke --ignored --exact typescript_project_errors typescript_import_style`
- Likely cause: test result: FAILED. 1 passed; 1 failed; 0 ignored; 0 measured; 7 filtered out; finished in 123.37s

<details><summary>End of the job log</summary>

```
thread 'typescript_import_style' (2720) panicked at crates/ide-host/tests/language_smoke.rs:206:9:
typescript — completion without the item: timed out after 120s; last answer: ["third", "AbortController", "AbortSignal", "abstract", "AbstractRange", "ActiveXObject", "addEventListener", "alert", "AnalyserNode", "Animat…
servers: ["vtsls (Ready)"]
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    typescript_import_style
test result: FAILED. 1 passed; 1 failed; 0 ignored; 0 measured; 7 filtered out; finished in 123.37s
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
