<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9631 · **Generated:** 2026-11-29T18:37:46.113Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI E2E", "CI Rust", "CI Integrations")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46275007325 — dark (conclusion: `cancelled`), 2026-11-29 14:50 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `E2E (csharp)` → `Run e2e tests`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling rustix v1.1.6
   Compiling num-conv v0.2.2
   Compiling zstd-safe v8.4.0
   Compiling zerovec v0.11.9
   Compiling deranged v0.5.9
   Compiling time-macros v0.2.32
   Compiling powerfmt v0.2.1
##[error]The operation was canceled.
```

</details>

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46275007385 — dark (conclusion: `cancelled`), 2026-11-29 14:50 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04-arm)` → `Run tests`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name docx_numbered_list_formats --edition=2024 crates/xberg/tests/docx_numbered_list_formats.rs --error-format=js…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name docx_ocr_integration_test --edition=2024 crates/xberg/tests/docx_ocr_integration_test.rs --error-format=json…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name docx_output_format --edition=2024 crates/xberg/tests/docx_output_format.rs --error-format=json --json=diagno…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name docx_paragraph_public_api --edition=2024 crates/xberg/tests/docx_paragraph_public_api.rs --error-format=json…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name docx_plain_content --edition=2024 crates/xberg/tests/docx_plain_content.rs --error-format=json --json=diagno…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name docx_relationship_traversal --edition=2024 crates/xberg/tests/docx_relationship_traversal.rs --error-format=…
     Running `sccache /home/runner/.rustup/toolchains/1.100.0-aarch64-unknown-linux-gnu/bin/rustc --crate-name docx_word_footnote_ids --edition=2024 crates/xberg/tests/docx_word_footnote_ids.rs --error-format=json --jso…
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46275007391 — dark (conclusion: `cancelled`), 2026-11-29 14:50 UTC
- Dark since: 2026-11-29 09:12 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build Node package`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling model2vec-rs v0.5.1
   Compiling liter-llm v2.7.8
   Compiling aes-gcm v0.11.1
   Compiling symphonia v0.6.1
   Compiling unhwp v0.24.1
   Compiling infer v0.22.0
   Compiling nom-exif v3.8.0
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
