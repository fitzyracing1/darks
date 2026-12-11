<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10244 · **Generated:** 2026-12-11T01:00:55.349Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on dev ("www", "check", "ios", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48684332502 — dark (conclusion: `cancelled`), 2026-12-11 00:45 UTC
- Dark since: 2026-12-08 22:17 UTC (first run of the current streak)
- Job / step: `build`
- Likely cause: Canceling since a higher priority waiting request for www-dev exists

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48684346384 — dark (conclusion: `failure`), 2026-12-11 00:45 UTC
- Dark since: 2026-12-10 06:10 UTC (first run of the current streak)
- Job / step: `check` → `Check hot feature`
- Likely cause: error: could not compile 'rune' (lib test) due to 10 previous errors; 8 warnings emitted

<details><summary>End of the job log</summary>

```
    |             ^ help: if this is intentional, prefix it with an underscore: `_s`
    |
    = note: `#[warn(unused_variables)]` (part of `#[warn(unused)]`) on by default
Some errors have detailed explanations: E0560, E0616.
For more information about an error, try `rustc --explain E0560`.
warning: `rune` (lib test) generated 8 warnings (4 duplicates)
error: could not compile `rune` (lib test) due to 10 previous errors; 8 warnings emitted
##[error]Process completed with exit code 101.
```

</details>

### ios (`.github/workflows/ios.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48684332333 — dark (conclusion: `cancelled`), 2026-12-11 00:45 UTC
- Dark since: 2026-12-10 06:39 UTC (first run of the current streak)
- Job / step: `ios`
- Likely cause: Canceling since a higher priority waiting request for ios-refs/heads/dev exists

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48684346197 — dark (conclusion: `failure`), 2026-12-11 00:45 UTC
- Dark since: 2026-12-10 12:37 UTC (first run of the current streak)
- Job / step: `clippy` → `Run cargo clippy --workspace --all-targets`
- Likely cause: error: could not compile 'rune' (lib test) due to 10 previous errors; 8 warnings emitted

<details><summary>End of the job log</summary>

```
    |             ^ help: if this is intentional, prefix it with an underscore: `_s`
    |
    = note: `#[warn(unused_variables)]` (part of `#[warn(unused)]`) on by default
Some errors have detailed explanations: E0560, E0616.
For more information about an error, try `rustc --explain E0560`.
warning: `rune` (lib test) generated 8 warnings (5 duplicates)
error: could not compile `rune` (lib test) due to 10 previous errors; 8 warnings emitted
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
