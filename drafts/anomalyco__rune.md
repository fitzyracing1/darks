<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10073 · **Generated:** 2026-12-09T12:47:44.899Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`): [issue #4030](https://github.com/anomalyco/rune/issues/4030) "CI: expand linux-windows-tests.yml beyond --lib and diagnose post-#3814 Linux runner loss"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("www", "check", "macOS tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48302646009 — dark (conclusion: `cancelled`), 2026-12-09 12:32 UTC
- Dark since: 2026-12-08 22:17 UTC (first run of the current streak)
- Job / step: `build` → `Test the page`
- Likely cause: Canceling since a higher priority waiting request for www-dev exists

<details><summary>End of the job log</summary>

```
   |
help: use `let _ = ...` to ignore the expression or result
   |
39 -             drop(transferred);
39 +             let _ = transferred;
   |
   Compiling rune-spell v0.0.1 (/home/runner/work/rune/rune/crates/rune-spell)
##[error]The operation was canceled.
```

</details>

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48302646090 — dark (conclusion: `cancelled`), 2026-12-09 12:32 UTC
- Dark since: 2026-12-09 00:12 UTC (first run of the current streak)
- Job / step: `check` → `Check Linux Wayland-only (x11 off)`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
    |
465 |     pub fn max_len(mut self, n: usize) -> Self {
    |                    ----^^^^
    |                    |
    |                    help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` (part of `#[warn(unused)]`) on by default
##[error]The operation was canceled.
```

</details>

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48247671467 — dark (conclusion: `failure`), 2026-12-09 06:55 UTC
- Dark since: 2026-12-09 06:55 UTC (first run of the current streak)
- Job / step: `test` → `Run cargo test -p rune -p rune-core -p rune-paint -p rune-preview -p rune-edit -p rune-gpu -p rune-image -p rune-media -p rune-spell -p rune-text -p rune-headless -p rune-mermaid -p rune-kit --features rune/test-gpu-counters,rune-gpu/test-gpu-counters,rune-kit/markdown,rune-kit/mermaid --no-fail-fast`
- Likely cause: error: 7 targets failed:

<details><summary>End of the job log</summary>

```
    `-p rune --lib`
    `-p rune-core --lib`
    `-p rune-headless --lib`
    `-p rune-kit --lib`
    `-p rune-kit --test rest_memory`
    `-p rune-text --lib`
    `-p rune --doc`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
