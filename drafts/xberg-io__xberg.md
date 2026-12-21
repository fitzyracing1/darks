<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9724 · **Generated:** 2026-12-21T00:57:22.137Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 7 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +4 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50681432481 — dark (conclusion: `cancelled`), 2026-12-20 21:20 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust tests (ubuntu-24.04, lib-and-integration-0)` → `Run tests (lib,integration, shard 0/2)`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
test extractors::pdf::unreadable_script::tests::a_kept_page_and_a_read_page_each_get_one_warning ... ok
test extractors::pdf::unreadable_script::tests::a_khm_first_pipeline_keeps_a_complete_page_although_it_holds_lost_glyph_markers ... ok
test extractors::pdf::unreadable_script::tests::a_khm_first_pipeline_leaves_a_page_that_lost_text_to_ocr ... ok
test extractors::pdf::unreadable_script::tests::a_khm_first_pipeline_leaves_the_page_to_ocr_and_marks_it_for_the_script_check ... ok
test extractors::pdf::unreadable_script::tests::a_khmer_page_with_inline_latin_is_marked_while_a_latin_majority_page_is_not ... ok
test extractors::pdf::unreadable_script::tests::a_language_code_with_a_plus_names_each_model_it_joins ... ok
test extractors::pdf::unreadable_script::tests::a_latin_page_with_one_marked_khmer_word_is_not_marked ... ok
##[error]The operation was canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50681432498 — dark (conclusion: `cancelled`), 2026-12-20 21:20 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)` → `Build CLI`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling lru v0.19.2
   Compiling org v0.3.1
   Compiling xberg-cli v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-cli)
   Compiling jotdown v0.10.0
   Compiling similar v3.2.1
   Compiling minijinja v3.1.0
   Compiling clap_complete v4.6.12
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50681432532 — dark (conclusion: `cancelled`), 2026-12-20 21:20 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build abi3 Python wheel`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling lru v0.19.2
   Compiling minijinja v3.1.0
   Compiling jotdown v0.10.0
   Compiling org v0.3.1
   Compiling similar v3.2.1
   Compiling xberg-py v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-py)
   Compiling pyo3-async-runtimes v0.30.0
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50684994838 — dark (conclusion: `failure`), 2026-12-20 21:54 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Focused pdf-ocr` → `Run exact regression tests`
- Likely cause: no associated function or constant named 'from_paddle' found for struct 'ocr_elements::OcrConfidence' in the current scope (crates/xberg/src/extractors/image.rs:11018)

<details><summary>End of the job log</summary>

```
    Finished `test` profile [unoptimized] target(s) in 0.26s
     Running tests/pdf_scanned_hyphenation_3170.rs (target/debug/build/xberg/caf8794502ddbc09/out/pdf_scanned_hyphenation_3170-caf8794502ddbc09)
running 1 test
test scanned_lexical_wrap_keeps_hyphen_despite_closed_spelling ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 3 filtered out; finished in 1.27s
   Compiling xberg v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg)
error: unused import: `super::*`
##[error] --> crates/xberg/src/pdf/structure/pipeline/tests/table_model_parallelism.rs:1:5
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50684995179 — dark (conclusion: `failure`), 2026-12-20 21:54 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Benchmark script regressions` → `Enforce main-only CI`
- Likely cause: [ci:verify:main-only] ERROR task failed

<details><summary>End of the job log</summary>

```
    assert self.wiring_problems(load_workflow()) == []
           ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
AssertionError
----------------------------------------------------------------------
Ran 68 tests in 88.572s
FAILED (failures=7)
[ci:verify:main-only] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Scripts (`.github/workflows/ci-scripts.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/50670452288 — dark (conclusion: `failure`), 2026-12-20 19:35 UTC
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
