<!-- dark-draft: larpcity/larp -->
<!-- draft-state: ready -->
# Upstream issue draft: larpcity/larp

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/larpcity/larp/issues/new
- **Stars:** 14170 · **Generated:** 2026-12-10T01:02:44.760Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Radicle P2P Mirror")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/larpcity/larp/actions/runs/48443355897 — dark (conclusion: `cancelled`), 2026-12-10 00:51 UTC
- Dark since: 2026-12-09 18:14 UTC (first run of the current streak)
- Job / step: `Windows Build & Tests` → `Run workspace unit tests`
- Likely cause: Canceling since a higher priority waiting request for ci-CI-refs/heads/main exists

<details><summary>End of the job log</summary>

```
test xma::tests::noise_packets_walk_and_decode ... ok
test xma::tests::the_frame_after_continuation_packets_starts_in_the_next_packet_with_frames ... ok
test xma::tests::vlc_tables_match_prefix_binary_search ... ok
test xma::tests::walks_saved_streams ... ignored, needs streams outside the repository
test xma::tests::xma_throughput ... ignored, benchmark
test xma::tests::tabled_imdct_gives_the_same_bits ... ok
test texture::tests::detile_and_tile_match_offset_across_2d_swizzles_sizes_and_mips ... ok
##[error]The operation was canceled.
```

</details>

### Radicle P2P Mirror (`.github/workflows/radicle-mirror.yml`)

- Latest run on `main`: https://github.com/larpcity/larp/actions/runs/48443053034 — dark (conclusion: `cancelled`), 2026-12-10 00:48 UTC
- Dark since: 2026-12-10 00:40 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining larp!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
