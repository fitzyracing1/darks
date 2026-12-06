<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9662 · **Generated:** 2026-12-06T12:40:03.728Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 8 workflows dark on main ("CI Rust", "CI E2E", "CI Lint", +5 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47649296476 — dark (conclusion: `cancelled`), 2026-12-06 12:26 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `xberg-cli feature leg (paddle-ocr)`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47649296497 — dark (conclusion: `cancelled`), 2026-12-06 12:26 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47649296859 — dark (conclusion: `cancelled`), 2026-12-06 12:26 UTC
- Dark since: 2026-12-05 13:21 UTC (first run of the current streak)
- Job / step: `Plugin bundle freshness`
- Likely cause: Canceling since a higher priority waiting request for ci-lint-refs/heads/main exists

### CI Docker (`.github/workflows/ci-docker.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47547994279 — dark (conclusion: `cancelled`), 2026-12-05 17:28 UTC
- Dark since: 2026-12-05 15:28 UTC (first run of the current streak)
- Job / step: `Docker (full)`
- Likely cause: The run was canceled by @Goldziher.

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47649296543 — dark (conclusion: `cancelled`), 2026-12-06 12:26 UTC
- Dark since: 2026-12-06 08:34 UTC (first run of the current streak)
- Job / step: `Build local integration bindings`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47649296519 — dark (conclusion: `cancelled`), 2026-12-06 12:26 UTC
- Dark since: 2026-12-06 12:26 UTC (first run of the current streak)
- Job / step: `iOS cargo check (aarch64-apple-ios)`
- Likely cause: Canceling since a higher priority waiting request for ci-mobile-refs/heads/main exists

### CI Docs (`.github/workflows/ci-docs.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47649296903 — dark (conclusion: `cancelled`), 2026-12-06 12:26 UTC
- Dark since: 2026-12-06 12:26 UTC (first run of the current streak)
- Job / step: `docs / Build`
- Likely cause: Canceling since a higher priority waiting request for ci-docs-refs/heads/main exists

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47649296468 — dark (conclusion: `cancelled`), 2026-12-06 12:26 UTC
- Dark since: 2026-12-06 12:26 UTC (first run of the current streak)
- Job / step: `Shipped license graphs` → `Check every shipped graph against deny.toml`
- Likely cause: Canceling since a higher priority waiting request for ci-focused-pr-refs/heads/main-regressions exists

<details><summary>End of the job log</summary>

```
  "PATH": "/home/runner/.local/share/mise/bin:/home/runner/.local/share/mise/installs/cargo-deny/0.22.1/cargo-deny-0.22.1-x86_64-unknown-linux-musl:/home/runner/.local/share/mise/shims:/snap/bin:/home/runner/.local/bin:…
}
Adding /home/runner/.local/share/mise/installs/cargo-deny/0.22.1/cargo-deny-0.22.1-x86_64-unknown-linux-musl to PATH
##[end-action id=__xberg-io_actions_2.__jdx_mise-action;outcome=success;conclusion=success;duration_ms=3807]
##[start-action display=Install the requested tools;id=__xberg-io_actions_2.__run_2]
##[end-action id=__xberg-io_actions_2.__run_2;outcome=skipped;conclusion=skipped;duration_ms=0]
[rust:check:licenses] $ bash scripts/ci/check-licenses.sh
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
