<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9696 · **Generated:** 2026-12-13T12:43:40.955Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 6 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +3 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49097529862 — dark (conclusion: `failure`), 2026-12-13 10:19 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Dynamic ONNX Runtime discovery` → `Test staged runtime through the production routes`
- Likely cause: associated functions 'current' and 'standing_in_for_root' are never used (crates/xberg/src/model_store.rs:36)

<details><summary>End of the job log</summary>

```
   Compiling memmap2 v0.9.12
   Compiling xberg-child-test v0.0.0 (/home/runner/work/xberg/xberg/crates/xberg/tests/support/child-process)
   Compiling jotdown v0.10.0
   Compiling jpeg-encoder v0.7.1
   Compiling hex v0.4.3
   Compiling dotenvy v0.15.7
error: method `is_registered` is never used
##[error]   --> crates/xberg/src/plugins/registry/renderer.rs:392:19
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49097447616 — dark (conclusion: `cancelled`), 2026-12-13 10:18 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49097447660 — dark (conclusion: `cancelled`), 2026-12-13 10:18 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Install system dependencies`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
##[start-action display=Install dependencies (macOS);id=__self.__run]
##[end-action id=__self.__run;outcome=skipped;conclusion=skipped;duration_ms=0]
##[start-action display=Detect Tesseract version (Linux);id=__self.detect-tesseract-linux]
##[notice]Detected version: 5.5.0
##[end-action id=__self.detect-tesseract-linux;outcome=success;conclusion=success;duration_ms=127]
##[start-action display=Cache Tesseract data (Linux);id=__self.cache-tesseract-linux]
Cache hit for: tesseract-linux-X64-v5-5.5.0
##[error]The operation was canceled.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49097530115 — dark (conclusion: `failure`), 2026-12-13 10:19 UTC
- Dark since: 2026-12-13 09:50 UTC (first run of the current streak)
- Job / step: `Alef-generated bindings freshness` → `Verify alef-generated bindings are current`
- Likely cause: [alef:verify] ERROR task failed

<details><summary>End of the job log</summary>

```
    17 declared user-owned by `[workspace.ownership] user_owned` in alef.toml: not written, stamped or content-checked. Remove the pattern to hand a path back to alef (-vv lists them)
  tree walk: 11057 file(s) opened, 993 never examined (name and extension outside the ownership walk's scan set, or not readable as text)
Crates whose generation inputs (Rust sources or alef.toml) changed since their last successful `alef generate`/`alef all` run (rerun to see which files, if any, actually changed):
  xberg
Generated files drifted from a fresh render detected (this run's backends would emit different content than the owned bytes on disk -- rerun the owning stage, e.g. `alef generate`/`alef all`/`alef docs`, to refresh it):
  /home/runner/work/xberg/xberg/crates/xberg-ffi/cbindgen.toml
[alef:verify] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49097529821 — dark (conclusion: `failure`), 2026-12-13 10:19 UTC
- Dark since: 2026-12-13 09:50 UTC (first run of the current streak)
- Job / step: `Android cargo check (arm64-v8a)` → `cargo ndk check xberg-dart`
- Likely cause: cannot find value 'AT_EACCESS' in crate 'libc' (crates/xberg/src/model_store.rs:84)

<details><summary>End of the job log</summary>

```
    Checking xet-client v1.8.2
    Checking xet-data v1.8.2
    Checking hf-xet v1.8.2
    Checking hf-hub v1.0.0
    Checking sceptre v0.10.5
warning: ignoring -C extra-filename flag due to -o flag
error[E0425]: cannot find value `AT_EACCESS` in crate `libc`
##[error]    --> crates/xberg/src/model_store.rs:84:94
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49097529900 — dark (conclusion: `failure`), 2026-12-13 10:19 UTC
- Dark since: 2026-12-13 09:50 UTC (first run of the current streak)
- Job / step: `Shipped license graphs` → `Check every shipped graph against deny.toml`
- Likely cause: bans FAILED, licenses ok, sources ok

<details><summary>End of the job log</summary>

```
    │
160 │   { crate = "toml_datetime@0.7.5+spec-1.1.0", reason = "via toml" },
    │              ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━             ──────── reason
    │              │
    │              unmatched skip configuration
[rust:check:licenses] ERROR task failed
bans FAILED, licenses ok, sources ok
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
