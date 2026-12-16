<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10803 · **Generated:** 2026-12-16T00:52:06.672Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("Linux and Windows tests", "macOS tests", "ios")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49619425097 — dark (conclusion: `failure`), 2026-12-15 18:48 UTC
- Dark since: 2026-12-15 18:48 UTC (first run of the current streak)
- Job / step: `windows-tests`
- Likely cause: The hosted runner lost communication with the server. Anything in your workflow that terminates the runner process, starves it for CPU/Memory, or blocks its network access can cause this error.

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49681129797 — dark (conclusion: `failure`), 2026-12-16 00:12 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 1 (foundation)` → `Run foundation crate tests`
- Likely cause: warning: build failed, waiting for other jobs to finish...

<details><summary>End of the job log</summary>

```
    |
268 |                 crate::AdapterInfo {
    |                 ^^^^^^^^^^^^^^^^^^ missing `limit_bucket`
For more information about this error, try `rustc --explain E0063`.
error: could not compile `rune-gpu` (lib) due to 1 previous error
warning: build failed, waiting for other jobs to finish...
error: command `/Users/runner/.rustup/toolchains/1.99.1-aarch64-apple-darwin/bin/cargo '--color=auto' test --no-run '--message-format=json-render-diagnostics' '--package=rune-core' '--package=rune-paint' '--package=rune…
##[error]Process completed with exit code 101.
```

</details>

### ios (`.github/workflows/ios.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49680711988 — dark (conclusion: `failure`), 2026-12-16 00:09 UTC
- Dark since: 2026-12-16 00:09 UTC (first run of the current streak)
- Job / step: `ios` → `Check iOS device target (aarch64-apple-ios)`
- Likely cause: error: could not compile 'rune-gpu' (lib) due to 1 previous error

<details><summary>End of the job log</summary>

```
error[E0063]: missing field `limit_bucket` in initializer of `types::AdapterInfo`
   --> crates/rune-gpu/src/metal/mod.rs:268:17
    |
268 |                 crate::AdapterInfo {
    |                 ^^^^^^^^^^^^^^^^^^ missing `limit_bucket`
For more information about this error, try `rustc --explain E0063`.
error: could not compile `rune-gpu` (lib) due to 1 previous error
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
