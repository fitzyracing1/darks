<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 15159 · **Generated:** 2026-12-28T12:40:59.302Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "Linux and Windows tests", "wasm size")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52291350652 — dark (conclusion: `failure`), 2026-12-28 12:06 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 3 (kit-and-web-apps)` → `Run rune-kit, rune-headless, rune-mermaid, rune-www, kit-gallery, rune-fx, rune-knobs, rune-perf-monitor, rune-light, and rune-theme-opencode tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.038s] (2777/4849) rune-kit-core markdown::render::code::overflow::tests::display_math_eof_ordinal_shift_does_not_reuse_overflow_slot
        FAIL [   0.113s] (2989/4849) rune-kit-core markdown::table::window_tests::streaming_800_to_801_append_avoids_doc_clone_and_measures_o1
        FAIL [   0.077s] (3081/4849) rune-kit-core markdown::wrap_diff_tests::cjk_inline_code_chains_wrap_between_spans_and_keep_find_copy_and_streaming_clean
        FAIL [   0.406s] (3511/4849) rune-kit-core scroll_bar::motion_tests::bars_that_keep_their_springs_draw_the_same_frames
        FAIL [   0.040s] (3524/4849) rune-kit-core scroll_bar::tests::kept_prepend_projects_thumb_in_the_same_frame_without_retelling_observers
        FAIL [   0.034s] (3832/4849) rune-kit-core sortable::focus_and_return_tests::focusable_sortable_slots_and_lifted_virtual_container_draw_inset_kit_focus_ring
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52273249617 — dark (conclusion: `failure`), 2026-12-28 10:11 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 3 (kit-and-web-apps)` → `Run rune-kit, rune-headless, rune-mermaid, rune-www, kit-gallery, rune-fx, rune-knobs, rune-perf-monitor, rune-light, and rune-theme-opencode tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.590s] (2992/4850) rune-kit-core markdown::table::window_tests::streaming_800_to_801_append_avoids_doc_clone_and_measures_o1
        FAIL [   1.503s] (3487/4850) rune-kit-core scroll_bar::motion_tests::bars_that_keep_their_springs_draw_the_same_frames
        FAIL [   0.031s] (3524/4850) rune-kit-core scroll_bar::tests::kept_prepend_projects_thumb_in_the_same_frame_without_retelling_observers
        FAIL [   0.037s] (3829/4850) rune-kit-core sortable::focus_and_return_tests::focusable_sortable_slots_and_lifted_virtual_container_draw_inset_kit_focus_ring
        FAIL [   0.282s] (3946/4850) rune-kit-core swipe_row::tests::touch_partial_swipe_reveals_actions_and_switches_single_open_row
        FAIL [   0.262s] (4309/4850) rune-light::render targets::without_gi_nothing_gi_is_allocated_or_recorded
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### wasm size (`.github/workflows/wasm-size.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/52242336186 — dark (conclusion: `failure`), 2026-12-28 06:47 UTC
- Dark since: 2026-12-28 00:46 UTC (first run of the current streak)
- Job / step: `kit-gallery wasm size ratchet` → `Check per-crate and per-module wasm size ratchet`
- Likely cause: Wasm size ratchet: FAIL (baseline: perf/wasm-size-baseline.json, threshold: max(2%, 16,384 B))

<details><summary>End of the job log</summary>

```
  crate:rune_runtime_paint: 836,895 -> 887,307 B (+50,412 B / +49.2 KiB, +6.0%; limit ±16,737 B)
  crate:rune_paint: 117,492 -> 162,696 B (+45,204 B / +44.1 KiB, +38.5%; limit ±16,384 B)
  crate:rune_text: 1,280,179 -> 1,306,997 B (+26,818 B / +26.2 KiB, +2.1%; limit ±25,603 B)
  crate:hashbrown: 942,413 -> 961,464 B (+19,051 B / +18.6 KiB, +2.0%; limit ±18,848 B)
  crate:rune_render_fx: 231,949 -> 250,423 B (+18,474 B / +18.0 KiB, +8.0%; limit ±16,384 B)
  crate:rune_text_raster: 348,762 -> 365,656 B (+16,894 B / +16.5 KiB, +4.8%; limit ±16,384 B)
If this growth is intentional, refresh perf/wasm-size-baseline.json with --update in the same PR.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
