<!-- dark-draft: seedds/nxnative -->
<!-- draft-state: ready -->
# Upstream issue draft: seedds/nxnative

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/seedds/nxnative/issues/new
- **Stars:** 17171 · **Generated:** 2026-12-03T01:11:12.118Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("tests", "fuzz", "lint-c")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### tests (`.github/workflows/tests.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/47000767252 — dark (conclusion: `cancelled`), 2026-12-03 00:08 UTC
- Dark since: 2026-11-29 23:11 UTC (first run of the current streak)
- Likely cause: run cancelled

### fuzz (`.github/workflows/fuzz.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/46802839373 — dark (conclusion: `failure`), 2026-12-02 03:28 UTC
- Dark since: 2026-12-02 03:28 UTC (first run of the current streak)
- Job / step: `Fuzz the file parsers` → `Run each harness`
- Likely cause: uepak: ==finding== OverflowError@uepak.py:read>zlib_block

<details><summary>End of the job log</summary>

```
Traceback (most recent call last):
  File "/opt/hostedtoolcache/Python/3.14.10/x64/lib/python3.14/logging/__init__.py", line 891, in _removeHandlerRef
TypeError: 'NoneType' object is not callable
==2382== ERROR: libFuzzer: fuzz target exited
SUMMARY: libFuzzer: fuzz target exited
MS: 1 PersAutoDict- DE: "\341\223\220\236"-; base unit: 80eaac768beff044168fdf43258638a3841abe2e
artifact_prefix='findings/uepak/'; Test unit written to findings/uepak/crash-3c56e819a125571900e243332f003ca8a5440570
##[error]uepak: ==finding== OverflowError@uepak.py:read>zlib_block
```

</details>

### lint-c (`.github/workflows/lint-c.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/47000767242 — dark (conclusion: `failure`), 2026-12-03 00:08 UTC
- Dark since: 2026-12-02 14:09 UTC (first run of the current streak)
- Job / step: `clang-tidy (ratchet)` → `clang-tidy against the baseline`
- Likely cause: Addition of a null pointer (from variable 'dm_fps_state') and a nonzero integer value results in undefined behavior [clang-analyzer-core.NullPointerArithm] (1 in this file, the baseline has 0) (dm/gfx/nvn/hle_nvn.c:3457)

<details><summary>End of the job log</summary>

```
[452/456] dm/host/tests/t_watch_sample.c: 0 findings
[453/456] dm/host/tests/t_web_apple.m: 0 findings
[454/456] dm/host/tests/t_web_stack.c: 0 findings
[455/456] dm/host/thread.c: 1 findings
[456/456] dm/host/web_apple.m: 0 findings
LLVM 23.1.4: 166 findings in 62 files, 97 file/check pairs
dm/gfx/nvn/hle_nvn.c: clang-analyzer-core.NullPointerArithm: 1 findings, the baseline has 0
##[error]Addition of a null pointer (from variable 'dm_fps_state') and a nonzero integer value results in undefined behavior [clang-analyzer-core.NullPointerArithm] (1 in this file, the baseline has 0)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining nxnative!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
