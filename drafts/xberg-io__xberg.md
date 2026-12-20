<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9723 · **Generated:** 2026-12-20T18:37:50.633Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- CI E2E (`.github/workflows/ci-e2e.yaml`): [issue #4315](https://github.com/xberg-io/xberg/issues/4315) "ci(e2e): nine E2E legs fail on main"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 6 workflows dark on main ("CI Rust", "CI Integrations", "CI Focused PR", +3 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50654537587 — dark (conclusion: `cancelled`), 2026-12-20 17:07 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (windows-latest, static-embeddings link)` → `Install system dependencies`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
Building boost-throw-exception:x64-windows-static-md@1.92.0...
Downloading https://github.com/boostorg/throw_exception/archive/boost-1.92.0.tar.gz -> boostorg-throw_exception-boost-1.92.0.tar.gz
Successfully downloaded boostorg-throw_exception-boost-1.92.0.tar.gz
-- Extracting source C:/xberg-vcpkg-5363acb7/downloads/boostorg-throw_exception-boost-1.92.0.tar.gz
-- Using source at C:/xberg-vcpkg-5363acb7/buildtrees/boost-throw-exception/src/ost-1.92.0-bd59294578.clean
-- Configuring x64-windows-static-md
-- Building x64-windows-static-md-rel
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50654537646 — dark (conclusion: `cancelled`), 2026-12-20 17:07 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Install system dependencies`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[ 92%] Building CXX object CMakeFiles/libtesseract.dir/src/wordrec/tface.cpp.o
[ 93%] Building CXX object CMakeFiles/libtesseract.dir/src/wordrec/wordclass.cpp.o
[ 93%] Building CXX object CMakeFiles/libtesseract.dir/src/wordrec/wordrec.cpp.o
[ 94%] Building CXX object CMakeFiles/libtesseract.dir/src/arch/dotproduct.cpp.o
[ 94%] Building CXX object CMakeFiles/libtesseract.dir/src/arch/simddetect.cpp.o
[ 95%] Building CXX object CMakeFiles/libtesseract.dir/src/arch/intsimdmatrix.cpp.o
[ 95%] Building CXX object CMakeFiles/libtesseract.dir/src/arch/dotproductavx.cpp.o
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50655115117 — dark (conclusion: `failure`), 2026-12-20 17:12 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Word check of the changed formats` → `Read the documents and compare them with the reference`
- Likely cause: the reference reference was built by tokenizer unrecorded, this checker uses tokenizer 2; its words are not comparable. Run the workflow with 'rebaseline' to replace the reference.

<details><summary>End of the job log</summary>

```
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 829.0/829.0 kB 220.5 MB/s eta 0:00:00
Downloading wcwidth-0.9.6-cp310-abi3-manylinux2014_x86_64.manylinux_2_17_x86_64.whl (827 kB)
   ━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━ 827.3/827.3 kB 214.8 MB/s eta 0:00:00
Installing collected packages: wcwidth, regex, msgpack, locate, langcodes, ftfy, wordfreq
Successfully installed ftfy-6.3.1 langcodes-3.5.1 locate-1.1.1 msgpack-1.2.4 regex-2026.12.19 wcwidth-0.9.6 wordfreq-3.1.1
documents on disk: 3903
the reference reference was built by tokenizer unrecorded, this checker uses tokenizer 2; its words are not comparable. Run the workflow with `rebaseline` to replace the reference.
##[error]Process completed with exit code 1.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50655115616 — dark (conclusion: `failure`), 2026-12-20 17:12 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Benchmark script regressions` → `Enforce main-only CI`
- Likely cause: [ci:verify:main-only] ERROR task failed

<details><summary>End of the job log</summary>

```
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError
----------------------------------------------------------------------
Ran 68 tests in 127.947s
FAILED (failures=7)
Checked 93 jobs across 20 CI workflows
[ci:verify:main-only] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50653666993 — dark (conclusion: `failure`), 2026-12-20 16:59 UTC
- Dark since: 2026-12-18 21:31 UTC (first run of the current streak)
- Job / step: `Bats on macos-26` → `Run the shell contract tests`
- Likely cause: ok 854 WASM test runner should propagate the actual wasm-pack test failure

<details><summary>End of the job log</summary>

```
ok 853 WASM test runner should reject a failing executed POSIX probe rather than only checking the binary exists
ok 854 WASM test runner should propagate the actual wasm-pack test failure
The following warnings were encountered during tests:
BW02: Using flags on `run` requires at least BATS_VERSION=1.5.0. Use `bats_require_minimum_version 1.5.0` to fix this message.
      (from function `bats_warn_minimum_guaranteed_version' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/warnings.bash, line 32,
       from function `run' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/test_functions.bash, line 359,
       in test file scripts/tests/bats/benchmark_liteparse.bats, line 26)
##[error]Process completed with exit code 1.
```

</details>

### AI-Rulez validation (`.github/workflows/ai-rulez-validation.yml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50654538070 — dark (conclusion: `failure`), 2026-12-20 17:07 UTC
- Dark since: 2026-12-20 17:07 UTC (first run of the current streak)
- Job / step: `validate / Validate AI-Rulez` → `Validate AI-Rulez`
- Likely cause: risk (advisory, never fails the run): high (score 26/100)

<details><summary>End of the job log</summary>

```
validation: 1 error(s), 0 warning(s), 1 info across 1 root(s)
  AR752 sbom-lock-out-of-sync        1
  AR964 load-budget-exceeded         1
risk (advisory, never fails the run): high (score 26/100)
  high       25  .ai-rulez/ai-rulez.lock
  low         1  .ai-rulez/config.toml
AI-Rulez validation failed: Command ('ai-rulez', '-C', '/home/runner/work/xberg/xberg/.ai-rulez', 'validate', '--strict', '--no-local') returned non-zero exit status 2.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
