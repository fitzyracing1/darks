<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9713 · **Generated:** 2026-12-17T00:49:18.339Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- CI E2E (`.github/workflows/ci-e2e.yaml`): [issue #4315](https://github.com/xberg-io/xberg/issues/4315) "ci(e2e): nine E2E legs fail on main"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 6 workflows dark on main ("CI Rust", "CI Integrations", "CI NLI Advisories", +3 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49922660348 — dark (conclusion: `cancelled`), 2026-12-16 22:37 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust test shard coverage` → `Setup Rust`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
 * [new ref]         b98fb19e68e42b24b956cf659d6e7eca11b78e11 -> origin/main
  origin/main
b98fb19e68e42b24b956cf659d6e7eca11b78e11
Switched to a new branch 'main'
branch 'main' set up to track 'origin/main'.
b98fb19e68e42b24b956cf659d6e7eca11b78e11
##[start-action display=Setup Rust;id=__xberg-io_actions.__run]
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49922660353 — dark (conclusion: `cancelled`), 2026-12-16 22:37 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Setup Rust`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
warn: to install the active toolchain, use `rustup install` instead
warn: see <https://github.com/rust-lang/rustup/issues/4836> for more info
1.100.1-x86_64-unknown-linux-gnu (overridden by '/home/runner/work/xberg/xberg/rust-toolchain.toml')
info: component rustfmt is up to date
info: component clippy is up to date
info: component rust-src is up to date
info: downloading component llvm-tools
##[error]The operation was canceled.
```

</details>

### CI NLI Advisories (`.github/workflows/ci-nli-advisories.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49224057245 — dark (conclusion: `failure`), 2026-12-14 06:03 UTC
- Dark since: 2026-12-14 06:03 UTC (first run of the current streak)
- Job / step: `audit` → `Check current advisories against the leaf lock`
- Likely cause: advisories FAILED, bans ok, licenses ok, sources ok

<details><summary>End of the job log</summary>

```
   │
10 │   { id = "RUSTSEC-2026-0543", reason = "unmaintained only, no safe upgrade; chrono arrives through hf-hub's xet-client and xet-runtime with no maintained drop-in replacement yet." },
   │           ━━━━━━━━━━━━━━━━━             ────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────── ignore reason
   │           │
   │           no crate matched advisory criteria
[nli:audit] ERROR task failed
advisories FAILED, bans ok, licenses ok, sources ok
##[error]Process completed with exit code 1.
```

</details>

### CI Focused PR (`.github/workflows/ci-focused-pr.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49922715373 — dark (conclusion: `failure`), 2026-12-16 22:37 UTC
- Dark since: 2026-12-16 01:17 UTC (first run of the current streak)
- Job / step: `Word check of the changed formats` → `Read the documents and compare them with the reference`
- Likely cause: CHECKED 3777 documents, 0 noisy, 521 findings, lists in /home/runner/work/_temp/words

<details><summary>End of the job log</summary>

```
LOST vendored/pdfplumber/pdfs/WARN-Report-for-7-1-2015-to-03-25-2016.pdf _ x1
LOST vendored/python-docx/having-images.docx A x2
LOST vendored/unstructured/msg/fake-email-multiple-attachments.msg AK x1
LOST vendored/unstructured/msg/fake-email-multiple-attachments.msg V x2
LOST vendored/unstructured/msg/fake-email-multiple-attachments.msg WL x1
LOST vendored/unstructured/msg/fake-email-multiple-attachments.msg snowflake x1
CHECKED 3777 documents, 0 noisy, 521 findings, lists in /home/runner/work/_temp/words
##[error]Process completed with exit code 1.
```

</details>

### CI Corpus Baseline (`.github/workflows/ci-corpus-baseline.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49709600616 — dark (conclusion: `failure`), 2026-12-16 03:23 UTC
- Dark since: 2026-12-16 03:23 UTC (first run of the current streak)
- Job / step: `Check shard 1/2` → `Read the documents of shard 1/2 and compare them with the reference`
- Likely cause: CHECKED 1888 documents, 0 noisy, 251 findings, lists in /home/runner/work/_temp/words

<details><summary>End of the job log</summary>

```
LOST pdf/regression_pages/arxiv-2403.02894v1-p2.pdf y x1
LOST vendored/docling/docx/docx_grouped_images.docx ie x1
LOST vendored/docling/docx/docx_grouped_images.docx x x1
LOST vendored/pdfplumber/pdf/WARN-Report-for-7-1-2015-to-03-25-2016.pdf _ x1
LOST vendored/pdfplumber/pdfs/WARN-Report-for-7-1-2015-to-03-25-2016.pdf _ x1
LOST vendored/python-docx/having-images.docx A x2
CHECKED 1888 documents, 0 noisy, 251 findings, lists in /home/runner/work/_temp/words
##[error]Process completed with exit code 1.
```

</details>

### CI Lint (`.github/workflows/ci-lint.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49922716104 — dark (conclusion: `failure`), 2026-12-16 22:37 UTC
- Dark since: 2026-12-16 22:35 UTC (first run of the current streak)
- Job / step: `Generated e2e suites freshness` → `Verify generated e2e suites are current`
- Likely cause: [e2e:verify] ERROR task failed

<details><summary>End of the job log</summary>

```
 // To verify freshness: alef verify
 import { describe, expect, it } from "vitest";
-import { extract, clearValidators, listValidators, WasmAccelerationConfig, WasmBedrockConfig, WasmBrowserConfig, WasmCaptioningConfig, WasmChunkClassificationConfig, WasmChunkClassificationDefinition, WasmChunkingConfi…
+import { extract, clearValidators, listValidators, WasmAccelerationConfig, WasmBedrockConfig, WasmBrowserConfig, WasmCaptioningConfig, WasmChunkClassificationConfig, WasmChunkClassificationDefinition, WasmChunkingConfi…
 process.env.CRAWLBERG_ALLOW_PRIVATE_NETWORK ??= "true";
 process.env.RUST_MIN_STACK ??= "16777216";
[e2e:verify] ERROR task failed
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
