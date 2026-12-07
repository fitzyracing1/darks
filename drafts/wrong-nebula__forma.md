<!-- dark-draft: wrong-nebula/forma -->
<!-- draft-state: ready -->
# Upstream issue draft: wrong-nebula/forma

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/wrong-nebula/forma/issues/new
- **Stars:** 11242 · **Generated:** 2026-12-07T00:56:25.347Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/wrong-nebula/forma/actions/runs/47690507305 — dark (conclusion: `failure`), 2026-12-06 19:17 UTC
- Dark since: 2026-12-06 15:34 UTC (first run of the current streak)
- Job / step: `Rust tests` → `Run Clippy lints`
- Likely cause: error: could not compile 'forma-lang' (lib test) due to 1 previous error

<details><summary>End of the job log</summary>

```
    = help: consider using `expect()` to provide a better panic message
    = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.100.0/index.html#unwrap_used
    = note: `-D clippy::unwrap-used` implied by `-D warnings`
    = help: to override `-D warnings` add `#[allow(clippy::unwrap_used)]`
error: could not compile `forma-lang` (lib) due to 1 previous error
warning: build failed, waiting for other jobs to finish...
error: could not compile `forma-lang` (lib test) due to 1 previous error
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining forma!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
