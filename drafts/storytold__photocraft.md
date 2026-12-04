<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 82932 · **Generated:** 2026-12-04T12:44:49.524Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("FreeBSD", "Perf (nightly)", "CI", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47251949413 — dark (conclusion: `failure`), 2026-12-04 02:29 UTC
- Dark since: 2026-11-18 02:26 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
test tools::brush_refusal::paint_bucket_refusal_alerts_tests::the_brush_alerts_stay_as_they_are_and_the_other_tools_stay_quiet has been running for over 60 seconds
test tools::brush_refusal::remove_hidden_layer_tests::a_hidden_active_layer_is_quiet has been running for over 60 seconds
test tools::brush_refusal::remove_hidden_layer_tests::the_other_tools_keep_their_message has been running for over 60 seconds
test tools::brush_refusal::remove_hidden_layer_tests::unmeasured_cases_keep_the_status_error has been running for over 60 seconds
error: test failed, to rerun pass `-p photocraft-ui-egui --lib`
Caused by:
  process didn't exit successfully: `/var/tmp/craft-target/debug/build/photocraft-ui-egui/600b4762b1254df5/out/photocraft_ui_egui-600b4762b1254df5` (signal: 9, SIGKILL: kill)
##[error]Process completed with exit code 101.
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47259773648 — dark (conclusion: `cancelled`), 2026-12-04 03:31 UTC
- Dark since: 2026-11-18 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling photocraft-engine-vector v0.23.1 (/Users/runner/work/photocraft/photocraft/crates/engine-vector)
   Compiling photocraft-engine v0.23.1 (/Users/runner/work/photocraft/photocraft/crates/engine)
   Compiling kittest v0.5.0
   Compiling open v5.4.5
   Compiling memory-stats v1.2.0
   Compiling photocraft-testkit v0.23.1 (/Users/runner/work/photocraft/photocraft/crates/testkit)
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=399fc6e0ea65059e37de680f11ebbd177bf7d4ff#399fc6e0)
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47296943039 — dark (conclusion: `failure`), 2026-12-04 08:22 UTC
- Dark since: 2026-12-04 08:22 UTC (first run of the current streak)
- Job / step: `windows / test 3/6 (windows-latest)` → `Gate`
- Likely cause: skip  panic_hunt

<details><summary>End of the job log</summary>

```
    stack backtrace:
    note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
error: test run failed
CI summary:
  FAIL  test: cargo nextest run --profile ci --binaries-metadata D:\a\photocraft\photocraft\target\nextest-archive\target\nextest\binaries-metadata.json --cargo-metadata D:\a\photocraft\photocraft\target\nextest-archive…
error: ci failed at `test`
  skip  panic_hunt
##[error]Process completed with exit code 1.
```

</details>

### Documentation (`.github/workflows/docs.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47329038171 — dark (conclusion: `cancelled`), 2026-12-04 11:52 UTC
- Dark since: 2026-12-04 11:26 UTC (first run of the current streak)
- Job / step: `mdBook build / gate (artcraft-k8s-main)`
- Likely cause: Canceling since a higher priority waiting request for docs-refs/heads/main exists

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
