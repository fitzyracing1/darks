<!-- dark-draft: storytold/photocraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/photocraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/photocraft/issues/new
- **Stars:** 82734 · **Generated:** 2026-12-03T07:01:36.520Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("FreeBSD", "Perf (nightly)", "Release", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47021192207 — dark (conclusion: `failure`), 2026-12-03 02:37 UTC
- Dark since: 2026-11-18 02:26 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 aarch64 (build + test)` → `Set up the aarch64 cross toolchain`
- Likely cause: error: lang/rust is 1.98.1_1 for amd64 but 1.98.1 for aarch64; the standard library must match the compiler

<details><summary>End of the job log</summary>

```
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
error: lang/rust is 1.98.1_1 for amd64 but 1.98.1 for aarch64; the standard library must match the compiler
##[error]Process completed with exit code 1.
```

</details>

### Perf (nightly) (`.github/workflows/perf-nightly.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47029060786 — dark (conclusion: `cancelled`), 2026-12-03 03:37 UTC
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
   Compiling egui_kittest v0.37.0 (https://github.com/storytold/egui.git?rev=07c20531f89717e461c0f387dd1f9649553f9321#07c20531)
##[error]The operation was canceled.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47021965174 — dark (conclusion: `failure`), 2026-12-03 02:43 UTC
- Dark since: 2026-12-03 02:43 UTC (first run of the current streak)
- Job / step: `release / FreeBSD aarch64` → `Set up the aarch64 cross toolchain`
- Likely cause: error: lang/rust is 1.98.1_1 for amd64 but 1.98.1 for aarch64; the standard library must match the compiler

<details><summary>End of the job log</summary>

```
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
pkg: SRV lookup failed for '_https._tcp.pkg.freebsd.org', falling back to https://pkg.freebsd.org
error: lang/rust is 1.98.1_1 for amd64 but 1.98.1 for aarch64; the standard library must match the compiler
##[error]Process completed with exit code 1.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/photocraft/actions/runs/47031564746 — dark (conclusion: `failure`), 2026-12-03 03:57 UTC
- Dark since: 2026-12-03 02:53 UTC (first run of the current streak)
- Job / step: `gate / test 4/4 (artcraft-k8s-main)` → `Gate`
- Likely cause: skip  panic_hunt

<details><summary>End of the job log</summary>

```
    test cmd::retouch_cmds::patch::patch_content_aware_fill_tests::content_aware_patch_fills_the_black_spot_with_its_grey_surroundings_for_every_structure_and_color has been running for over 60 seconds
    (test timed out)
error: test run failed
error: ci failed at `test`
CI summary:
  FAIL  test: cargo nextest run --profile ci --binaries-metadata /home/runner/_work/photocraft/photocraft/target/nextest-archive/target/nextest/binaries-metadata.json --cargo-metadata /home/runner/_work/photocraft/photo…
  skip  panic_hunt
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining photocraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
