<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9668 · **Generated:** 2026-12-08T00:53:55.442Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI Rust", "CI E2E")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47884594743 — dark (conclusion: `failure`), 2026-12-07 17:55 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04-arm)` → `Run tests`
- Likely cause: The runner has received a shutdown signal. This can happen when the runner service is stopped, or a manually started runner is canceled.

<details><summary>End of the job log</summary>

```
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name xberg_tesseract --edition=2024 crates/xberg-tesseract/src/lib.rs --error-format=json --json=diagnostic-rende…
     Running `/home/runner/work/xberg/xberg/target/debug/build/xberg/7047b21e70881a46/out/build_script_build`
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name xberg --edition=2024 crates/xberg/src/lib.rs --error-format=json --json=diagnostic-rendered-ansi,artifacts,f…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name xberg --edition=2024 crates/xberg/src/lib.rs --error-format=json --json=diagnostic-rendered-ansi,artifacts,f…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name chunking_scaling --edition=2024 crates/xberg/benches/chunking_scaling.rs --error-format=json --json=diagnost…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name engine_noop_cache_batch --edition=2024 crates/xberg/benches/engine_noop_cache_batch.rs --error-format=json -…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name concurrency_scaling --edition=2024 crates/xberg/benches/concurrency_scaling.rs --error-format=json --json=di…
##[error]The runner has received a shutdown signal. This can happen when the runner service is stopped, or a manually started runner is canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/47884594651 — dark (conclusion: `failure`), 2026-12-07 17:55 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (ruby)` → `Run e2e tests`
- Likely cause: [ruby:e2e] ERROR task failed

<details><summary>End of the job log</summary>

```
[ruby] Failed examples:
[ruby]
[ruby] rspec /home/runner/work/xberg/xberg/e2e/ruby/spec/pdf_page_limit_spec.rb:9 # Xberg::ExtractInputWithOptions rejects fractional PDF page limits before converting them to integers
[ruby]
ERROR test failed: ruby — Command failed: export PATH="$HOME/.rbenv/shims:$HOME/.asdf/shims:$PATH" && cd e2e/ruby && BUNDLE_PATH=vendor/bundle ruby -S bundle exec ruby -S rspec (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRI…
ERROR Command failed: export PATH="$HOME/.rbenv/shims:$HOME/.asdf/shims:$PATH" && cd e2e/ruby && BUNDLE_PATH=vendor/bundle ruby -S bundle exec ruby -S rspec (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRIVATE_NETWORK, RUST_M…
[ruby:e2e] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
