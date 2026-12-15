<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10740 · **Generated:** 2026-12-15T12:46:19.302Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on dev ("check", "www", "clippy", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49539934944 — dark (conclusion: `cancelled`), 2026-12-15 12:28 UTC
- Dark since: 2026-12-11 15:49 UTC (first run of the current streak)
- Job / step: `windows-check` → `Check lean rune-kit-core (studio off) and no-default-features facade`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
    |
 40 | pub(super) struct Inner {
    | ^^^^^^^^^^^^^^^^^^^^^^^
    = note: `#[warn(private_interfaces)]` on by default
warning: `rune-media` (lib) generated 1 warning
    Checking rune-render v0.0.1 (D:\a\rune\rune\crates\rune-render)
    Checking rune v0.0.1 (D:\a\rune\rune\crates\rune)
##[error]The operation was canceled.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49539934981 — dark (conclusion: `cancelled`), 2026-12-15 12:28 UTC
- Dark since: 2026-12-14 01:11 UTC (first run of the current streak)
- Job / step: `build` → `Test the page`
- Likely cause: Canceling since a higher priority waiting request for www-dev exists

<details><summary>End of the job log</summary>

```
warning: unused import: `rich`
 --> crates/rune-kit-core/src/code_editor/source.rs:7:32
  |
7 | use rune::{Direction, El, col, rich, text};
  |                                ^^^^
  |
  = note: `#[warn(unused_imports)]` (part of `#[warn(unused)]`) on by default
##[error]The operation was canceled.
```

</details>

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49539934881 — dark (conclusion: `cancelled`), 2026-12-15 12:28 UTC
- Dark since: 2026-12-14 06:14 UTC (first run of the current streak)
- Job / step: `clippy` → `Clippy lean rune-kit-core (studio disabled)`
- Likely cause: Canceling since a higher priority waiting request for clippy-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
...
347 |     pub(in crate::runtime::paint::retained) fn scrollport_subtree_digest(
    |                                                ^^^^^^^^^^^^^^^^^^^^^^^^^
warning: `rune` (lib) generated 11 warnings (run `cargo clippy --fix --lib -p rune -- --no-deps -D warnings` to apply 1 suggestion)
    Checking rune-headless v0.0.1 (/home/runner/work/rune/rune/crates/rune-headless)
    Checking rune-theme-opencode v0.0.1 (/home/runner/work/rune/rune/themes/opencode)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 1m 15s
##[error]The operation was canceled.
```

</details>

### ios (`.github/workflows/ios.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49539934904 — dark (conclusion: `cancelled`), 2026-12-15 12:28 UTC
- Dark since: 2026-12-15 00:18 UTC (first run of the current streak)
- Job / step: `ios`
- Likely cause: Canceling since a higher priority waiting request for ios-refs/heads/dev exists

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
