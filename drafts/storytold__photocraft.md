<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 84969 · **Generated:** 2026-12-18T06:41:44.184Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("FreeBSD", "Perf (nightly)", "CI", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/50209169540 — dark (conclusion: `failure`), 2026-12-18 02:24 UTC
- Dark since: 2026-12-05 02:26 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
test spill::tests::an_unreadable_tile_reads_zeros_without_allocating ... ok
test spill::tests::failed_read_retains_backing_and_blocks_commit_until_repaired ... ok
test spill::tests::scratch_growth_preserves_the_larger_of_one_gib_or_five_percent ... ok
test spill::tests::placeholders_of_an_unreadable_tile_never_abort_on_allocation ... ok
error: test failed, to rerun pass `-p photocraft-raster --lib`
Caused by:
  process didn't exit successfully: `/var/tmp/craft-target/debug/build/photocraft-raster/0eb71f03a022b31e/out/photocraft_raster-0eb71f03a022b31e` (signal: 11, SIGSEGV: invalid memory reference)
##[error]Process completed with exit code 101.
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/50217374297 — dark (conclusion: `cancelled`), 2026-12-18 03:28 UTC
- Dark since: 2026-12-05 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling memory-stats v1.2.0
   Compiling photocraft-testkit v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/testkit)
   Compiling photocraft-engine-paint v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine-paint)
   Compiling photocraft-engine-vector v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine-vector)
   Compiling photocraft-engine v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/engine)
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=2bb73d8a200c75634e547460124e6ed1b280547f#2bb73d8a)
   Compiling wat v1.263.0
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/50215901419 — dark (conclusion: `failure`), 2026-12-18 03:16 UTC
- Dark since: 2026-12-16 11:46 UTC (first run of the current streak)
- Job / step: `gate / test 1/4 (artcraft-k8s-main)` → `Gate`
- Likely cause: skip  panic_hunt

<details><summary>End of the job log</summary>

```
  FAIL  test: cargo nextest run --profile ci --binaries-metadata /home/runner/_work/photocraft/photocraft/target/nextest-archive/target/nextest/binaries-metadata.json --cargo-metadata /home/runner/_work/photocraft/photo…
    test(=gpu::explicit_flags_override_environment) |
    test(=gpu::convert_and_run_honor_gpu_flag_and_preserve_stdout_protocol) |
    test(=gpu::batch_recovers_renderer_after_failed_item_and_preserves_gpu_policy) |
    test(=gpu::serve_gpu_preserves_clean_protocol_stdout_and_drains_diagnostics_to_stderr)
  ))) & (binary_id(=photocraft-cli) | binary_id(=photocraft-cli::it) | binary_id(=photocraft-compose::global_state) | binary_id(=photocraft-engine-paint) | binary_id(=photocraft-format) | binary_id(=photocraft-io::it) |…
  skip  panic_hunt
##[error]Process completed with exit code 1.
```

</details>

### PhotoCraft unsigned nightly (`.github/workflows/nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/49980372433 — dark (conclusion: `failure`), 2026-12-17 05:02 UTC
- Dark since: 2026-12-17 05:02 UTC (first run of the current streak)
- Job / step: `unsigned / build-macos` → `Prepare exact original-run identity without editing source`
- Likely cause: release-ref nightly refused: current triggering actor is not approved for manual runs or re-runs; never overwrite/delete/retry an existing tag or release

<details><summary>End of the job log</summary>

```
[command]/opt/homebrew/bin/git config --local --unset includeif.gitdir:/github/workspace/.nightly-tools/.git.path \/github\/runner_temp\/git\-credentials\-29237edc\-8e09\-4f6b\-8645\-2f37fb50afd5\.config
[command]/opt/homebrew/bin/git config --local --get-all includeif.gitdir:/github/workspace/.nightly-tools/.git/worktrees/*.path
/github/runner_temp/git-credentials-29237edc-8e09-4f6b-8645-2f37fb50afd5.config
[command]/opt/homebrew/bin/git config --local --unset includeif.gitdir:/github/workspace/.nightly-tools/.git/worktrees/*.path \/github\/runner_temp\/git\-credentials\-29237edc\-8e09\-4f6b\-8645\-2f37fb50afd5\.config
[command]/opt/homebrew/bin/git submodule foreach --recursive git config --local --show-origin --name-only --get-regexp remote.origin.url
Removing credentials config '/Users/runner/work/_temp/git-credentials-29237edc-8e09-4f6b-8645-2f37fb50afd5.config'
release-ref nightly refused: current triggering actor is not approved for manual runs or re-runs; never overwrite/delete/retry an existing tag or release
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
