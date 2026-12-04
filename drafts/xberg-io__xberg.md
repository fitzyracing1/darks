<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9657 · **Generated:** 2026-12-04T18:40:59.978Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("CI Rust", "CI Lint", "CI Integrations", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47374586225 — dark (conclusion: `failure`), 2026-12-04 16:19 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Narrow feature leg (pdf-ocr-pipeline-tokio)` → `cargo clippy -p xberg --no-default-features --features pdf,ocr-pipeline,tokio-runtime --all-targets`
- Likely cause: function 'tiff_image_extraction_config' is never used (crates/xberg/src/extractors/image.rs:8348)

<details><summary>End of the job log</summary>

```
    Checking tokio-test v0.4.6
    Checking tar v0.4.46
    Checking qrcode v0.15.0
    Checking dotenvy v0.15.7
    Checking jpeg-encoder v0.7.1
    Checking xberg-child-test v0.0.0 (/home/runner/work/xberg/xberg/crates/xberg/tests/support/child-process)
error: function `tiff_image_extraction_config` is never used
##[error]    --> crates/xberg/src/extractors/image.rs:8348:8
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47374587105 — dark (conclusion: `failure`), 2026-12-04 16:19 UTC
- Dark since: 2026-12-02 06:45 UTC (first run of the current streak)
- Job / step: `Benchmark script regressions` → `Enforce main-only CI`
- Likely cause: [ci:verify:main-only] ERROR task failed

<details><summary>End of the job log</summary>

```
    assert len(paths) == EXPECTED_WORKFLOWS, "CI workflow inventory changed"
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError: CI workflow inventory changed
----------------------------------------------------------------------
Ran 23 tests in 0.492s
FAILED (failures=4)
[ci:verify:main-only] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47373360892 — dark (conclusion: `cancelled`), 2026-12-04 16:12 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build local integration bindings`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47373361561 — dark (conclusion: `cancelled`), 2026-12-04 16:12 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
