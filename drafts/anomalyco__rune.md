<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10893 · **Generated:** 2026-12-17T00:49:18.339Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on dev ("macOS tests", "site", "check", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49916331684 — dark (conclusion: `failure`), 2026-12-16 22:04 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 3 (kit-and-web-apps)` → `Run rune-kit, rune-headless, rune-mermaid, rune-www, and kit-gallery tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.282s] (3677/3678) rune-www tests::every_breakpoint_builds_the_same_tree
        PASS [   1.667s] (3678/3678) rune-mermaid canvas::parts::tests::routes_keep_their_labels_and_ports_through_both_turns
────────────
     Summary [  32.106s] 3678 tests run: 3676 passed, 2 failed, 7 skipped
        FAIL [   0.105s] (1348/3678) rune-kit-core code_editor::decoration_tests::code_editor_decorations_shift_across_ime_preedit_and_clear_when_masked_secure
        FAIL [   0.061s] (3018/3678) rune-kit-core shell::tab_strip::mutation_tests::nan_pointer_deltas_and_negative_scroll_max_never_bypass_slop_or_panic
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### site (`.github/workflows/site.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49926003872 — dark (conclusion: `failure`), 2026-12-16 22:55 UTC
- Dark since: 2026-12-16 22:55 UTC (first run of the current streak)
- Job / step: `deploy` → `Run bun run deploy:dev`
- Likely cause: at new ShellPromise (native:75:16) (native:75)

<details><summary>End of the job log</summary>

```
}
ShellError: Failed with exit code 1
 exitCode: 1,
   stdout: "\u001B[36mvite v8.1.3 \u001B[32mbuilding ssr environment for dev...\u001B[36m\u001B[39m\n\u001B[2K\rtransforming...✓ 5 modules transformed.\nrendering chunks...\ncomputing gzip size...\n.cloudflare/output/v0…
   stderr: "\u001B[31m✗\u001B[39m Build failed in 95ms\n\u001B[31merror during build:\n\u001B[31mBuild failed with 1 error:\n\n[plugin rune-snippets]\nError: snippet \"app-main\": examples/settings/src/main.rs: no line …
      at new ShellPromise (native:75:16)
      at BunShell (native:195:35)
##[error]
```

</details>

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49943029884 — dark (conclusion: `cancelled`), 2026-12-17 00:37 UTC
- Dark since: 2026-12-17 00:33 UTC (first run of the current streak)
- Job / step: `wasm-check` → `Check Web/Wasm core and guest targets`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
  Downloaded hashbrown v0.17.2
  Downloaded spellbook v0.4.2
    Checking hashbrown v0.17.2
    Checking foldhash v0.2.0
    Checking spellbook v0.4.2
    Checking spell-wasm v0.1.0 (/home/runner/work/rune/rune/tools/spell-wasm)
    Finished `dev` profile [unoptimized + debuginfo] target(s) in 0.72s
##[error]The operation was canceled.
```

</details>

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49943564227 — dark (conclusion: `cancelled`), 2026-12-17 00:40 UTC
- Dark since: 2026-12-17 00:40 UTC (first run of the current streak)
- Job / step: `clippy` → `Clippy workspace (all targets, no-deps)`
- Likely cause: Canceling since a higher priority waiting request for clippy-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
    Checking playground v0.0.1 (/home/runner/work/rune/rune/examples/playground)
    Checking gpu-compute v0.0.1 (/home/runner/work/rune/rune/examples/gpu-compute)
    Checking live-values v0.0.1 (/home/runner/work/rune/rune/examples/live-values)
    Checking rune-embed v0.0.1 (/home/runner/work/rune/rune/crates/rune-embed)
    Checking launch-floor v0.0.1 (/home/runner/work/rune/rune/examples/launch-floor)
    Checking glass-card v0.0.1 (/home/runner/work/rune/rune/examples/glass-card)
    Checking video-player v0.0.1 (/home/runner/work/rune/rune/examples/video-player)
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
