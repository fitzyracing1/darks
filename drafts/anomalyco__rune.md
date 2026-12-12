<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10422 · **Generated:** 2026-12-12T18:39:36.010Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("check", "www", "ios")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49008302972 — dark (conclusion: `cancelled`), 2026-12-12 18:10 UTC
- Dark since: 2026-12-11 15:49 UTC (first run of the current streak)
- Job / step: `check` → `Test rune-psychoscript feature matrix (no-compiler, compiler-only, stripped .psbc)`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
   --> crates/rune/src/runtime/input/action.rs:186:5
    |
 28 | pub(in crate::runtime) enum Action {
    |                             ------ variant in this enum
...
186 |     HostBlur(Option<crate::FocusExit>),
    |     ^^^^^^^^
##[error]The operation was canceled.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49008295581 — dark (conclusion: `cancelled`), 2026-12-12 18:10 UTC
- Dark since: 2026-12-12 07:59 UTC (first run of the current streak)
- Likely cause: run cancelled

### ios (`.github/workflows/ios.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49008295610 — dark (conclusion: `cancelled`), 2026-12-12 18:10 UTC
- Dark since: 2026-12-12 17:29 UTC (first run of the current streak)
- Job / step: `ios`
- Likely cause: Canceling since a higher priority waiting request for ios-refs/heads/dev exists

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
