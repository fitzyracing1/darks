<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9690 · **Generated:** 2026-12-11T12:47:31.333Z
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48780822011 — dark (conclusion: `cancelled`), 2026-12-11 12:16 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Narrow feature leg (pdf)` → `cargo clippy -p xberg --no-default-features --features pdf --all-targets`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
    Checking serial_test v4.0.1
    Checking tokio-test v0.4.6
    Checking tar v0.4.46
    Checking qrcode v0.15.0
    Checking xberg-child-test v0.0.0 (/home/runner/work/xberg/xberg/crates/xberg/tests/support/child-process)
    Checking dotenvy v0.15.7
    Checking jpeg-encoder v0.7.1
##[error]The operation was canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48780821926 — dark (conclusion: `cancelled`), 2026-12-11 12:16 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48780821953 — dark (conclusion: `cancelled`), 2026-12-11 12:16 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48780822533 — dark (conclusion: `cancelled`), 2026-12-11 12:16 UTC
- Dark since: 2026-12-09 17:08 UTC (first run of the current streak)
- Job / step: `Docs snippets gate`
- Likely cause: Canceling since a higher priority waiting request for ci-lint-refs/heads/main exists

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48780822029 — dark (conclusion: `cancelled`), 2026-12-11 12:16 UTC
- Dark since: 2026-12-11 11:34 UTC (first run of the current streak)
- Job / step: `Shipped license graphs`
- Likely cause: Canceling since a higher priority waiting request for ci-focused-pr-refs/heads/main-regressions exists

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48780821930 — dark (conclusion: `cancelled`), 2026-12-11 12:16 UTC
- Dark since: 2026-12-11 12:11 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios)` → `cargo check xberg-dart`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

<details><summary>End of the job log</summary>

```
    Checking parking_lot v0.12.5
   Compiling zerocopy-derive v0.8.66
   Compiling zerovec-derive v0.11.7
   Compiling serde_json v1.0.157
   Compiling displaydoc v0.2.7
   Compiling thiserror v2.0.21
   Compiling thiserror-impl v2.0.21
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
