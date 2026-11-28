<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9627 · **Generated:** 2026-11-28T18:36:47.612Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("CI E2E", "CI Rust", "CI NLI Advisories", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46160806422 — dark (conclusion: `cancelled`), 2026-11-28 15:37 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Build FFI (aarch64-unknown-linux-gnu)` → `Build CLI`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling lru v0.19.2
   Compiling jotdown v0.10.0
   Compiling similar v3.2.1
   Compiling org v0.3.1
   Compiling minijinja v3.1.0
   Compiling xberg-cli v1.5.5 (/home/runner/work/xberg/xberg/crates/xberg-cli)
   Compiling clap_complete v4.6.12
##[error]The operation was canceled.
```

</details>

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46160806362 — dark (conclusion: `cancelled`), 2026-11-28 15:37 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust tract-only (no-ORT)` → `Run ./.github/actions/qualify-ocr-orientation`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
test cached_file_recovers_when_osd_is_installed_without_changing_the_configuration ... ok
test caller_psm1_word_elements_on_an_upside_down_page_carry_no_internal_marker ... ok
test explicit_language_block_recovers_the_counterclockwise_source_grid ... ok
test explicit_language_block_recovers_the_upside_down_source_grid ... ok
test explicit_language_block_recovers_without_classifier_features ... ok
test prose::explicit_language_block_abstains_on_extra_prose_regions ... ok
test prose::explicit_language_block_recovers_the_sideways_source_paragraph ... ok
##[error]The operation was canceled.
```

</details>

### CI NLI Advisories (`.github/workflows/ci-nli-advisories.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/45121504863 — dark (conclusion: `failure`), 2026-11-23 06:02 UTC
- Dark since: 2026-11-23 06:02 UTC (first run of the current streak)
- Job / step: `audit` → `Check current advisories against the leaf lock`
- Likely cause: [nli:audit] ERROR task failed

<details><summary>End of the job log</summary>

```
         ├── xet-core-structures v1.8.1
         │   ├── hf-xet v1.8.1 (*)
         │   ├── xet-client v1.8.1 (*)
         │   └── xet-data v1.8.1 (*)
         └── xet-data v1.8.1 (*)
advisories FAILED, bans ok, licenses ok, sources ok
[nli:audit] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46160806382 — dark (conclusion: `cancelled`), 2026-11-28 15:37 UTC
- Dark since: 2026-11-28 07:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build Node package`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling multiversion_no_op v1.0.0
   Compiling core_detect v1.0.0
   Compiling zstd v0.14.5
   Compiling rustls-pki-types v1.16.0
   Compiling num-integer v0.1.47
   Compiling sha2 v0.11.2
   Compiling tokio-util v0.7.20
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
