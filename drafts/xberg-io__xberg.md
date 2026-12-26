<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9743 · **Generated:** 2026-12-26T18:33:59.039Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 8 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +5 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51966590463 — dark (conclusion: `cancelled`), 2026-12-26 15:14 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Live HF preset tests` → `Run live HF retrieval preset tests`
- Likely cause: live HF preset tests failed after 3 attempts

<details><summary>End of the job log</summary>

```
   Compiling xet-runtime v1.8.2
   Compiling xet-core-structures v1.8.2
   Compiling xet-client v1.8.2
   Compiling xet-data v1.8.2
   Compiling hf-xet v1.8.2
   Compiling hf-hub v1.0.0
error: unused import: `backend_is`
##[error]  --> crates/xberg/src/core/config/ocr.rs:13:43
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51966590516 — dark (conclusion: `cancelled`), 2026-12-26 15:14 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)` → `Build FFI library`
- Likely cause: run cancelled in job "Build FFI (aarch64-unknown-linux-gnu)"

<details><summary>End of the job log</summary>

```
   Compiling minijinja v3.1.0
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=minijinja CARGO_MANIFEST_DIR=/home/runner/.cargo/registry/src/index.crates.io-1949cf8c6b5b557f/minijinja-3…
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CFG_FEATURE=analysis,api,api-types,archives,auto-rotate,auto-rotate-types,captioning,chunking,chunking-tokenizers,cla…
[xberg-ffi 2.0.0] cargo:rerun-if-changed=src
[xberg-ffi 2.0.0] cargo:rerun-if-changed=cbindgen.toml
[xberg-ffi 2.0.0] cargo:rerun-if-env-changed=ALEF_EXPORT_GENERATED_HEADERS
     Running `CARGO=/home/runner/.rustup/toolchains/1.100.1-aarch64-unknown-linux-gnu/bin/cargo CARGO_CRATE_NAME=xberg CARGO_MANIFEST_DIR=/home/runner/work/xberg/xberg/crates/xberg CARGO_MANIFEST_PATH=/home/runner/work/…
##[error]Process completed with exit code 143.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51966590492 — dark (conclusion: `failure`), 2026-12-26 15:14 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: variable 'Unknown' should have a snake case name (crates/xberg-py/src/lib.rs:15109)

<details><summary>End of the job log</summary>

```
   Compiling fs2 v0.4.3
   Compiling minijinja v3.1.0
   Compiling xberg-py v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-py)
   Compiling jotdown v0.10.0
   Compiling similar v3.2.1
   Compiling pyo3-async-runtimes v0.30.0
error: variable `Point` should have a snake case name
##[error]     --> crates/xberg-py/src/lib.rs:15102:9
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51966590568 — dark (conclusion: `cancelled`), 2026-12-26 15:14 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Shipped license graphs` → `Check the third-party notice bundle is current`
- Likely cause: libwpd 0.10.3+git95274434 (c3a57bdbf915bb8c7f8409316f61bf9370e7b8cb7cfa479bd17eb4749915dabc, from crates/xberg-libwpd/vendor) has no vendored license texts; run scripts/ci/vendor-notice-sources.py

<details><summary>End of the job log</summary>

```
ok   xberg-wasm (default): 0 errors, 50 warnings, 738 licenses accepted
ok   xberg-swift (default): 0 errors, 27 warnings, 861 licenses accepted
ok   xberg-dart (default): 0 errors, 29 warnings, 861 licenses accepted
ok   xberg_nif (default): 0 errors, 34 warnings, 824 licenses accepted
ok   xberg-rb (default): 0 errors, 31 warnings, 838 licenses accepted
checked 12 graphs; 18 license exceptions, each matched by at least one graph
[notices:check] $ python3 scripts/ci/generate-notices.py --check
##[error]libwpd 0.10.3+git95274434 (c3a57bdbf915bb8c7f8409316f61bf9370e7b8cb7cfa479bd17eb4749915dabc, from crates/xberg-libwpd/vendor) has no vendored license texts; run scripts/ci/vendor-notice-sources.py
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51966590867 — dark (conclusion: `cancelled`), 2026-12-26 15:14 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `AI governance validation` → `Validate AI governance inputs`
- Likely cause: run cancelled in job "AI governance validation"

<details><summary>End of the job log</summary>

```
  high       25  .ai-rulez/context/area-map.md
  high       25  .ai-rulez/rules/extraction-measurement-hygiene.md
  high       25  .ai-rulez/rules/measurement-discipline.md
  medium      8  plugin/.claude-plugin/plugin.json
  ... and 1 more item(s)
Finished in 20.63s
[governance:validate] ERROR task failed
##[error]Process completed with exit code 2.
```

</details>

### CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51890018151 — dark (conclusion: `failure`), 2026-12-26 03:24 UTC
- Dark since: 2026-12-24 03:25 UTC (first run of the current streak)
- Job / step: `Check shard 1/2` → `Read the documents of shard 1/2 and compare them with the reference`
- Likely cause: CHECKED 1894 documents, 0 noisy, 59 findings, lists in /home/runner/work/_temp/words

<details><summary>End of the job log</summary>

```
LOST vendored/pdfplumber/pdf/issue-982-example.pdf experi x1
LOST vendored/pdfplumber/pdf/issue-982-example.pdf numlike x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf bers x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf ence x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf experi x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf numlike x1
CHECKED 1894 documents, 0 noisy, 59 findings, lists in /home/runner/work/_temp/words
##[error]Process completed with exit code 1.
```

</details>

### CI Docker (`.github/workflows/ci-docker.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51966590553 — dark (conclusion: `cancelled`), 2026-12-26 15:14 UTC
- Dark since: 2026-12-26 14:36 UTC (first run of the current streak)
- Job / step: `Docker (core)` → `Run API contract tests with schemathesis`
- Likely cause: run cancelled in job "Docker (core)"

<details><summary>End of the job log</summary>

```
Warnings:
  ⚠️ Missing test data: 3 operations repeatedly returned 404 responses
  ⚠️ Schema validation mismatch: 4 operations mostly rejected generated data
Test cases:
  560 generated, 4 found 4 unique failures
Seed: 116835950618891920351633477139459321386
======================= 4 failures, 2 warnings in 2.67s ========================
##[error]Process completed with exit code 1.
```

</details>

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51966590517 — dark (conclusion: `failure`), 2026-12-26 15:14 UTC
- Dark since: 2026-12-26 15:13 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios)` → `Verify ORT-free mobile feature graphs`
- Likely cause: Failed distributed compilations       0

<details><summary>End of the job log</summary>

```
##[end-action id=__xberg-io_actions.__run_13;outcome=skipped;conclusion=skipped;duration_ms=0]
.......
----------------------------------------------------------------------
Ran 7 tests in 0.001s
OK
xberg-swift: native ORT leaked into mobile defaults: ort, ort-sys
xberg-dart: 657 distinct package names; tract present, native ORT absent
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
