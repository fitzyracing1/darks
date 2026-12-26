<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9740 · **Generated:** 2026-12-26T06:41:59.733Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 6 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations", +3 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51877401339 — dark (conclusion: `cancelled`), 2026-12-26 01:26 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04)` → `Clippy no-ORT tract engine`
- Likely cause: methods 'encoded' and 'held_bytes' are never used (crates/xberg/src/extractors/ocr_page.rs:42)

<details><summary>End of the job log</summary>

```
    Checking wiremock v0.6.5
    Checking jsonschema v0.66.1
    Checking serial_test v4.0.1
    Checking tokio-test v0.4.6
    Checking qrcode v0.15.0
    Checking safetensors v0.8.0
error: function `extract_bytes` is never used
##[error]  --> crates/xberg/src/core/extractor/bytes.rs:73:21
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51877401328 — dark (conclusion: `failure`), 2026-12-26 01:26 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (elixir)` → `Run e2e tests`
- Likely cause: [elixir:e2e] ERROR task failed

<details><summary>End of the job log</summary>

```
[elixir]
[elixir] ..................
[elixir] Finished in 4.3 seconds (1.0s async, 3.2s sync)
[elixir] 115 tests, 4 failures
ERROR test failed: elixir — Command failed: cd e2e/elixir && for dir in docx html json pdf text xlsx images; do test -L $dir || ln -sf ../../test_documents/$dir $dir; done && XBERG_BUILD=1 mix test (env: LD_LIBRARY_PATH…
ERROR Command failed: cd e2e/elixir && for dir in docx html json pdf text xlsx images; do test -L $dir || ln -sf ../../test_documents/$dir $dir; done && XBERG_BUILD=1 mix test (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRIV…
[elixir:e2e] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51877401400 — dark (conclusion: `failure`), 2026-12-26 01:26 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Node` → `Test integrations against local Node binding`
- Likely cause: [integrations:ci:test:node-all] ERROR task failed

<details><summary>End of the job log</summary>

```
npm warn install-scripts   isolated-vm@6.1.2 (install: node-gyp-build || node-gyp rebuild --release -j max)
npm warn install-scripts
npm warn install-scripts Run `npm install-scripts ls` to review, or `npm install-scripts approve <pkg>` to allow.
> @xberg-io/n8n-nodes-xberg@2.0.0 build
> tsc && gulp build:icons
nodes/Xberg/Xberg.node.ts(102,7): error TS2353: Object literal may only specify known properties, and 'maxCharacters' does not exist in type 'ChunkingConfig'.
[integrations:ci:test:node-all] ERROR task failed
##[error]Process completed with exit code 2.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51877401307 — dark (conclusion: `failure`), 2026-12-26 01:26 UTC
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51877401778 — dark (conclusion: `failure`), 2026-12-26 01:26 UTC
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
