<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9667 · **Generated:** 2026-12-07T18:41:48.851Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI Rust", "CI E2E")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47794402365 — dark (conclusion: `failure`), 2026-12-07 09:52 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04-arm)` → `Run tests`
- Likely cause: Running 'sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name markdown_chunking --edition=2024 crates/xberg/benches/markdown_chunking.rs --error-format=json --json=diagnostic-…

<details><summary>End of the job log</summary>

```
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name xberg --edition=2024 crates/xberg/src/lib.rs --error-format=json --json=diagnostic-rendered-ansi,artifacts,f…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name xberg --edition=2024 crates/xberg/src/lib.rs --error-format=json --json=diagnostic-rendered-ansi,artifacts,f…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name chunking_scaling --edition=2024 crates/xberg/benches/chunking_scaling.rs --error-format=json --json=diagnost…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name concurrency_scaling --edition=2024 crates/xberg/benches/concurrency_scaling.rs --error-format=json --json=di…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name engine_noop_cache_batch --edition=2024 crates/xberg/benches/engine_noop_cache_batch.rs --error-format=json -…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name heif_decode --edition=2024 crates/xberg/benches/heif_decode.rs --error-format=json --json=diagnostic-rendere…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name markdown_chunking --edition=2024 crates/xberg/benches/markdown_chunking.rs --error-format=json --json=diagno…
##[error]Process completed with exit code 143.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47794402177 — dark (conclusion: `failure`), 2026-12-07 09:52 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (wasm)`
- Likely cause: The hosted runner lost communication with the server. Anything in your workflow that terminates the runner process, starves it for CPU/Memory, or blocks its network access can cause this error.

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
