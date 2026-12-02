<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9651 · **Generated:** 2026-12-02T18:51:00.767Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("CI Rust", "CI Pdfium Scheduled", "CI Lint", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46896477325 — dark (conclusion: `cancelled`), 2026-12-02 13:54 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust pdfium gating (no library)`
- Likely cause: cause not readable (GET /repos/xberg-io/xberg/actions/runs/46896477325/jobs?filter=latest&per_page=5)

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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46896478464 — dark (conclusion: `cancelled`), 2026-12-02 13:54 UTC
- Dark since: 2026-12-02 06:45 UTC (first run of the current streak)
- Job / step: `Toolchain baseline`
- Likely cause: Canceling since a higher priority waiting request for ci-lint-refs/heads/main exists

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46896477309 — dark (conclusion: `cancelled`), 2026-12-02 13:54 UTC
- Dark since: 2026-12-02 07:29 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46896476998 — dark (conclusion: `cancelled`), 2026-12-02 13:54 UTC
- Dark since: 2026-12-02 13:54 UTC (first run of the current streak)
- Job / step: `Build local integration bindings`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46896477239 — dark (conclusion: `cancelled`), 2026-12-02 13:54 UTC
- Dark since: 2026-12-02 13:54 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios)`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46896477336 — dark (conclusion: `cancelled`), 2026-12-02 13:54 UTC
- Dark since: 2026-12-02 13:54 UTC (first run of the current streak)
- Job / step: `Shipped license graphs`
- Likely cause: Canceling since a higher priority waiting request for ci-focused-pr-refs/heads/main-regressions exists

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
