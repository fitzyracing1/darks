<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 9471 · **Generated:** 2026-12-04T12:44:49.524Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("Linux and Windows tests", "macOS tests", "clippy")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/47284149849 — dark (conclusion: `failure`), 2026-12-04 06:48 UTC
- Dark since: 2026-12-02 07:01 UTC (first run of the current streak)
- Job / step: `windows-tests` → `Run unit test suites (WARP)`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
test tests::windows_system_font_weight_matches_for_ascii_and_unicode ... ok
test tests::scripts_load_their_system_fonts_on_first_use ... ok
test layout::tabular::tests::differential_sweep_inter_tnum_all_digits_positions_and_formats ... ok
test quality_tests::four_hundred_scales_never_exhaust_the_atlas_or_poison_glyphs ... ok
test result: ok. 434 passed; 0 failed; 6 ignored; 0 measured; 0 filtered out; finished in 5.55s
error: 1 target failed:
    `-p rune --lib`
##[error]Process completed with exit code 1.
```

</details>

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/47284224729 — dark (conclusion: `failure`), 2026-12-04 06:48 UTC
- Dark since: 2026-12-04 01:21 UTC (first run of the current streak)
- Job / step: `test` → `Run cargo test -p rune -p rune-core -p rune-edit -p rune-gpu -p rune-image -p rune-media -p rune-spell -p rune-text -p rune-mermaid -p rune-kit --features rune/test-gpu-counters,rune-gpu/test-gpu-counters,rune-kit/markdown,rune-kit/mermaid --no-fail-fast`
- Likely cause: error: 2 targets failed:

<details><summary>End of the job log</summary>

```
test crates/rune-text/src/fonts/system_fonts/installed.rs - fonts::system_fonts::installed::installed_families (line 55) ... ok
test crates/rune-text/src/fonts/system_fonts/installed.rs - fonts::system_fonts::installed::InstalledFamily (line 14) ... ok
test result: ok. 26 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.03s
all doctests ran in 0.41s; merged doctests compilation took 0.38s
error: 2 targets failed:
    `-p rune --lib`
    `-p rune-media --lib`
##[error]Process completed with exit code 101.
```

</details>

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/47332730401 — dark (conclusion: `failure`), 2026-12-04 12:16 UTC
- Dark since: 2026-12-04 11:15 UTC (first run of the current streak)
- Job / step: `clippy` → `Run cargo clippy --workspace --all-targets`
- Likely cause: error: could not compile 'rune' (lib test) due to 1 previous error; 421 warnings emitted

<details><summary>End of the job log</summary>

```
27 |     std::fs::create_dir_all(&dir).unwrap();
   |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
   |
   = note: if this value is an `Err`, it will panic
   = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.99.0/index.html#unwrap_used
warning: `rune` (lib test) generated 421 warnings (317 duplicates)
error: could not compile `rune` (lib test) due to 1 previous error; 421 warnings emitted
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
