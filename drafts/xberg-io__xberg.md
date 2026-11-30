<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9636 · **Generated:** 2026-11-30T18:42:55.068Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 5 workflows dark on main ("CI E2E", "CI Rust", "CI Integrations", +2 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46429185965 — dark (conclusion: `cancelled`), 2026-11-30 13:31 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `E2E (ruby)` → `Compile Ruby native extension`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling lru v0.19.2
   Compiling magnus-macros v0.9.1
   Compiling jotdown v0.10.0
   Compiling org v0.3.1
   Compiling xberg-rb v1.5.5 (/home/runner/work/xberg/xberg/packages/ruby/ext/xberg_rb/native)
   Compiling minijinja v3.1.0
   Compiling similar v3.2.1
##[error]The operation was canceled.
```

</details>

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46429185617 — dark (conclusion: `cancelled`), 2026-11-30 13:31 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-24.04)` → `Run tests`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
test english_only_keeps_the_unverified_ocr_read ... ok
test refuses_wrong_unicode_even_when_font_glyph_and_scan_are_unchanged ... ok
test result: ok. 7 passed; 0 failed; 9 ignored; 0 measured; 0 filtered out; finished in 45.17s
     Running `/home/runner/work/xberg/xberg/target/debug/build/xberg/0c0a731bef7b46dc/out/pdf_label_scan_over_image_budget-0c0a731bef7b46dc`
running 9 tests
test explicit_pipeline_keeps_the_retry_read_and_warns_too ... ok
test a_downscaled_but_legible_retry_read_is_kept_with_the_warning ... ok
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46429185636 — dark (conclusion: `cancelled`), 2026-11-30 13:31 UTC
- Dark since: 2026-11-29 09:12 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Build and stage Java binding`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling fs2 v0.4.3
   Compiling memmap2 v0.9.12
   Compiling strsim v0.11.1
   Compiling jotdown v0.10.0
   Compiling similar v3.2.1
   Compiling org v0.3.1
   Compiling minijinja v3.1.0
##[error]The operation was canceled.
```

</details>

### CI Docker (`.github/workflows/ci-docker.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46429185588 — dark (conclusion: `failure`), 2026-11-30 13:31 UTC
- Dark since: 2026-11-29 19:18 UTC (first run of the current streak)
- Job / step: `Docker (full)` → `Build Docker image`
- Likely cause: buildx failed with: failed to build: failed to solve: process "/bin/sh -c echo /usr/local/lib >/etc/ld.so.conf.d/00-xberg-ocr.conf && ldconfig &&     test -f /usr/local/lib/libheif.so.1 &&     python3 /opt/xberg-release/verify_no_gpl_codecs

<details><summary>End of the job log</summary>

```
 250 | >>>     test -n "$tessdata" && \
 251 | >>>     bash /opt/xberg-ocr/verify-ocr-fixture.sh /usr/local/bin/tesseract "$(dirname "$tessdata")"
 252 |
--------------------
ERROR: failed to build: failed to solve: process "/bin/sh -c echo /usr/local/lib >/etc/ld.so.conf.d/00-xberg-ocr.conf && ldconfig &&     test -f /usr/local/lib/libheif.so.1 &&     python3 /opt/xberg-release/verify_no_gp…
builder-1d9d0b18-cc13-4d7f-86c2-7c1e9c264105/builder-1d9d0b18-cc13-4d7f-86c2-7c1e9c2641050/99l62vn7ofocruztyptiukh5j
Build summary supported!
##[error]buildx failed with: failed to build: failed to solve: process "/bin/sh -c echo /usr/local/lib >/etc/ld.so.conf.d/00-xberg-ocr.conf && ldconfig &&     test -f /usr/local/lib/libheif.so.1 &&     python3 /opt/xber…
```

</details>

### CI Pdfium Scheduled (`.github/workflows/ci-pdfium-scheduled.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/46360207440 — dark (conclusion: `failure`), 2026-11-30 05:31 UTC
- Dark since: 2026-11-30 05:31 UTC (first run of the current streak)
- Job / step: `Pinned build (macos-26)` → `Test against the pinned build`
- Likely cause: [pdfium:test] ERROR task failed

<details><summary>End of the job log</summary>

```
  |
  = note: `#[warn(linker_messages)]` on by default
  = note: the `linker_messages` lint ignores `-D warnings`
error: `xberg` (lib test) generated 1 warning
error: warnings are denied by `build.warnings` configuration
Finished in 394.29s
[pdfium:test] ERROR task failed
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
