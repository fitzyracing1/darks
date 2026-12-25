<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9740 · **Generated:** 2026-12-25T18:36:20.961Z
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51811630470 — dark (conclusion: `cancelled`), 2026-12-25 16:04 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust tract-only (no-ORT)` → `Run ./.github/actions/qualify-ocr-orientation`
- Likely cause: run cancelled in job "Rust tract-only (no-ORT)"

<details><summary>End of the job log</summary>

```
test extractors::pdf::ocr::orientation_retry::tests::first_use::a_cached_model_is_ready_with_no_hub_request ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 10995 filtered out; finished in 0.51s
    Finished `test` profile [unoptimized] target(s) in 0.30s
     Running unittests src/lib.rs (target/debug/build/xberg/52b9c41702ce3c11/out/xberg-52b9c41702ce3c11)
running 1 test
test extractors::pdf::ocr::orientation_retry::tests::first_use::only_a_turned_page_is_recognized_a_second_time ... ok
test result: ok. 1 passed; 0 failed; 0 ignored; 0 measured; 10995 filtered out; finished in 14.37s
##[error]Process completed with exit code 1.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51811630481 — dark (conclusion: `cancelled`), 2026-12-25 16:04 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)` → `Post Setup Rust`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
##[end-action id=__52337866-b4ec-42ff-8f71-f26050b0114e.cache-tesseract-linux;outcome=success;conclusion=success;duration_ms=326]
##[start-action display=Set up mise;id=__92febdd9-70f3-4951-9595-24d340e39849.__xberg-io_actions]
##[start-action display=Install mise and tools;id=__92febdd9-70f3-4951-9595-24d340e39849.__xberg-io_actions.__jdx_mise-action]
##[end-action id=__92febdd9-70f3-4951-9595-24d340e39849.__xberg-io_actions.__jdx_mise-action;outcome=success;conclusion=success;duration_ms=171]
##[end-action id=__92febdd9-70f3-4951-9595-24d340e39849.__xberg-io_actions;outcome=success;conclusion=success;duration_ms=179]
##[start-action display=Cache Rust build artifacts;id=__92febdd9-70f3-4951-9595-24d340e39849.cache-rust]
[command]/usr/bin/tar --posix -cf cache.tzst --exclude cache.tzst -P -C /home/runner/work/xberg/xberg --files-from manifest.txt --use-compress-program zstdmt
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51811630456 — dark (conclusion: `cancelled`), 2026-12-25 16:04 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build Node package`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling scrypt v0.12.0
   Compiling crawlberg v2.1.1
   Compiling moka v0.12.16
   Compiling biblatex v0.12.0
   Compiling mathemascii v0.4.0
   Compiling serde_toon_format v0.3.0
   Compiling xberg-native-pdf v2.0.0 (/home/runner/work/xberg/xberg/crates/xberg-native-pdf)
##[error]The operation was canceled.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51816012445 — dark (conclusion: `cancelled`), 2026-12-25 16:39 UTC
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

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/51820681140 — dark (conclusion: `failure`), 2026-12-25 17:17 UTC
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
