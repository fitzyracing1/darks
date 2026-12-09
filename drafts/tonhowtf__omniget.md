<!-- dark-draft: tonhowtf/omniget -->
<!-- draft-state: ready -->
# Upstream issue draft: tonhowtf/omniget

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/tonhowtf/omniget/issues/new
- **Stars:** 14890 · **Generated:** 2026-12-09T06:53:56.685Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("dead-code", "Fuzz")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### dead-code (`.github/workflows/dead-code.yml`)

- Latest run on `main`: https://github.com/tonhowtf/omniget/actions/runs/47788402736 — dark (conclusion: `failure`), 2026-12-07 09:17 UTC
- Dark since: 2026-11-23 09:17 UTC (first run of the current streak)
- Job / step: `scan` → `Unused files and dependencies (knip)`
- Likely cause: src/lib/icons/errors.test.ts

<details><summary>End of the job log</summary>

```
src/lib/transfer/helpers.test.ts
src/lib/tube/dash.test.ts
src/lib/tube/ui.svelte.test.ts
src/lib/visibility.test.ts
src/lib/web-bridge/index.test.ts
src/routes/(windows)/_kitchen-sink/page.test.ts
 ELIFECYCLE  Command failed with exit code 2.
##[error]Process completed with exit code 2.
```

</details>

### Fuzz (`.github/workflows/fuzz.yml`)

- Latest run on `main`: https://github.com/tonhowtf/omniget/actions/runs/48231293265 — dark (conclusion: `failure`), 2026-12-09 04:48 UTC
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
