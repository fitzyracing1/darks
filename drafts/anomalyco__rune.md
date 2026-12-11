<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10349 · **Generated:** 2026-12-11T18:40:52.476Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on dev ("www", "check", "clippy", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48846184611 — dark (conclusion: `cancelled`), 2026-12-11 18:20 UTC
- Dark since: 2026-12-11 15:49 UTC (first run of the current streak)
- Job / step: `build` → `Test the page`
- Likely cause: Canceling since a higher priority waiting request for www-dev exists

<details><summary>End of the job log</summary>

```
test result: ok. 10 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.16s
     Running unittests src/main.rs (target/debug/deps/rune_www-9748db5a0cf81394)
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
   Doc-tests rune_www
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
##[error]The operation was canceled.
```

</details>

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48846184690 — dark (conclusion: `cancelled`), 2026-12-11 18:20 UTC
- Dark since: 2026-12-11 15:49 UTC (first run of the current streak)
- Job / step: `check` → `Check hot feature`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
    Checking wgpu-core v30.0.1
    Checking rune-edit v0.0.1 (/home/runner/work/rune/rune/crates/rune-edit)
    Checking rune-transfer v0.0.1 (/home/runner/work/rune/rune/crates/rune-transfer)
    Checking wgpu v30.0.1
    Checking rune-staging v0.0.1 (/home/runner/work/rune/rune/crates/rune-staging)
    Checking rune-gpu v0.0.1 (/home/runner/work/rune/rune/crates/rune-gpu)
    Checking rune-media v0.0.1 (/home/runner/work/rune/rune/crates/rune-media)
##[error]The operation was canceled.
```

</details>

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48846184658 — dark (conclusion: `cancelled`), 2026-12-11 18:20 UTC
- Dark since: 2026-12-11 17:37 UTC (first run of the current streak)
- Job / step: `clippy` → `Clippy rune-psychoscript feature matrix`
- Likely cause: Canceling since a higher priority waiting request for clippy-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
    Checking rune-edit v0.0.1 (/home/runner/work/rune/rune/crates/rune-edit)
    Checking rune-transfer v0.0.1 (/home/runner/work/rune/rune/crates/rune-transfer)
    Checking wgpu v30.0.1
    Checking rune-staging v0.0.1 (/home/runner/work/rune/rune/crates/rune-staging)
    Checking rune-gpu v0.0.1 (/home/runner/work/rune/rune/crates/rune-gpu)
    Checking rune-render v0.0.1 (/home/runner/work/rune/rune/crates/rune-render)
    Checking rune v0.0.1 (/home/runner/work/rune/rune/crates/rune)
##[error]The operation was canceled.
```

</details>

### ios (`.github/workflows/ios.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48846184675 — dark (conclusion: `cancelled`), 2026-12-11 18:20 UTC
- Dark since: 2026-12-11 17:37 UTC (first run of the current streak)
- Job / step: `ios`
- Likely cause: Canceling since a higher priority waiting request for ios-refs/heads/dev exists

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
