<!-- dark-draft: anomalyco/blood -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/blood

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/blood/issues/new
- **Stars:** 34848 · **Generated:** 2027-01-01T18:36:02.392Z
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

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/53172397714 — dark (conclusion: `failure`), 2027-01-01 17:20 UTC
- Dark since: 2027-01-01 05:22 UTC (first run of the current streak)
- Job / step: `ratchet-diff / ratchet-diff (lint)` → `Run merge-base ratchet diff`
- Likely cause: ratchet-diff (lint) failed: 32 new enforced finding(s) (79 total) vs 0a00f37dae

<details><summary>End of the job log</summary>

```
(node:4338) [DEP0005] DeprecationWarning: Buffer() is deprecated due to security and usability issues. Please use the Buffer.alloc(), Buffer.allocUnsafe(), or Buffer.from() methods instead.
SHA256 digest of downloaded artifact is 2612a02b27b553f52d1ed6b685b377397cf547d4d94f7401e2bcb94c7a1c138a
Artifact download completed successfully.
Total of 1 artifact(s) downloaded
Download artifact has finished successfully
blood 0.0.30 (#12426672, store vintage #2e62482c)
ratchet-diff: rule=lint mode=enforce status=fail base=0a00f37dae changed=791 total=1991->1976 added=79 enforced_added=32 resolved=94
##[error]ratchet-diff (lint) failed: 32 new enforced finding(s) (79 total) vs 0a00f37dae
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
