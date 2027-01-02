<!-- dark-draft: anomalyco/blood -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/blood

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/blood/issues/new
- **Stars:** 37177 · **Generated:** 2027-01-02T12:36:41.080Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Windows Native CI (`.github/workflows/windows.yml`): [issue #11273](https://github.com/anomalyco/blood/issues/11273) "Publish Windows ARM64 (aarch64-pc-windows-msvc) compiler and tool release archives", [issue #354](https://github.com/anomalyco/blood/issues/354) "compiler --emit staticlib for Windows and Intel Macs", [issue #10745](https://github.com/anomalyco/blood/issues/10745) "Windows ARM64: add native self-hosting and C ABI checks to nightly CI"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("nightly", "ci")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### nightly (`.github/workflows/nightly.yml`)

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/53286320557 — dark (conclusion: `failure`), 2027-01-02 10:44 UTC
- Dark since: 2027-01-01 10:44 UTC (first run of the current streak)
- Job / step: `full-tests (std 0/1)` → `Run test shard`
- Likely cause: 2305 ms  std.tasks.external packages can map and cancel but cannot name task internals or test hooks

<details><summary>End of the job log</summary>

```
  1487 ms  std.sort_tests.sort_unstable str and sort_permute_done emit provenance-preserving LLVM IR
  1418 ms  std.rt.idle telemetry gate, backoff, and rescue wake invariants keep timed waits quiet
  1182 ms  std.rt.wasm32 emit prunes pthread_self for Mutex and Stdio entries and reads Clock.Live from WASI
  1025 ms  std.rt.term_exit: normal restore waits 1000 ms budget for short payloads and abnormal waits 25 ms
  1006 ms  std.Net.Live: a dial in a scope leaves a blocking socket, at once or after a wait
  1001 ms  std.Net.Live: a recv in a scope takes the byte it asked for although SO_RCVLOWAT has poll wait for eight
ci-cache: name=verdict-nightly-cold group=std shard=0/1 picked=5952 executed=5952 cached=0
##[error]Process completed with exit code 1.
```

</details>

### ci (`.github/workflows/ci.yml`)

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/53290188529 — dark (conclusion: `failure`), 2027-01-02 11:20 UTC
- Dark since: 2027-01-02 10:21 UTC (first run of the current streak)
- Job / step: `compiler-tests (Stage-1 runs PR tests, Linux 0/4)` → `Gate 3a — Full compiler/own/ test suite`
- Likely cause: 1685 ms  blood.own.own #5056: borrow-holding returns, open generics, and fn slot borrows stay refused

<details><summary>End of the job log</summary>

```
  1513 ms  blood.check.Copy views coerce at annotated let, struct/enum fields, and assignment
  1476 ms  blood.check.list comprehension slice forwarding covers calls, bindings, aggregates, dot-calls, and nesting
  1375 ms  blood.own.match move: nominal linear enum with @interior_mut owner lowers and verifies
  1279 ms  blood.own.own plan gate: multi-exit defer and errdefer match move on linear Option consume every spliced temp
  1130 ms  blood.own.own plan gate: borrowed coalesce and match mutations avoid BorrowedWrite
  1115 ms  blood.own.own P0-1b: slice, view, mut-handle, chained view, helper-returned ScopeFrame, closures and P2-C Task wrap
  1109 ms  blood.own.R16: projected storage-tree loans preserve holder base, truncated/partial Op.Bind cuts, write summaries, and whole-root scope end
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining blood!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
