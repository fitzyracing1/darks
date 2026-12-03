<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9652 · **Generated:** 2026-12-03T07:01:36.520Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("CI Rust", "CI Pdfium Scheduled", "CI Lint", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46989089853 — dark (conclusion: `failure`), 2026-12-02 22:51 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04)` → `Verify NLI qualification contracts and runtime`
- Likely cause: [nli:ci] ERROR task failed

<details><summary>End of the job log</summary>

```
Verified host Tesseract dynamic linking at runtime without vendor-cache access: api::live_engine_tests::clear_reaches_the_linked_native_implementation_without_initialization (1 passed)
Finished in 62.36s
[nli:ci] $ ~/work/xberg/xberg/mise-tasks/nli/ci.sh
    Updating crates.io index
error: cannot update the lock file /home/runner/work/xberg/xberg/tools/benchmark-harness/nli_qualification/Cargo.lock because --locked was passed to prevent this
help: to generate the lock file without accessing the network, remove the --locked flag and use --offline instead.
[nli:ci] ERROR task failed
##[error]Process completed with exit code 101.
```

</details>

### CI Pdfium Scheduled (`.github/workflows/ci-pdfium-scheduled.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46360207440 — dark (conclusion: `failure`), 2026-11-30 05:31 UTC
- Dark since: 2026-11-30 05:31 UTC (first run of the current streak)
- Job / step: `Pinned build (macos-26)` → `Test against the pinned build`
- Likely cause: [pdfium:test] ERROR task failed

<details><summary>End of the job log</summary>

```
  |
  = note: `#[warn(linker_messages)]` on by default
  = note: the `linker_messages` lint ignores `-D warnings`
error: `xberg` (lib test) generated 1 warning
error: warnings are denied by `build.warnings` configuration
Finished in 394.29s
[pdfium:test] ERROR task failed
##[error]Process completed with exit code 101.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46989089525 — dark (conclusion: `failure`), 2026-12-02 22:51 UTC
- Dark since: 2026-12-02 06:45 UTC (first run of the current streak)
- Job / step: `Alef-generated bindings freshness` → `Verify alef-generated bindings are current`
- Likely cause: [alef:verify] ERROR task failed

<details><summary>End of the job log</summary>

```
      of which 324 are excluded from those headings by `[crates.verify].ignore_ephemeral` (declared ephemeral and never committed; still counted in the 347 above)
    15 declared user-owned by `[workspace.ownership] user_owned` in alef.toml: not written, stamped or content-checked. Remove the pattern to hand a path back to alef (-vv lists them)
  tree walk: 10822 file(s) opened, 977 never examined (name and extension outside the ownership walk's scan set, or not readable as text)
Crates whose generation inputs (Rust sources or alef.toml) changed since their last successful `alef generate`/`alef all` run (rerun to see which files, if any, actually changed):
  xberg
ERROR generated bindings, versions, or snippet coverage are out of date
[alef:verify] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46989088749 — dark (conclusion: `failure`), 2026-12-02 22:51 UTC
- Dark since: 2026-12-02 07:29 UTC (first run of the current streak)
- Job / step: `E2E (csharp)` → `Run e2e tests`
- Likely cause: [csharp:e2e] ERROR task failed

<details><summary>End of the job log</summary>

```
[csharp]    at Xberg.BytesTransportTests.LayoutSelectionAcceptsPdfBytesWithoutMimeHint() in /home/runner/work/xberg/xberg/e2e/csharp/tests/BytesTransportTests.cs:line 148
[csharp] --- End of stack trace from previous location ---
[csharp]
[csharp] Failed!  - Failed:     1, Passed:   116, Skipped:     0, Total:   117, Duration: 4 s - Xberg.E2eTests.dll (net10.0)
ERROR test failed: csharp — Command failed: dotnet test e2e/csharp (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRIVATE_NETWORK, RUST_MIN_STACK)
ERROR Command failed: dotnet test e2e/csharp (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRIVATE_NETWORK, RUST_MIN_STACK)
[csharp:e2e] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46989088810 — dark (conclusion: `failure`), 2026-12-02 22:51 UTC
- Dark since: 2026-12-02 13:54 UTC (first run of the current streak)
- Job / step: `Shipped license graphs` → `Check every shipped graph against deny.toml`
- Likely cause: [rust:check:licenses] ERROR task failed

<details><summary>End of the job log</summary>

```
2026-12-02 23:11:41 [ERROR] failed to fetch crates:     Updating crates.io index
error: cannot update the lock file /home/runner/work/xberg/xberg/packages/elixir/native/xberg_nif/Cargo.lock because --locked was passed to prevent this
help: to generate the lock file without accessing the network, remove the --locked flag and use --offline instead.
2026-12-02 23:11:41 [ERROR] `cargo metadata` exited with an error:     Updating crates.io index
error: cannot update the lock file /home/runner/work/xberg/xberg/packages/elixir/native/xberg_nif/Cargo.lock because --locked was passed to prevent this
help: to generate the lock file without accessing the network, remove the --locked flag and use --offline instead.
[rust:check:licenses] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
