<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9663 · **Generated:** 2026-12-07T00:56:25.347Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("CI Rust", "CI E2E", "CI Focused PR", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47669439039 — dark (conclusion: `failure`), 2026-12-06 15:51 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (macos-26)` → `Run tests`
- Likely cause: [rust:test:ci] ERROR task failed

<details><summary>End of the job log</summary>

```
Filesystem      Size    Used   Avail Capacity iused ifree %iused  Mounted on
/dev/disk2s5   320Gi   221Gi    76Gi    75%    2.1M  800M    0%   /System/Volumes/Data
Cargo environment:
cargo 1.100.0 (3acc79c0c 2026-11-05)
rustc 1.100.0 (0ef1bc386 2026-11-09)
Finished in 9358.73s
[rust:test:ci] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47696134959 — dark (conclusion: `failure`), 2026-12-06 20:12 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (zig)` → `Run e2e tests`
- Likely cause: [zig:e2e] ERROR task failed

<details><summary>End of the job log</summary>

```
[zig] +- run test validator_management_test transitive failure
[zig]    +- compile test validator_management_test debug native failure
[zig]    +- run test url_test (+2 more reused dependencies)
[zig]
ERROR test failed: zig — Command failed: bash scripts/e2e/run-with-mock-server.sh bash -c 'cd e2e/zig && for dir in docx html json pdf text xlsx images; do test -L $dir || ln -sf ../../test_documents/$dir $dir; done && …
ERROR Command failed: bash scripts/e2e/run-with-mock-server.sh bash -c 'cd e2e/zig && for dir in docx html json pdf text xlsx images; do test -L $dir || ln -sf ../../test_documents/$dir $dir; done && zig build test -Dff…
[zig:e2e] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47696134977 — dark (conclusion: `failure`), 2026-12-06 20:12 UTC
- Dark since: 2026-12-06 12:26 UTC (first run of the current streak)
- Job / step: `Focused pdf-regression-pages` → `Run exact regression tests`
- Likely cause: [rust:test:focused-pr] ERROR task failed

<details><summary>End of the job log</summary>

```
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
failures:
    regression_pages_match_their_markdown_snapshots
test result: FAILED. 24 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 14.53s
error: test failed, to rerun pass `-p xberg --test pdf_regression_pages`
Finished in 106.64s
[rust:test:focused-pr] ERROR task failed
##[error]Process completed with exit code 101.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47696135459 — dark (conclusion: `failure`), 2026-12-06 20:12 UTC
- Dark since: 2026-12-06 20:12 UTC (first run of the current streak)
- Job / step: `Alef-generated bindings freshness` → `Verify alef-generated bindings are current`
- Likely cause: [alef:verify] ERROR task failed

<details><summary>End of the job log</summary>

```
      of which 324 are excluded from those headings by `[crates.verify].ignore_ephemeral` (declared ephemeral and never committed; still counted in the 347 above)
    17 declared user-owned by `[workspace.ownership] user_owned` in alef.toml: not written, stamped or content-checked. Remove the pattern to hand a path back to alef (-vv lists them)
  tree walk: 10901 file(s) opened, 974 never examined (name and extension outside the ownership walk's scan set, or not readable as text)
Crates whose generation inputs (Rust sources or alef.toml) changed since their last successful `alef generate`/`alef all` run (rerun to see which files, if any, actually changed):
  xberg
ERROR generated bindings, versions, or snippet coverage are out of date
[alef:verify] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
