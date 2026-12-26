<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9743 · **Generated:** 2026-12-26T12:37:02.128Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 6 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +3 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51913443358 — dark (conclusion: `failure`), 2026-12-26 07:08 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust tract-only (no-ORT)` → `Run ./.github/actions/qualify-ocr-orientation`
- Likely cause: test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 11007 filtered out; finished in 14.31s

<details><summary>End of the job log</summary>

```
test extractors::pdf::ocr::orientation_retry::tests::first_use::a_cached_model_is_ready_with_no_hub_request ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 11007 filtered out; finished in 0.51s
    Finished `test` profile [unoptimized] target(s) in 0.24s
     Running unittests src/lib.rs (target/debug/build/xberg/52b9c41702ce3c11/out/xberg-52b9c41702ce3c11)
running 1 test
test extractors::pdf::ocr::orientation_retry::tests::first_use::only_a_turned_page_is_recognized_a_second_time ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 11007 filtered out; finished in 14.31s
##[error]Process completed with exit code 1.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51913443189 — dark (conclusion: `failure`), 2026-12-26 07:08 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (elixir)` → `Run e2e tests`
- Likely cause: [elixir:e2e] ERROR task failed

<details><summary>End of the job log</summary>

```
[elixir]
[elixir] ....
[elixir] Finished in 3.7 seconds (0.9s async, 2.8s sync)
[elixir] 115 tests, 4 failures
ERROR test failed: elixir — Command failed: cd e2e/elixir && for dir in docx html json pdf text xlsx images; do test -L $dir || ln -sf ../../test_documents/$dir $dir; done && XBERG_BUILD=1 mix test (env: LD_LIBRARY_PATH…
ERROR Command failed: cd e2e/elixir && for dir in docx html json pdf text xlsx images; do test -L $dir || ln -sf ../../test_documents/$dir $dir; done && XBERG_BUILD=1 mix test (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRIV…
[elixir:e2e] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51913443187 — dark (conclusion: `failure`), 2026-12-26 07:08 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Java (spring-ai)` → `Install system dependencies`
- Likely cause: curl: (22) The requested URL returned error: 503

<details><summary>End of the job log</summary>

```
kor
osd
tur
curl: (22) The requested URL returned error: 503
curl: (22) The requested URL returned error: 503
curl: (22) The requested URL returned error: 503
curl: (22) The requested URL returned error: 503
##[error]Process completed with exit code 22.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51913443330 — dark (conclusion: `failure`), 2026-12-26 07:08 UTC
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
CHECKED 3788 documents, 0 noisy, 309 findings, lists in /home/runner/work/_temp/words
##[error]Process completed with exit code 1.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51913443582 — dark (conclusion: `failure`), 2026-12-26 07:08 UTC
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

### CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51890018151 — dark (conclusion: `failure`), 2026-12-26 03:24 UTC
- Dark since: 2026-12-24 03:25 UTC (first run of the current streak)
- Job / step: `Check shard 1/2` → `Read the documents of shard 1/2 and compare them with the reference`
- Likely cause: CHECKED 1894 documents, 0 noisy, 59 findings, lists in /home/runner/work/_temp/words

<details><summary>End of the job log</summary>

```
LOST vendored/pdfplumber/pdf/issue-982-example.pdf experi x1
LOST vendored/pdfplumber/pdf/issue-982-example.pdf numlike x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf bers x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf ence x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf experi x1
LOST vendored/pdfplumber/pdfs/issue-982-example.pdf numlike x1
CHECKED 1894 documents, 0 noisy, 59 findings, lists in /home/runner/work/_temp/words
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
