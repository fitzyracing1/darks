<!-- dark-draft: seedds/nxnative -->
<!-- draft-state: ready -->
# Upstream issue draft: seedds/nxnative

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/seedds/nxnative/issues/new
- **Stars:** 17158 · **Generated:** 2026-12-02T18:51:00.767Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("tests", "fuzz", "lint-python", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### tests (`.github/workflows/tests.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/46934806030 — dark (conclusion: `cancelled`), 2026-12-02 17:50 UTC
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

### lint-python (`.github/workflows/lint-python.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/46935594462 — dark (conclusion: `failure`), 2026-12-02 18:05 UTC
- Dark since: 2026-12-02 06:25 UTC (first run of the current streak)
- Job / step: `ruff and pyright (ratchet)` → `ruff and pyright against the baseline`
- Likely cause: Argument of type "str | None" cannot be assigned to parameter "env_spec" of type "str" in function "resolve_exefs_patches" Type "str | None" is not assignable to type "str" "None" is not assignable to "str" (scripts/build_ipa_from_nsp.py:4085)

<details><summary>End of the job log</summary>

```
Using cached lz4-4.4.5-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.manylinux_2_28_x86_64.whl (1.4 MB)
Using cached capstone-5.0.9-py3-none-manylinux_2_17_x86_64.manylinux2014_x86_64.whl (1.5 MB)
Using cached fonttools-4.67.0-cp314-cp314-manylinux2014_x86_64.manylinux_2_17_x86_64.whl (5.3 MB)
Using cached nodeenv-1.12.0-py3-none-any.whl (39 kB)
Using cached typing_extensions-4.16.0-py3-none-any.whl (45 kB)
Installing collected packages: typing-extensions, ruff, nodeenv, lz4, fonttools, capstone, pyright
Successfully installed capstone-5.0.9 fonttools-4.67.0 lz4-4.4.5 nodeenv-1.12.0 pyright-1.1.414 ruff-0.17.2 typing-extensions-4.16.0
##[error]Function definition does not bind loop variable `seen_stat`
```

</details>

### lint-c (`.github/workflows/lint-c.yml`)

- Latest run on `main`: https://github.com/seedds/nxnative/actions/runs/46935096927 — dark (conclusion: `failure`), 2026-12-02 17:56 UTC
- Dark since: 2026-12-02 14:09 UTC (first run of the current streak)
- Job / step: `clang-tidy (ratchet)` → `clang-tidy against the baseline`
- Likely cause: function 'rewind' has no error detection; 'fseek' should be used instead [bugprone-unsafe-functions] (3 in this file, the baseline has 0) (dm/gfx/tests/t_gl_imports.m:1282)

<details><summary>End of the job log</summary>

```
[452/456] dm/host/tests/t_watch_sample.c: 0 findings
[453/456] dm/host/tests/t_web_apple.m: 0 findings
[454/456] dm/host/tests/t_web_stack.c: 0 findings
[455/456] dm/host/thread.c: 1 findings
[456/456] dm/host/web_apple.m: 0 findings
LLVM 23.1.4: 170 findings in 64 files, 99 file/check pairs
dm/gfx/gl/hle_gl.m: clang-analyzer-unix.Errno: 1 findings, the baseline has 0
##[error]Value of 'errno' was not checked and may be overwritten by function 'fgets' [clang-analyzer-unix.Errno] (1 in this file, the baseline has 0)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining nxnative!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
