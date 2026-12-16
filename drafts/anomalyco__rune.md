<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10869 · **Generated:** 2026-12-16T18:33:46.139Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("Linux and Windows tests", "macOS tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49842506060 — dark (conclusion: `failure`), 2026-12-16 16:10 UTC
- Dark since: 2026-12-15 18:48 UTC (first run of the current streak)
- Job / step: `Windows — Shard 1 (foundation)` → `Run foundation crate tests (WARP)`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        FAIL [   0.017s] (4980/6279) rune-text fonts::system_fonts::keyboard_tests::monospace_only_symbol_fallback_does_not_loop_or_load_math
        FAIL [   0.029s] (5593/6279) rune-text paragraphs::lazy_burst_tests::ime_preedit_lifecycle_retains_filled_paragraphs_and_snapshot_before_refill
        FAIL [   0.031s] (5644/6279) rune-text paragraphs::settled_cost_tests::settled_splice_ime_preedit_and_commit_large_doc_zero_scans
        FAIL [   0.020s] (5652/6279) rune-text paragraphs::settled_ime_tests::settled_reconversion_multiline_selection_crlf_bidi_and_layout_spans_parity
        FAIL [   0.029s] (5653/6279) rune-text paragraphs::settled_ime_tests::settled_direct_layout_ime_preedit_lifecycle_preserves_shaped_paragraphs_without_content_copy
        FAIL [   0.050s] (6261/6279) rune-window win32::wndproc_tests::wm_paint_while_buffering_validates_without_rearming_until_handler_exits
error: test run failed
##[error]Process completed with exit code 1.
```

</details>

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49867295249 — dark (conclusion: `cancelled`), 2026-12-16 18:05 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
