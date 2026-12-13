<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10483 · **Generated:** 2026-12-13T12:43:40.955Z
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

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49109667148 — dark (conclusion: `cancelled`), 2026-12-13 12:29 UTC
- Dark since: 2026-12-11 15:49 UTC (first run of the current streak)
- Job / step: `check` → `Check lean rune-kit-core (studio off) and no-default-features facade`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
172 | |         }
    | |_________- any code following this `match` expression is unreachable, as all arms diverge
...
176 |       Ok(())
    |       ^^^^^^ unreachable expression
    |
    = note: `#[warn(unreachable_code)]` (part of `#[warn(unused)]`) on by default
##[error]The operation was canceled.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49109667234 — dark (conclusion: `cancelled`), 2026-12-13 12:29 UTC
- Dark since: 2026-12-12 07:59 UTC (first run of the current streak)
- Job / step: `build` → `Test the page`
- Likely cause: Canceling since a higher priority waiting request for www-dev exists

<details><summary>End of the job log</summary>

```
   Compiling object v0.39.1
   Compiling presser v0.3.1
   Compiling gpu-allocator v0.28.0
   Compiling parking_lot v0.12.5
   Compiling icu_locale_fallback v2.3.0
   Compiling icu_properties v2.3.0
   Compiling wgpu-naga-bridge v30.0.1
##[error]The operation was canceled.
```

</details>

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49109667213 — dark (conclusion: `cancelled`), 2026-12-13 12:29 UTC
- Dark since: 2026-12-13 00:42 UTC (first run of the current streak)
- Job / step: `clippy` → `Run cargo clippy --workspace --all-targets`
- Likely cause: Canceling since a higher priority waiting request for clippy-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
    |
299 |         let Some(mut guard) = frame::DrawGuard::enter(self) else { return };
    |                  ----^^^^^
    |                  |
    |                  help: remove this `mut`
    |
    = note: `#[warn(unused_mut)]` (part of `#[warn(unused)]`) on by default
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
