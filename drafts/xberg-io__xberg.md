<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9654 · **Generated:** 2026-12-03T12:53:43.056Z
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47073912156 — dark (conclusion: `failure`), 2026-12-03 09:13 UTC
- Dark since: 2026-12-02 06:45 UTC (first run of the current streak)
- Job / step: `Alef-generated bindings freshness` → `Verify alef-generated bindings are current`
- Likely cause: [alef:verify] ERROR task failed

<details><summary>End of the job log</summary>

```
  /home/runner/work/xberg/xberg/crates/xberg-php/Cargo.toml
  /home/runner/work/xberg/xberg/crates/xberg-py/Cargo.toml
  /home/runner/work/xberg/xberg/packages/swift/rust/Cargo.toml
Crates whose generation inputs (Rust sources or alef.toml) changed since their last successful `alef generate`/`alef all` run (rerun to see which files, if any, actually changed):
  xberg
ERROR generated bindings, versions, or snippet coverage are out of date
[alef:verify] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47073911429 — dark (conclusion: `failure`), 2026-12-03 09:13 UTC
- Dark since: 2026-12-02 13:54 UTC (first run of the current streak)
- Job / step: `Shipped license graphs` → `Check the third-party notice bundle is current`
- Likely cause: /home/runner/work/xberg/xberg/THIRD_PARTY_LICENSES.md is stale at line 14:

<details><summary>End of the job log</summary>

```
ok   xberg-swift (default): 0 errors, 74 warnings, 884 licenses accepted
ok   xberg-dart (default): 0 errors, 79 warnings, 884 licenses accepted
ok   xberg_nif (default): 0 errors, 65 warnings, 846 licenses accepted
ok   xberg-rb (default): 0 errors, 67 warnings, 856 licenses accepted
ok   xberg-cli --features mcp,mcp-http,api (windows no-heic): 0 errors, 61 warnings, 706 licenses accepted
checked 13 graphs; 14 license exceptions, each matched by at least one graph
[notices:check] $ python3 scripts/ci/generate-notices.py --check
##[error]/home/runner/work/xberg/xberg/THIRD_PARTY_LICENSES.md is stale at line 14:
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47073911432 — dark (conclusion: `failure`), 2026-12-03 09:13 UTC
- Dark since: 2026-12-03 09:13 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build and stage Java binding`
- Likely cause: [integrations:ci:build:java-binding] ERROR task failed

<details><summary>End of the job log</summary>

```
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/PluginResolutionException
[integrations:ci:build:java-binding] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
