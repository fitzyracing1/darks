<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9735 · **Generated:** 2026-12-23T06:44:08.805Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 10 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +7 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51246381727 — dark (conclusion: `cancelled`), 2026-12-23 04:22 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Narrow feature leg (no-ort-target)`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51246288083 — dark (conclusion: `cancelled`), 2026-12-23 04:22 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)` → `Run actions/checkout@v7`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
hint: Names commonly chosen instead of 'master' are 'main', 'trunk' and
hint: 'development'. The just-created branch can be renamed via this command:
hint:
hint: 	git branch -m <name>
hint:
hint: Disable this message with "git config set advice.defaultBranchName false"
Initialized empty Git repository in /home/runner/work/xberg/xberg/.git/
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51246288047 — dark (conclusion: `failure`), 2026-12-23 04:22 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Java (spring-ai)` → `Test spring-ai against the local Maven repository`
- Likely cause: [integrations:ci:test:java] ERROR task failed

<details><summary>End of the job log</summary>

```
[ERROR]
[ERROR] To see the full stack trace of the errors, re-run Maven with the -e switch.
[ERROR] Re-run Maven using the -X switch to enable full debug logging.
[ERROR]
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [Help 1] http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[integrations:ci:test:java] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51246656406 — dark (conclusion: `failure`), 2026-12-23 04:24 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Shipped license graphs` → `Check the third-party notice bundle is current`
- Likely cause: /home/runner/work/xberg/xberg/THIRD_PARTY_LICENSES.md is stale at line 14:

<details><summary>End of the job log</summary>

```
ok   xberg-wasm (default): 0 errors, 45 warnings, 741 licenses accepted
ok   xberg-swift (default): 0 errors, 26 warnings, 861 licenses accepted
ok   xberg-dart (default): 0 errors, 28 warnings, 861 licenses accepted
ok   xberg_nif (default): 0 errors, 33 warnings, 823 licenses accepted
ok   xberg-rb (default): 0 errors, 30 warnings, 837 licenses accepted
checked 12 graphs; 14 license exceptions, each matched by at least one graph
[notices:check] $ python3 scripts/ci/generate-notices.py --check
##[error]/home/runner/work/xberg/xberg/THIRD_PARTY_LICENSES.md is stale at line 14:
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51246656974 — dark (conclusion: `failure`), 2026-12-23 04:24 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Plugin bundle freshness` → `Verify generated plugin bundles are current`
- Likely cause: Error: generated plugin output is stale

<details><summary>End of the job log</summary>

```
  changed      plugin/.pi/prompts/xberg-ocr.md (xberg)
  changed      plugin/.claude-plugin/marketplace.json (xberg)
  changed      plugin/.cursor-plugin/marketplace.json (xberg)
  changed      plugin/.github/plugin/marketplace.json (xberg)
  changed      plugin/.ai-rulez-generated.json (xberg)
Error: generated plugin output is stale
Hint: Run ai-rulez generate --plugin and commit the regenerated output
##[error]Process completed with exit code 2.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51240888082 — dark (conclusion: `failure`), 2026-12-23 03:47 UTC
- Dark since: 2026-12-18 21:31 UTC (first run of the current streak)
- Job / step: `Bats on macos-26` → `Run the shell contract tests`
- Likely cause: ok 856 WASM test runner should propagate the actual wasm-pack test failure

<details><summary>End of the job log</summary>

```
ok 855 WASM test runner should reject a failing executed POSIX probe rather than only checking the binary exists
ok 856 WASM test runner should propagate the actual wasm-pack test failure
The following warnings were encountered during tests:
BW02: Using flags on `run` requires at least BATS_VERSION=1.5.0. Use `bats_require_minimum_version 1.5.0` to fix this message.
      (from function `bats_warn_minimum_guaranteed_version' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/warnings.bash, line 32,
       from function `run' in file /Users/runner/work/_temp/bats/bats-core-1.14.0/lib/bats-core/test_functions.bash, line 359,
       in test file scripts/tests/bats/benchmark_liteparse.bats, line 26)
##[error]Process completed with exit code 1.
```

</details>

### CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51237348402 — dark (conclusion: `failure`), 2026-12-23 03:24 UTC
- Dark since: 2026-12-21 03:26 UTC (first run of the current streak)
- Job / step: `Check shard 0/2` → `Read the documents of shard 0/2 and compare them with the reference`
- Likely cause: {"expected_inputs": 1, "actual_ocr_inputs": 1, "expected_tokens": 60, "actual_tokens": 60}

<details><summary>End of the job log</summary>

```
	libpthread.so.0 => /usr/lib/x86_64-linux-gnu/libpthread.so.0 (0x00007f309c7dc000)
/home/runner/work/_temp/tessdata/eng.traineddata: OK
/home/runner/work/_temp/tessdata/osd.traineddata: OK
Reference: run 50575386348, commit ce2d287a808675f76ea884c7376da62c2fc81684
documents on disk: 3903
documents in the reference: 3777
the reference reference was built by tokenizer unrecorded, this checker uses tokenizer 2; its words are not comparable. Run the workflow with `rebaseline` to replace the reference.
##[error]Process completed with exit code 1.
```

</details>

### CI Pdfium Scheduled (`.github/workflows/ci-pdfium-scheduled.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50735699413 — dark (conclusion: `failure`), 2026-12-21 05:30 UTC
- Dark since: 2026-12-21 05:30 UTC (first run of the current streak)
- Job / step: `Pinned build (ubuntu-latest)` → `Test against the pinned build`
- Likely cause: function 'normalize_page_content' is never used (crates/xberg/src/core/pipeline/features.rs:70)

<details><summary>End of the job log</summary>

```
   Compiling pastey v0.2.3
   Compiling hex v0.4.3
   Compiling jotdown v0.10.0
   Compiling jpeg-encoder v0.7.1
   Compiling dotenvy v0.15.7
   Compiling xberg-child-test v0.0.0 (/home/runner/work/xberg/xberg/crates/xberg/tests/support/child-process)
error: unused import: `super::*`
##[error] --> crates/xberg/src/pdf/structure/pipeline/tests/table_model_parallelism.rs:1:5
```

</details>

### CI Newest Dependencies (`.github/workflows/ci-newest-deps.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50974601444 — dark (conclusion: `failure`), 2026-12-22 04:44 UTC
- Dark since: 2026-12-22 04:44 UTC (first run of the current streak)
- Job / step: `Newest compatible dependencies` → `Check the shipped feature closure`
- Likely cause: this function has too many arguments (8/7) (crates/xberg/src/extractors/pdf/extraction.rs:466)

<details><summary>End of the job log</summary>

```
    Checking wiremock v0.6.5
    Checking tokio-test v0.4.6
    Checking qrcode v0.15.0
    Checking jpeg-encoder v0.7.1
    Checking dotenvy v0.15.7
    Checking xberg-child-test v0.0.0 (/home/runner/work/xberg/xberg/crates/xberg/tests/support/child-process)
error[E0308]: mismatched types
##[error]   --> crates/xberg/src/extractors/pdf/ocr/read_reuse_tests.rs:565:73
```

</details>

### AI-Rulez validation (`.github/workflows/ai-rulez-validation.yml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51246288512 — dark (conclusion: `failure`), 2026-12-23 04:22 UTC
- Dark since: 2026-12-23 04:22 UTC (first run of the current streak)
- Job / step: `validate / Validate AI-Rulez` → `Validate AI-Rulez`
- Likely cause: Error: generated plugin output is stale

<details><summary>End of the job log</summary>

```
  changed      plugin/.claude-plugin/marketplace.json (xberg)
  changed      plugin/.cursor-plugin/marketplace.json (xberg)
  changed      plugin/.github/plugin/marketplace.json (xberg)
  changed      plugin/.ai-rulez-generated.json (xberg)
Error: generated plugin output is stale
Hint: Run ai-rulez generate --plugin and commit the regenerated output
AI-Rulez validation failed: Command ('ai-rulez', '-C', '/home/runner/work/xberg/xberg/.ai-rulez', 'verify', '--plugin') returned non-zero exit status 2.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
