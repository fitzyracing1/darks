<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10663 · **Generated:** 2026-12-15T00:58:23.627Z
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

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49431811481 — dark (conclusion: `cancelled`), 2026-12-15 00:44 UTC
- Dark since: 2026-12-11 15:49 UTC (first run of the current streak)
- Job / step: `motion-check` → `Motion stability and gate tests`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
   Compiling zerocopy-derive v0.8.63
   Compiling gethostname v1.1.0
   Compiling version_check v0.9.5
   Compiling getrandom v0.3.4
   Compiling rune-paint v0.0.1 (/home/runner/work/rune/rune/crates/rune-paint)
   Compiling smithay-client-toolkit v0.19.2
   Compiling rune-justify v0.1.0 (/home/runner/work/rune/rune/crates/rune-justify)
##[error]The operation was canceled.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49431811443 — dark (conclusion: `cancelled`), 2026-12-15 00:44 UTC
- Dark since: 2026-12-14 01:11 UTC (first run of the current streak)
- Job / step: `build` → `Test the page`
- Likely cause: Canceling since a higher priority waiting request for www-dev exists

<details><summary>End of the job log</summary>

```
   Compiling dpi v0.1.2
   Compiling accesskit v0.25.2
   Compiling rune-taffy v0.0.1 (/home/runner/work/rune/rune/crates/rune-taffy)
   Compiling rune-highlights v0.0.1 (/home/runner/work/rune/rune/crates/rune-highlights)
   Compiling rune-spell v0.0.1 (/home/runner/work/rune/rune/crates/rune-spell)
   Compiling rune-preview v0.0.1 (/home/runner/work/rune/rune/crates/rune-preview)
   Compiling rune-kit-core v0.0.1 (/home/runner/work/rune/rune/crates/rune-kit-core)
##[error]The operation was canceled.
```

</details>

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49431811556 — dark (conclusion: `cancelled`), 2026-12-15 00:44 UTC
- Dark since: 2026-12-14 06:14 UTC (first run of the current streak)
- Job / step: `clippy` → `Run cargo clippy --workspace --all-targets`
- Likely cause: Canceling since a higher priority waiting request for clippy-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
   --> crates/rune-text/src/paragraphs/lazy_splice_tests.rs:414:9
    |
414 |         many_doc.insert_str(at, "X");
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^ help: consider using `insert` with a character literal: `many_doc.insert(at, 'X')`
    |
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.99.0/index.html#single_char_add_str
warning: `rune-text` (lib test) generated 15 warnings (3 duplicates) (run `cargo clippy --fix --lib -p rune-text --tests -- ` to apply 4 suggestions)
##[error]The operation was canceled.
```

</details>

### ios (`.github/workflows/ios.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49431811499 — dark (conclusion: `cancelled`), 2026-12-15 00:44 UTC
- Dark since: 2026-12-15 00:18 UTC (first run of the current streak)
- Job / step: `ios`
- Likely cause: Canceling since a higher priority waiting request for ios-refs/heads/dev exists

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
