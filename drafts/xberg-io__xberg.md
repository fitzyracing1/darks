<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9739 · **Generated:** 2026-12-25T06:43:14.180Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- CI Integrations (`.github/workflows/ci-integrations.yaml`): [issue #5124](https://github.com/xberg-io/xberg/issues/5124) "fix(integrations): the n8n integration does not compile after the chunk size setting was renamed", [issue #5125](https://github.com/xberg-io/xberg/issues/5125) "fix(integrations): table metadata in Spring AI no longer holds the Markdown text"
- CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`): [issue #5028](https://github.com/xberg-io/xberg/issues/5028) "bug(pdf): 11 PDF documents lose words", [issue #5097](https://github.com/xberg-io/xberg/issues/5097) "bug(pdf): 18 PDF documents lose words"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("CI Rust", "CI E2E", "CI Focused PR", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51696899720 — dark (conclusion: `cancelled`), 2026-12-25 00:49 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (macos-26)` → `Clippy no-ORT tract engine`
- Likely cause: methods 'encoded' and 'held_bytes' are never used (crates/xberg/src/extractors/ocr_page.rs:42)

<details><summary>End of the job log</summary>

```
    Checking safetensors v0.8.0
    Checking tract-nnef v0.23.12
    Checking tract-hir v0.23.12
    Checking tract-extra v0.23.12
    Checking tract-onnx-opl v0.23.12
    Checking tract-onnx v0.23.12
error: function `extract_bytes` is never used
##[error]  --> crates/xberg/src/core/extractor/bytes.rs:73:21
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51696899578 — dark (conclusion: `failure`), 2026-12-25 00:49 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (elixir)` → `Run e2e tests`
- Likely cause: [elixir:e2e] ERROR task failed

<details><summary>End of the job log</summary>

```
[elixir]
[elixir] ...................
[elixir] Finished in 3.8 seconds (0.9s async, 2.8s sync)
[elixir] 115 tests, 4 failures
ERROR test failed: elixir — Command failed: cd e2e/elixir && for dir in docx html json pdf text xlsx images; do test -L $dir || ln -sf ../../test_documents/$dir $dir; done && XBERG_BUILD=1 mix test (env: LD_LIBRARY_PATH…
ERROR Command failed: cd e2e/elixir && for dir in docx html json pdf text xlsx images; do test -L $dir || ln -sf ../../test_documents/$dir $dir; done && XBERG_BUILD=1 mix test (env: LD_LIBRARY_PATH, CRAWLBERG_ALLOW_PRIV…
[elixir:e2e] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51696899607 — dark (conclusion: `failure`), 2026-12-25 00:49 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Shipped license graphs` → `Check the third-party notice bundle is current`
- Likely cause: /home/runner/work/xberg/xberg/THIRD_PARTY_LICENSES.md is stale at line 14:

<details><summary>End of the job log</summary>

```
ok   xberg-wasm (default): 0 errors, 46 warnings, 743 licenses accepted
ok   xberg-swift (default): 0 errors, 27 warnings, 863 licenses accepted
ok   xberg-dart (default): 0 errors, 29 warnings, 863 licenses accepted
ok   xberg_nif (default): 0 errors, 34 warnings, 827 licenses accepted
ok   xberg-rb (default): 0 errors, 31 warnings, 841 licenses accepted
checked 12 graphs; 14 license exceptions, each matched by at least one graph
[notices:check] $ python3 scripts/ci/generate-notices.py --check
##[error]/home/runner/work/xberg/xberg/THIRD_PARTY_LICENSES.md is stale at line 14:
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51722768116 — dark (conclusion: `failure`), 2026-12-25 04:13 UTC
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
