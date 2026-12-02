<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9645 · **Generated:** 2026-12-02T01:08:21.090Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI Rust", "CI Pdfium Scheduled", "CI Mobile")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46712938035 — dark (conclusion: `failure`), 2026-12-01 18:17 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04)` → `Run tests`
- Likely cause: [rust:test:ci] ERROR task failed

<details><summary>End of the job log</summary>

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       145G   57G   88G  40% /
Cargo environment:
cargo 1.100.0 (3acc79c0c 2026-11-05)
rustc 1.100.0 (0ef1bc386 2026-11-09)
Finished in 8952.82s
[rust:test:ci] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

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

### CI Mobile (`.github/workflows/ci-mobile.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46712938203 — dark (conclusion: `failure`), 2026-12-01 18:17 UTC
- Dark since: 2026-12-01 07:54 UTC (first run of the current streak)
- Job / step: `Android cargo check (x86_64)` → `cargo ndk check xberg-dart`
- Likely cause: note: If the build failed due to a missing target, you can run this command:

<details><summary>End of the job log</summary>

```
     3: build_script_build::main
     4: <fn() as core::ops::function::FnOnce<()>>::call_once
  note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
warning: build failed, waiting for other jobs to finish...
note: If the build failed due to a missing target, you can run this command:
note:
note:     rustup target install x86_64-linux-android
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
