<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 85283 · **Generated:** 2026-12-20T18:37:50.633Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("FreeBSD", "Perf (nightly)", "CI", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/50570128858 — dark (conclusion: `failure`), 2026-12-20 02:24 UTC
- Dark since: 2026-12-05 02:26 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: The action has timed out.

<details><summary>End of the job log</summary>

```
test spill::tests::placeholders_of_an_unreadable_tile_never_abort_on_allocation ... ok
test spill::tests::an_unreadable_tile_reads_zeros_without_allocating ... ok
test spill::tests::scratch_growth_preserves_the_larger_of_one_gib_or_five_percent ... ok
error: test failed, to rerun pass `-p photocraft-raster --lib`
Caused by:
  process didn't exit successfully: `/var/tmp/craft-target/debug/build/photocraft-raster/544aca01dda4de15/out/photocraft_raster-544aca01dda4de15` (signal: 11, SIGSEGV: invalid memory reference)
test spill::tests::failed_read_retains_backing_and_blocks_commit_until_repaired ...
##[error]Process completed with exit code 101.
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/50575727962 — dark (conclusion: `cancelled`), 2026-12-20 03:28 UTC
- Dark since: 2026-12-05 03:29 UTC (first run of the current streak)
- Job / step: `perf (macOS, Apple GPU)` → `Run benchmarks`
- Likely cause: The job has exceeded the maximum execution time of 2h0m0s

<details><summary>End of the job log</summary>

```
   Compiling photocraft-gpu v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/gpu)
   Compiling kittest v0.5.0
   Compiling memory-stats v1.2.0
   Compiling open v5.4.5
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=327a96f97134fe6b677b902a02534d4583043c4c#327a96f9)
   Compiling photocraft-testkit v0.24.6 (/Users/runner/work/photocraft/photocraft/crates/testkit)
   Compiling wat v1.263.0
##[error]The operation was canceled.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/50574714320 — dark (conclusion: `failure`), 2026-12-20 03:16 UTC
- Dark since: 2026-12-16 11:46 UTC (first run of the current streak)
- Job / step: `gate / test 1/4 (artcraft-k8s-main)` → `Gate`
- Likely cause: skip  panic_hunt

<details><summary>End of the job log</summary>

```
  FAIL  test: cargo nextest run --profile ci --binaries-metadata /home/runner/_work/photocraft/photocraft/target/nextest-archive/target/nextest/binaries-metadata.json --cargo-metadata /home/runner/_work/photocraft/photo…
    test(=gpu::explicit_flags_override_environment) |
    test(=gpu::convert_and_run_honor_gpu_flag_and_preserve_stdout_protocol) |
    test(=gpu::batch_recovers_renderer_after_failed_item_and_preserves_gpu_policy) |
    test(=gpu::serve_gpu_preserves_clean_protocol_stdout_and_drains_diagnostics_to_stderr)
  ))) & (binary_id(=photocraft-cli::it) | binary_id(=photocraft-compose::global_state) | binary_id(=photocraft-engine-paint) | binary_id(=photocraft-engine::panic_hunt) | binary_id(=photocraft-format::it) | binary_id(=p…
  skip  panic_hunt
##[error]Process completed with exit code 1.
```

</details>

### PhotoCraft unsigned nightly (`.github/workflows/nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/50583750992 — dark (conclusion: `failure`), 2026-12-20 05:01 UTC
- Dark since: 2026-12-20 05:01 UTC (first run of the current streak)
- Job / step: `unsigned / build-freebsd-packages / FreeBSD 15 x86_64 (build + test)` → `Create FreeBSD 15.1 native packages`
- Likely cause: The hosted runner lost communication with the server. Anything in your workflow that terminates the runner process, starves it for CPU/Memory, or blocks its network access can cause this error.

### SonarCloud (`.github/workflows/sonarcloud.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/50642974711 — dark (conclusion: `failure`), 2026-12-20 15:19 UTC
- Dark since: 2026-12-20 12:21 UTC (first run of the current streak)
- Job / step: `sonarcloud / SonarCloud Scan` → `Fail on Rust shard test failures`
- Likely cause: Coverage shard 2 tests failed (exit 100)

<details><summary>End of the job log</summary>

```
16:58:58.070 INFO  ------------- Upload SCA dependency files
16:58:59.692 INFO  Successfully sent architecture data
16:59:01.344 INFO  Sensor cache published successfully
16:59:06.381 INFO  Analysis total time: 4:37.050 min
16:59:06.383 INFO  SonarScanner Engine completed successfully
16:59:06.397 INFO  EXECUTION SUCCESS
16:59:06.398 INFO  Total time: 4:41.490s
##[error]Coverage shard 2 tests failed (exit 100)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
