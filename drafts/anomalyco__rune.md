<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 15281 · **Generated:** 2026-12-29T12:42:13.188Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- macOS tests (`.github/workflows/macos-tests.yml`): [issue #13501](https://github.com/anomalyco/rune/issues/13501) "macOS tests: 143 failures on dev, 48 traced to three changes and most others dated"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("Linux and Windows tests", "wasm size")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52498217706 — dark (conclusion: `failure`), 2026-12-29 10:10 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 2b (rune-core-suite)` → `Run Shard 2b rune unit and integration tests (lavapipe)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.214s] (7623/7635) rune::stationary_fold_paint_stability bottom_pinned_nested_growth_fold_text_stays_invariant_at_fractional_scales
        FAIL [   0.193s] (7624/7635) rune::stationary_fold_paint_stability bottom_pinned_reversing_fold_and_empty_body_keep_zero_subpixel_drift
        FAIL [   0.020s] (7625/7635) rune::stationary_fold_paint_stability detached_keep_on_screen_sticky_header_glyphs_stay_invariant_through_settle_and_reopen
        FAIL [   0.190s] (7627/7635) rune::stationary_fold_paint_stability bottom_pinned_vertical_fold_inline_image_keeps_horizontal_and_vertical_snap
        FAIL [   0.016s] (7628/7635) rune::stationary_fold_paint_stability horizontal_scroll_inline_image_glides_subpixel_on_x_and_keeps_y_snapped
        FAIL [   0.168s] (7629/7635) rune::stationary_fold_paint_stability rounded_and_feathered_folds_preserve_interior_without_bleeding_shared_edge
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### wasm size (`.github/workflows/wasm-size.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52466112274 — dark (conclusion: `failure`), 2026-12-29 06:39 UTC
- Dark since: 2026-12-29 06:39 UTC (first run of the current streak)
- Job / step: `kit-gallery wasm size ratchet` → `Check per-crate and per-module wasm size ratchet`
- Likely cause: Wasm size ratchet: FAIL (baseline: perf/wasm-size-baseline.json, threshold: max(2%, 16,384 B))

<details><summary>End of the job log</summary>

```
   Compiling spell-wasm v0.1.0 (/home/runner/work/rune/rune/tools/spell-wasm)
    Finished `release` profile [optimized] target(s) in 2.90s
Built release in 493 s. Static folder: /home/runner/work/_temp/kit-gallery-web
Wasm size ratchet: FAIL (baseline: perf/wasm-size-baseline.json, threshold: max(2%, 16,384 B))
Regressions (1):
  crate:rune_media_av: 15,647 -> 109,352 B (+93,705 B / +91.5 KiB, +598.9%; limit ±16,384 B)
If this growth is intentional, refresh perf/wasm-size-baseline.json with --update in the same PR.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
