<!-- dark-draft: HuhDept/WinRust -->
<!-- draft-state: ready -->
# Upstream issue draft: HuhDept/WinRust

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/HuhDept/WinRust/issues/new
- **Stars:** 14848 · **Generated:** 2026-12-26T00:48:44.983Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "build" workflow failing on main since 2026-12-26
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **build** workflow (`.github/workflows/build.yml`) on `main` has been failing since 2026-12-26. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/HuhDept/WinRust/actions/runs/51871463807 — dark (conclusion: `failure`), 2026-12-26 00:33 UTC
- Dark since: 2026-12-26 00:28 UTC (first run of the current streak)
- Job / step: `build` → `Clippy and tests`
- Likely cause: check: FAILED in D:\a\WinRust\WinRust

<details><summary>End of the job log</summary>

```
    |         ^^^^^^^^^^^^^^^^^^^^^^^^^^
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.100.0/index.html#match_overlapping_arm
    = note: `-D clippy::match-overlapping-arm` implied by `-D warnings`
    = help: to override `-D warnings` add `#[allow(clippy::match_overlapping_arm)]`
error: could not compile `rust-settings` (bin "rust-settings") due to 1 previous error
warning: build failed, waiting for other jobs to finish...
check: FAILED in D:\a\WinRust\WinRust
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining WinRust!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
