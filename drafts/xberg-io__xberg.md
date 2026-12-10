<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9687 · **Generated:** 2026-12-10T18:47:19.002Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("CI Rust", "CI E2E", "CI Focused PR", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48616131412 — dark (conclusion: `cancelled`), 2026-12-10 18:26 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust tract-only (no-ORT)`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48616131697 — dark (conclusion: `cancelled`), 2026-12-10 18:26 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48616131574 — dark (conclusion: `cancelled`), 2026-12-10 18:26 UTC
- Dark since: 2026-12-08 22:30 UTC (first run of the current streak)
- Job / step: `Shipped license graphs` → `Setup Rust for cargo metadata`
- Likely cause: Canceling since a higher priority waiting request for ci-focused-pr-refs/heads/main-regressions exists

<details><summary>End of the job log</summary>

```
warn: to install the active toolchain, use `rustup install` instead
warn: see <https://github.com/rust-lang/rustup/issues/4836> for more info
1.100.1-x86_64-unknown-linux-gnu (overridden by '/home/runner/work/xberg/xberg/rust-toolchain.toml')
info: component rustfmt is up to date
info: component clippy is up to date
info: component rust-src is up to date
info: downloading component llvm-tools
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48616131322 — dark (conclusion: `cancelled`), 2026-12-10 18:26 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48616132594 — dark (conclusion: `cancelled`), 2026-12-10 18:26 UTC
- Dark since: 2026-12-09 17:08 UTC (first run of the current streak)
- Job / step: `Benchmark script regressions`
- Likely cause: Canceling since a higher priority waiting request for ci-lint-refs/heads/main exists

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48616131658 — dark (conclusion: `cancelled`), 2026-12-10 18:26 UTC
- Dark since: 2026-12-09 17:08 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios-sim)`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

### CI Docs (`.github/workflows/ci-docs.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/48616132630 — dark (conclusion: `cancelled`), 2026-12-10 18:26 UTC
- Dark since: 2026-12-10 12:12 UTC (first run of the current streak)
- Job / step: `docs / Build` → `Build site`
- Likely cause: Canceling since a higher priority waiting request for ci-docs-refs/heads/main exists

<details><summary>End of the job log</summary>

```
18:26:43 [types] Generated 12.22s
18:26:43 [build] output: "static"
18:26:43 [build] mode: "static"
18:26:43 [build] directory: /home/runner/work/xberg/xberg/docs-site/dist/
18:26:43 [build] Collecting build info...
18:26:43 [build] ✓ Completed in 12.37s.
18:26:43 [build] Building static entrypoints...
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
