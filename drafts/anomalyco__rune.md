<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10014 · **Generated:** 2026-12-09T00:54:53.033Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("www", "check", "ios")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48198284195 — dark (conclusion: `cancelled`), 2026-12-09 00:41 UTC
- Dark since: 2026-12-08 22:17 UTC (first run of the current streak)
- Job / step: `build` → `Test the page`
- Likely cause: Canceling since a higher priority waiting request for www-dev exists

<details><summary>End of the job log</summary>

```
3 | use std::cell::{Cell, RefCell};
  |                       ^^^^^^^
warning: unused import: `RefCell`
 --> crates/rune-kit/src/swipe_row.rs:8:23
  |
8 | use std::cell::{Cell, RefCell};
  |                       ^^^^^^^
##[error]The operation was canceled.
```

</details>

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48198284365 — dark (conclusion: `cancelled`), 2026-12-09 00:41 UTC
- Dark since: 2026-12-09 00:12 UTC (first run of the current streak)
- Job / step: `check` → `Check test-support feature`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
    = note: `SnapEvent` has derived impls for the traits `Debug` and `Clone`, but these are intentionally ignored during dead code analysis
warning: constant `UNSUPPORTED_PLATFORM_ERROR` is never used
  --> crates/rune/src/tooling/inspect_socket.rs:46:18
   |
46 | pub(crate) const UNSUPPORTED_PLATFORM_ERROR: &str =
   |                  ^^^^^^^^^^^^^^^^^^^^^^^^^^
warning: `rune` (lib) generated 13 warnings (run `cargo fix --lib -p rune` to apply 4 suggestions)
##[error]The operation was canceled.
```

</details>

### ios (`.github/workflows/ios.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48198284072 — dark (conclusion: `cancelled`), 2026-12-09 00:41 UTC
- Dark since: 2026-12-09 00:32 UTC (first run of the current streak)
- Job / step: `ios` → `Check iOS device target (aarch64-apple-ios)`
- Likely cause: Canceling since a higher priority waiting request for ios-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
    Checking rune-spell v0.0.1 (/Users/runner/work/rune/rune/crates/rune-spell)
    Checking wgpu-naga-bridge v30.0.1
warning: `rune-text` (lib) generated 1 warning (run `cargo fix --lib -p rune-text` to apply 1 suggestion)
    Checking rune-edit v0.0.1 (/Users/runner/work/rune/rune/crates/rune-edit)
    Checking wgpu-core-deps-apple v30.0.1
    Checking wgpu-core v30.0.1
    Checking wgpu v30.0.1
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
