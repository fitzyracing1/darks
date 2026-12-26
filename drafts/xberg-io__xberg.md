<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9741 · **Generated:** 2026-12-26T00:48:44.983Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`): [issue #5028](https://github.com/xberg-io/xberg/issues/5028) "bug(pdf): 11 PDF documents lose words", [issue #5097](https://github.com/xberg-io/xberg/issues/5097) "bug(pdf): 18 PDF documents lose words"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51820680852 — dark (conclusion: `cancelled`), 2026-12-25 17:17 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Chunking scaling guard` → `Chunking pipeline tests (release)`
- Likely cause: run cancelled in job "Chunking scaling guard"

<details><summary>End of the job log</summary>

```
  golden mixed_markdown semantic 1000 200 gapped 8304de6e694bc1fa
stack backtrace:
note: Some details are omitted, run with `RUST_BACKTRACE=full` for a verbose backtrace.
failures:
    golden::generated_corpus_output_matches_pre_optimization_golden
test result: FAILED. 20 passed; 1 failed; 4 ignored; 0 measured; 0 filtered out; finished in 16.58s
error: test failed, to rerun pass `-p xberg --test chunking_pipeline`
##[error]Process completed with exit code 101.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51829986752 — dark (conclusion: `cancelled`), 2026-12-25 18:34 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (csharp)` → `Run e2e tests`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling arrayvec v0.7.9
   Compiling unicase v2.10.0
   Compiling rustls-native-certs v0.8.5
   Compiling brotli v9.1.6
   Compiling want v0.3.2
   Compiling h2 v0.4.21
   Compiling const-random-macro v0.1.18
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51843604908 — dark (conclusion: `failure`), 2026-12-25 20:28 UTC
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51843604705 — dark (conclusion: `failure`), 2026-12-25 20:28 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Word check of the changed formats` → `Read the documents and compare them with the reference`
- Likely cause: LOST pdf/total_order_panic_1198_text_path.pdf 老丁 x1

<details><summary>End of the job log</summary>

```
LOST vendored/pdfplumber/pdf/issue-982-example.pdf experi x1
LOST vendored/pdfplumber/pdf/issue-982-example.pdf numlike x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf bers x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf ence x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf experi x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf numlike x1
CHECKED 3788 documents, 0 noisy, 312 findings, lists in /home/runner/work/_temp/words
##[error]Process completed with exit code 1.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51843604990 — dark (conclusion: `failure`), 2026-12-25 20:28 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `validate / Validate (poly)` → `Lint`
- Likely cause: INFO 3 errors

<details><summary>End of the job log</summary>

```
           |               ^^^^^^^^^^^^^^^^^^^^^^^^^^
      ERROR Argument `bytearray | bytes | None` is not assignable to parameter `bytes` with type `bytes | None` in function `xberg._xberg.ExtractInput.__init__` [bad-argument-type]
          --> packages/python/xberg/api.py:6628:16
           |
      6628 |         bytes=(None if value.bytes is None else _alef_to_bytes(value.bytes)),
           |                ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
       INFO 3 errors
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
