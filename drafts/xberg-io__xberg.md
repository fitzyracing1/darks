<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9720 · **Generated:** 2026-12-20T00:49:26.794Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50541491782 — dark (conclusion: `cancelled`), 2026-12-19 21:23 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `xberg-cli feature leg (all)` → `cargo clippy -p xberg-cli --features all`
- Likely cause: this function has too many arguments (8/7) (crates/xberg/src/chunking/core.rs:167)

<details><summary>End of the job log</summary>

```
    Checking minijinja v3.1.0
    Checking jotdown v0.10.0
   Compiling xberg-cli v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-cli)
    Checking similar v3.2.1
    Checking org v0.3.1
    Checking clap_complete v4.6.12
error: manual implementation of `.is_multiple_of()`
##[error]   --> crates/xberg/src/text/redaction/patterns/national/validate/vat.rs:178:55
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50541491728 — dark (conclusion: `failure`), 2026-12-19 21:23 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Python (py3.11.18)` → `Test integrations against local Xberg wheel`
- Likely cause: [integrations:ci:test:python-all] ERROR task failed

<details><summary>End of the job log</summary>

```
Using CPython 3.11.18 interpreter at: /home/runner/.local/share/mise/installs/python/3.11.18/bin/python3
Creating virtual environment at: .venv
Resolving despite existing lockfile due to change in pre-release mode: `if-necessary` vs. `allow`
error: No solution found when resolving dependencies for split (markers: python_full_version >= '3.15' and platform_python_implementation != 'PyPy' and sys_platform == 'win32')
  cause: your project depends on xberg<2 and xberg>=2.0.0, which are incompatible
hint: While the active Python version is 3.11, the resolution failed for other Python versions supported by your project. Consider limiting your project's supported Python versions using `requires-python`.
[integrations:ci:test:python-all] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50543466038 — dark (conclusion: `failure`), 2026-12-19 21:43 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Shipped license graphs` → `Check the third-party notice bundle is current`
- Likely cause: /home/runner/work/xberg/xberg/THIRD_PARTY_LICENSES.md is stale at line 14:

<details><summary>End of the job log</summary>

```
ok   xberg-wasm (default): 0 errors, 51 warnings, 744 licenses accepted
ok   xberg-swift (default): 0 errors, 26 warnings, 879 licenses accepted
ok   xberg-dart (default): 0 errors, 28 warnings, 879 licenses accepted
ok   xberg_nif (default): 0 errors, 33 warnings, 841 licenses accepted
ok   xberg-rb (default): 0 errors, 30 warnings, 851 licenses accepted
checked 12 graphs; 14 license exceptions, each matched by at least one graph
[notices:check] $ python3 scripts/ci/generate-notices.py --check
##[error]/home/runner/work/xberg/xberg/THIRD_PARTY_LICENSES.md is stale at line 14:
```

</details>

### CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50437295870 — dark (conclusion: `failure`), 2026-12-19 03:23 UTC
- Dark since: 2026-12-16 03:23 UTC (first run of the current streak)
- Job / step: `Check shard 1/2` → `Read the documents of shard 1/2 and compare them with the reference`
- Likely cause: CHECKED 1890 documents, 0 noisy, 1549 findings, lists in /home/runner/work/_temp/words

<details><summary>End of the job log</summary>

```
LOST pdf/xerox_alta_link_series_mfp_sag_en_us_2.pdf on x1
LOST pdf/xerox_alta_link_series_mfp_sag_en_us_2.pdf or x1
LOST pdf/xerox_alta_link_series_mfp_sag_en_us_2.pdf the x2
LOST pdf/xerox_alta_link_series_mfp_sag_en_us_2.pdf to x3
LOST rtf/word_sample.rtf ch x1
LOST vendored/docling/docx/word_sample.docx ch x1
CHECKED 1890 documents, 0 noisy, 1549 findings, lists in /home/runner/work/_temp/words
##[error]Process completed with exit code 1.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50556796283 — dark (conclusion: `failure`), 2026-12-20 00:00 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Benchmark script regressions` → `Enforce main-only CI`
- Likely cause: [ci:verify:main-only] ERROR task failed

<details><summary>End of the job log</summary>

```
----------------------------------------------------------------------
Ran 68 tests in 101.508s
FAILED (failures=4)
Checked 91 CI checkout steps
Checked 92 jobs across 20 CI workflows
Checked latest-only groups for 20 CI workflows and 92 jobs
[ci:verify:main-only] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50543466073 — dark (conclusion: `failure`), 2026-12-19 21:43 UTC
- Dark since: 2026-12-18 21:31 UTC (first run of the current streak)
- Job / step: `Bats on macos-26` → `Run the shell contract tests`
- Likely cause: ok 851 WASM test runner should propagate the actual wasm-pack test failure

<details><summary>End of the job log</summary>

```
ok 850 WASM test runner should reject a failing executed POSIX probe rather than only checking the binary exists
ok 851 WASM test runner should propagate the actual wasm-pack test failure
The following warnings were encountered during tests:
BW02: Using flags on `run` requires at least BATS_VERSION=1.5.0. Use `bats_require_minimum_version 1.5.0` to fix this message.
      (from function `bats_warn_minimum_guaranteed_version' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/warnings.bash, line 32,
       from function `run' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/test_functions.bash, line 359,
       in test file scripts/tests/bats/benchmark_liteparse.bats, line 26)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
