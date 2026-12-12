<!-- dark-draft: xberg-io/xberg -->
<!-- draft-state: ready -->
# Upstream issue draft: xberg-io/xberg

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/xberg-io/xberg/issues/new
- **Stars:** 9695 · **Generated:** 2026-12-12T18:39:36.010Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI Rust", "CI E2E", "CI Integrations")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI Rust (`.github/workflows/ci-rust.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49000562535 — dark (conclusion: `cancelled`), 2026-12-12 16:55 UTC
- Dark since: 2026-11-20 07:25 UTC (first run of the current streak)
- Job / step: `Chunking scaling guard` → `Fetch test_documents fixtures`
- Likely cause: Canceling since a higher priority waiting request for ci-rust-refs/heads/main exists

<details><summary>End of the job log</summary>

```
fetched: e48d1ffa1c4e93c0e161ba18b07a0a8aba42552c16dd4a49ff78d26084b58c53
fetched: e483db7373e0595ad9df25c1930b2068c73fdbfd62654e7907d214e83e21da81
fetched: e2ac6107d60e6fedbc17409b785fde09bf27a779a449307193e293870e96358e
downloading: https://storage.googleapis.com/xberg-test-documents/objects/e5626924a53af4cf790190e120bf9ae81c0096029133b5479d379b4132888952
fetched: e49e531fa6078545f6f1aeb3a11427a50bea27ef05ae576c3c602b6b1cc19589
downloading: https://storage.googleapis.com/xberg-test-documents/objects/e5650f10bdc8aa85c5ceba22477c86a878b3e4194c13ce6b411a01ceed0a0ded
downloading: https://storage.googleapis.com/xberg-test-documents/objects/e5c62df5dab5c87b6a015ef3d43597074d1eec433b15f51aec63b8582d0e4ab4
##[error]The operation was canceled.
```

</details>

### CI E2E (`.github/workflows/ci-e2e.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49000562465 — dark (conclusion: `cancelled`), 2026-12-12 16:55 UTC
- Dark since: 2026-12-04 07:58 UTC (first run of the current streak)
- Job / step: `Build FFI (x86_64-unknown-linux-gnu)` → `Install system dependencies`
- Likely cause: Canceling since a higher priority waiting request for ci-e2e-refs/heads/main exists

<details><summary>End of the job log</summary>

```
[ 22%] Building C object src/CMakeFiles/leptonica.dir/conncomp.c.o
[ 23%] Building C object src/CMakeFiles/leptonica.dir/convertfiles.c.o
[ 24%] Building C object src/CMakeFiles/leptonica.dir/convolve.c.o
[ 24%] Building C object src/CMakeFiles/leptonica.dir/correlscore.c.o
[ 25%] Building C object src/CMakeFiles/leptonica.dir/dewarp1.c.o
[ 25%] Building C object src/CMakeFiles/leptonica.dir/dewarp2.c.o
[ 26%] Building C object src/CMakeFiles/leptonica.dir/dewarp3.c.o
##[error]The operation was canceled.
```

</details>

### CI Integrations (`.github/workflows/ci-integrations.yaml`)

- Latest run on `main`: https://github.com/xberg-io/xberg/actions/runs/49000562409 — dark (conclusion: `cancelled`), 2026-12-12 16:55 UTC
- Dark since: 2026-12-09 03:39 UTC (first run of the current streak)
- Job / step: `Build local integration bindings` → `Install system dependencies`
- Likely cause: Canceling since a higher priority waiting request for ci-integrations-refs/heads/main exists

<details><summary>End of the job log</summary>

```
-- Detecting C compile features - done
-- Found ZLIB: /usr/lib/x86_64-linux-gnu/libz.so (found version "1.3.1")
-- Found PNG: /usr/lib/x86_64-linux-gnu/libpng.so (found version "1.6.57")
-- Found JPEG: /usr/lib/x86_64-linux-gnu/libjpeg.so (found version "80")
-- Found TIFF: /usr/lib/x86_64-linux-gnu/libtiff.so (found version "4.7.0")
-- Found GIF: /usr/lib/x86_64-linux-gnu/libgif.so (found suitable version "5.2.2", minimum required is "5")
-- Performing Test CMAKE_HAVE_LIBC_PTHREAD
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining xberg!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
