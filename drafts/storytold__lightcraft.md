<!-- dark-draft: storytold/lightcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/lightcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/lightcraft/issues/new
- **Stars:** 16626 · **Generated:** 2026-12-02T01:08:21.090Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("SonarCloud", "Release", "FreeBSD", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/46772584551 — dark (conclusion: `cancelled`), 2026-12-01 23:44 UTC
- Dark since: 2026-11-18 23:57 UTC (first run of the current streak)
- Likely cause: run cancelled

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/46560802631 — dark (conclusion: `failure`), 2026-12-01 02:24 UTC
- Dark since: 2026-12-01 02:24 UTC (first run of the current streak)
- Job / step: `release / Web (wasm)` → `Run storytold/craft-common-actions/actions/install-trunk@main`
- Likely cause: curl: (22) The requested URL returned error: 618

<details><summary>End of the job log</summary>

```
  - /home/runner/work/lightcraft/lightcraft/crates/ui-egui/Cargo.toml
  - /home/runner/work/lightcraft/lightcraft/crates/wincolor/Cargo.toml
  - /home/runner/work/lightcraft/lightcraft/xtask/Cargo.toml
... Restoring cache ...
No cache found.
##[start-action display=Install trunk;id=__storytold_craft-common-actions.__run]
curl: (22) The requested URL returned error: 618
##[error]Process completed with exit code 22.
```

</details>

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/46575387874 — dark (conclusion: `failure`), 2026-12-01 04:23 UTC
- Dark since: 2026-12-01 04:23 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: error: test failed, to rerun pass '-p lightcraft-engine --lib'

<details><summary>End of the job log</summary>

```
assertion `left == right` failed: a read that goes on is not stalled (it ran for 2.4s, the stall time is 500ms)
  left: Some(StalledRead { what: "job0", waited: 2.128008452s })
 right: None
failures:
    import::tests_pool::a_slow_read_that_keeps_progressing_is_never_named
test result: FAILED. 2062 passed; 1 failed; 8 ignored; 0 measured; 0 filtered out; finished in 211.96s
error: test failed, to rerun pass `-p lightcraft-engine --lib`
##[error]Process completed with exit code 101.
```

</details>

### CI (Windows) (`.github/workflows/ci-windows.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/46772645104 — dark (conclusion: `failure`), 2026-12-01 23:44 UTC
- Dark since: 2026-12-01 23:43 UTC (first run of the current streak)
- Job / step: `gate-windows / gate (windows-latest)` → `Gate`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
test tests::hostile_handles_never_crash ... ok
test tests::an_unreadable_advanced_colour_state_is_unknown_rather_than_a_profile ... ok
test tests::utf16_text_stops_at_its_nul ... ok
test tests::the_desktop_monitor_names_a_profile_that_exists_or_windows_manages_colour ... ok
test result: ok. 6 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.02s
error: 1 target failed:
    `-p lightcraft-ui-egui --lib`
##[error]Process completed with exit code 101.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/lightcraft/actions/runs/46772644971 — dark (conclusion: `failure`), 2026-12-01 23:44 UTC
- Dark since: 2026-12-01 23:44 UTC (first run of the current streak)
- Job / step: `gate / gate (ubuntu-24.04)` → `Gate`
- Likely cause: error: ci failed at 'test'

<details><summary>End of the job log</summary>

```
      1× ru: built without a craft-fonts face for Cyrl (lightcraft_ui_egui::i18n::tests::catalog_characters_are_paintable)
      1× uk: built without a craft-fonts face for Cyrl (lightcraft_ui_egui::i18n::tests::catalog_characters_are_paintable)
  system (2): needs what the operating system provides
      1× no system ICC profiles (codecs/it::corpus::system_icc_profiles)
      1× this disk tells `B` from `b`, so `a/b` is no folder (lightcraft_engine::tests::relocate::a_place_inside_the_folder_in_other_letter_case_is_the_same_place)
error: ci failed at `test`
Report: target/ci/report.json; to paste into a PR: target/ci/summary.md (or run with --summary-md)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining lightcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
