<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9739 · **Generated:** 2026-12-25T12:39:41.964Z
- Nothing in this file has been sent anywhere.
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51758786622 — dark (conclusion: `cancelled`), 2026-12-25 08:55 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust tests (ubuntu-24.04-arm, lib-and-integration-0)` → `Run tests (lib,integration, shard 0/2)`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
test a_wrong_mapped_layer_drawn_over_a_full_page_picture_is_still_read_by_ocr has been running for over 60 seconds
test a_wrong_mapped_layer_drawn_over_a_full_page_picture_is_still_read_by_ocr ... ok
test result: ok. 15 passed; 0 failed; 1 ignored; 0 measured; 0 filtered out; finished in 64.95s
     Running `/home/runner/work/xberg/xberg/target/debug/build/xberg/46d3e62047e5fdc6/out/picture_labels_4502-46d3e62047e5fdc6`
running 3 tests
test helpers::tests::test_get_test_documents_dir ... ok
test helpers::tests::test_test_documents_available ... ok
##[error]The operation was canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51758786637 — dark (conclusion: `cancelled`), 2026-12-25 08:55 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `E2E (ruby)` → `Run e2e tests`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling xet-data v1.8.2
   Compiling hf-xet v1.8.2
   Compiling hf-hub v1.0.0
   Compiling xberg-candle-ocr v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-candle-ocr)
   Compiling sceptre v0.11.0
   Compiling xberg v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg)
   Compiling xberg-rb v2.0.0 (/home/runner/work/xberg/xberg/packages/ruby/ext/xberg_rb/native)
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51758786538 — dark (conclusion: `failure`), 2026-12-25 08:55 UTC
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51758786548 — dark (conclusion: `failure`), 2026-12-25 08:55 UTC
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51758786928 — dark (conclusion: `failure`), 2026-12-25 08:55 UTC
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
