<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10633 · **Generated:** 2026-12-14T18:42:08.876Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("check", "www", "clippy")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49357427260 — dark (conclusion: `cancelled`), 2026-12-14 18:13 UTC
- Dark since: 2026-12-11 15:49 UTC (first run of the current streak)
- Job / step: `windows-check` → `Check lean rune-kit-core (studio off) and no-default-features facade`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
347 |     pub(in crate::runtime::paint::retained) fn scrollport_subtree_digest(
    |                                                ^^^^^^^^^^^^^^^^^^^^^^^^^
    |
    = note: `#[warn(dead_code)]` (part of `#[warn(unused)]`) on by default
warning: `rune` (lib) generated 2 warnings (run `cargo fix --lib -p rune` to apply 1 suggestion)
    Checking rune-mermaid v0.0.1 (D:\a\rune\rune\crates\rune-mermaid)
    Checking rune-headless v0.0.1 (D:\a\rune\rune\crates\rune-headless)
##[error]The operation was canceled.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49357427186 — dark (conclusion: `cancelled`), 2026-12-14 18:13 UTC
- Dark since: 2026-12-14 01:11 UTC (first run of the current streak)
- Job / step: `build` → `Test the page`
- Likely cause: Canceling since a higher priority waiting request for www-dev exists

<details><summary>End of the job log</summary>

```
    |
    = note: `#[warn(dead_code)]` (part of `#[warn(unused)]`) on by default
   Compiling rune-headless v0.0.1 (/home/runner/work/rune/rune/crates/rune-headless)
   Compiling rune-mermaid v0.0.1 (/home/runner/work/rune/rune/crates/rune-mermaid)
   Compiling rune-knobs v0.0.1 (/home/runner/work/rune/rune/crates/rune-knobs)
   Compiling rune-theme-opencode v0.0.1 (/home/runner/work/rune/rune/themes/opencode)
   Compiling rune-kit v0.0.1 (/home/runner/work/rune/rune/crates/rune-kit)
##[error]The operation was canceled.
```

</details>

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49357427221 — dark (conclusion: `cancelled`), 2026-12-14 18:13 UTC
- Dark since: 2026-12-14 06:14 UTC (first run of the current streak)
- Job / step: `clippy` → `Clippy rune-psychoscript feature matrix`
- Likely cause: Canceling since a higher priority waiting request for clippy-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
    | ^^^^^^^^^^^^
    = note: `#[warn(unused_attributes)]` (part of `#[warn(unused)]`) on by default
warning: unused import: `ScrollConfig`
  --> crates/rune/src/runtime/paint/retained/virtual_window.rs:14:41
   |
14 |     RetainedLayerId, RetainedLayerSpec, ScrollConfig, VirtualWindowCertificate,
   |                                         ^^^^^^^^^^^^
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
