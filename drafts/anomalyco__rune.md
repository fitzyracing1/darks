<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 9214 · **Generated:** 2026-12-02T01:08:21.090Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("macOS tests", "www")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/46719731476 — dark (conclusion: `failure`), 2026-12-01 18:52 UTC
- Dark since: 2026-12-01 18:52 UTC (first run of the current streak)
- Job / step: `test` → `Run cargo test -p rune -p rune-core -p rune-edit -p rune-gpu -p rune-image -p rune-media -p rune-spell -p rune-text -p rune-mermaid -p rune-kit --features rune/test-gpu-counters,rune-gpu/test-gpu-counters,rune-kit/markdown,rune-kit/mermaid --no-fail-fast`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
test crates/rune-text/src/positioned.rs - positioned::PositionedText::view_box (line 299) ... ok
test crates/rune-text/src/fonts/system_fonts/installed.rs - fonts::system_fonts::installed::installed_families (line 55) ... ok
test crates/rune-text/src/fonts/system_fonts/installed.rs - fonts::system_fonts::installed::InstalledFamily (line 14) ... ok
test result: ok. 22 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.03s
all doctests ran in 0.34s; merged doctests compilation took 0.30s
error: 1 target failed:
    `-p rune --test integration`
##[error]Process completed with exit code 101.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/46783544583 — dark (conclusion: `cancelled`), 2026-12-02 00:59 UTC
- Dark since: 2026-12-02 00:59 UTC (first run of the current streak)
- Job / step: `build` → `Test the page`
- Likely cause: Canceling since a higher priority waiting request for www-dev exists

<details><summary>End of the job log</summary>

```
   Compiling zeroize v1.9.1
   Compiling pin-project-lite v0.2.17
   Compiling unicode-segmentation v1.13.3
   Compiling tracing-core v0.1.36
   Compiling pollster v1.0.1
   Compiling tracing v0.1.44
   Compiling rune-text v0.0.1 (/home/runner/work/rune/rune/crates/rune-text)
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
