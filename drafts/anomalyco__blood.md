<!-- dark-draft: anomalyco/blood -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/blood

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/blood/issues/new
- **Stars:** 33851 · **Generated:** 2027-01-01T12:38:51.375Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Windows Native CI (`.github/workflows/windows.yml`): [issue #11273](https://github.com/anomalyco/blood/issues/11273) "Publish Windows ARM64 (aarch64-pc-windows-msvc) compiler and tool release archives", [issue #354](https://github.com/anomalyco/blood/issues/354) "compiler --emit staticlib for Windows and Intel Macs", [issue #10745](https://github.com/anomalyco/blood/issues/10745) "Windows ARM64: add native self-hosting and C ABI checks to nightly CI"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("ci", "nightly")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### ci (`.github/workflows/ci.yml`)

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/53131282777 — dark (conclusion: `failure`), 2027-01-01 11:21 UTC
- Dark since: 2027-01-01 05:22 UTC (first run of the current streak)
- Job / step: `compiler-tests (Stage-1 runs PR tests, Linux 3/4)` → `PR-touched compiler and std tests`
- Likely cause: 27541 ms  blood.drive.e2e #700: unboxed infinite-size recursion fails check and polymorphic recursion fails closed at build

<details><summary>End of the job log</summary>

```
   26145 ms  blood.drive.e2e #700: generic recursive structs and enums pass release Native tests
   25685 ms  blood.drive.resolved BIR edges: std UncountedBody units only call allowlisted counted helpers
   23774 ms  blood.drive.e2e #700: generic recursive structs and enums pass VM tests
   23596 ms  blood.drive.K2 VM-compiled std derivers carry root stamps and match host derive_* byte-for-byte
   23398 ms  blood.drive.e2e #700: generic recursive structs and enums pass dev Native tests
   22210 ms  blood.drive.drive e2e: calls returning [view str; N] and sret view aggregates pass dev, release, native, VM, and build (#240)
   21803 ms  blood.drive.an --asan executable reports a use after free that the plain build's block cache hides
##[error]Process completed with exit code 1.
```

</details>

### nightly (`.github/workflows/nightly.yml`)

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/53127328934 — dark (conclusion: `failure`), 2027-01-01 10:44 UTC
- Dark since: 2027-01-01 10:44 UTC (first run of the current streak)
- Job / step: `full-tests (compiler 1/4)` → `Run test shard`
- Likely cause: 1295 ms  blood.runner.K2 native range batching runs multi-seed chunks, bisects exact failing seed, handles u64.MAX, and flags non-deterministic batch failures

<details><summary>End of the job log</summary>

```
  1684 ms  blood.emit.emit_closed_shards bypasses buf-facts cache on cold_oracle, remarks, and LocateMode.Profile
  1564 ms  blood.emit.tool_hash_fd_par matches sequential BLAKE3 across tile boundaries and libLLVM
  1552 ms  blood.emit.C23 #embed uses authoritative Clang header-include-file for warm cache, soundness, --embed-dir watching, and confinement
  1373 ms  blood.check.Copy views coerce at annotated let, struct/enum fields, and assignment
  1327 ms  blood.emit.C23 #embed guards trigraph operands, macro-wrapped angled __has_include, and POSIX backslash paths
  1297 ms  blood.check.list comprehension slice forwarding covers calls, bindings, aggregates, dot-calls, and nesting
  1295 ms  blood.runner.K2 native range batching runs multi-seed chunks, bisects exact failing seed, handles u64.MAX, and flags non-deterministic batch failures
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining blood!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
