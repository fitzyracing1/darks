<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 9772 · **Generated:** 2026-12-07T12:45:08.988Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`): [issue #4030](https://github.com/anomalyco/rune/issues/4030) "CI: expand linux-windows-tests.yml beyond --lib and diagnose post-#3814 Linux runner loss"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "macOS tests" workflow failing on dev since 2026-12-07
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **macOS tests** workflow (`.github/workflows/macos-tests.yml`) on `dev` has been failing since 2026-12-07. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/47768088970 — dark (conclusion: `failure`), 2026-12-07 06:58 UTC
- Dark since: 2026-12-07 00:55 UTC (first run of the current streak)
- Job / step: `test` → `Run cargo test -p rune -p rune-core -p rune-edit -p rune-gpu -p rune-image -p rune-media -p rune-spell -p rune-text -p rune-headless -p rune-mermaid -p rune-kit --features rune/test-gpu-counters,rune-gpu/test-gpu-counters,rune-kit/markdown,rune-kit/mermaid --no-fail-fast`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
test crates/rune-text/src/positioned.rs - positioned::PositionedText::view_box (line 299) ... ok
test crates/rune-text/src/fonts/system_fonts/installed.rs - fonts::system_fonts::installed::installed_families (line 55) ... ok
test crates/rune-text/src/fonts/system_fonts/installed.rs - fonts::system_fonts::installed::InstalledFamily (line 14) ... ok
test result: ok. 26 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.03s
all doctests ran in 0.36s; merged doctests compilation took 0.32s
error: 1 target failed:
    `-p rune --lib`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
