<!-- dark-draft: tonhowtf/omniget -->
<!-- draft-state: ready -->
# Upstream issue draft: tonhowtf/omniget

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tonhowtf/omniget/issues/new
- **Stars:** 14990 · **Generated:** 2026-12-17T18:36:26.750Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Fuzz" workflow failing on main since 2026-12-09
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Fuzz** workflow (`.github/workflows/fuzz.yml`) on `main` has been failing since 2026-12-09. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/tonhowtf/omniget/actions/runs/49720767002 — dark (conclusion: `failure`), 2026-12-16 04:45 UTC
- Dark since: 2026-12-09 04:48 UTC (first run of the current streak)
- Job / step: `cargo-fuzz` → `Run every target`
- Likely cause: Error: failed to build fuzz script: RUSTFLAGS=" -Cpasses=sancov-module -Cllvm-args=-sanitizer-coverage-level=4 -Cllvm-args=-sanitizer-coverage-inline-8bit-counters -Cllvm-args=-sanitizer-coverage-pc-table -Cllvm-args=-s…

<details><summary>End of the job log</summary>

```
 --> fuzz_targets/icy_block.rs:4:25
  |
4 | use omniget_core::core::music::icy::parse_block;
  |                         ^^^^^ could not find `music` in `core`
For more information about this error, try `rustc --explain E0433`.
error: could not compile `omniget-fuzz` (bin "icy_block") due to 1 previous error
Error: failed to build fuzz script: RUSTFLAGS=" -Cpasses=sancov-module -Cllvm-args=-sanitizer-coverage-level=4 -Cllvm-args=-sanitizer-coverage-inline-8bit-counters -Cllvm-args=-sanitizer-coverage-pc-table -Cllvm-args=-s…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining omniget!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
