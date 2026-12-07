<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 13303 · **Generated:** 2026-12-07T18:41:48.851Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Nightly")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/47853143712 — dark (conclusion: `failure`), 2026-12-07 15:21 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Job / step: `Rust (windows-latest)` → `Run cargo nextest run --workspace --no-fail-fast`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.325s] (7647/7649) openidea::export_bindings export_bindings
        PASS [  29.824s] (7648/7649) ide-vfs watch::tests::pending_compaction_matches_uncompressed_change_sequences
        PASS [  49.955s] (7649/7649) ide-vcs::patch_user_config patches_and_shelves_do_not_depend_on_the_user_s_git_config
────────────
     Summary [ 919.715s] 7649 tests run: 7648 passed (4 slow), 1 failed, 275 skipped
        FAIL [   2.994s] (3353/7649) ide-host::integration trust_vcs_sweep::restricted_vcs_commands_run_no_program_of_the_repository
error: test run failed
##[error]Process completed with exit code 1.
```

</details>

### Nightly (`.github/workflows/nightly.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/47683718943 — dark (conclusion: `cancelled`), 2026-12-06 18:11 UTC
- Dark since: 2026-12-06 18:11 UTC (first run of the current streak)
- Job / step: `release / binaries / Build (macOS arm64)` → `Build (signed)`
- Likely cause: The run was canceled by @l0ng-ai.

<details><summary>End of the job log</summary>

```
   Compiling ide-fonts v0.1.58-nightly.20261206 (/Users/runner/work/openidea/openidea/crates/ide-fonts)
   Compiling ide-host v0.1.58-nightly.20261206 (/Users/runner/work/openidea/openidea/crates/ide-host)
   Compiling ide-profiler v0.1.58-nightly.20261206 (/Users/runner/work/openidea/openidea/crates/ide-profiler)
   Compiling tauri-plugin-single-instance v2.5.4
   Compiling ide-cli v0.1.58-nightly.20261206 (/Users/runner/work/openidea/openidea/crates/ide-cli)
   Compiling ide-drag-out v0.1.58-nightly.20261206 (/Users/runner/work/openidea/openidea/crates/ide-drag-out)
   Compiling ide-clipboard v0.1.58-nightly.20261206 (/Users/runner/work/openidea/openidea/crates/ide-clipboard)
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
