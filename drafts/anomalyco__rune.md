<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10531 · **Generated:** 2026-12-13T18:41:08.830Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Skipped: upstream already tracking

- Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`): [issue #4030](https://github.com/anomalyco/rune/issues/4030) "CI: expand linux-windows-tests.yml beyond --lib and diagnose post-#3814 Linux runner loss"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("check", "www", "macOS tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49146366853 — dark (conclusion: `cancelled`), 2026-12-13 18:22 UTC
- Dark since: 2026-12-11 15:49 UTC (first run of the current streak)
- Job / step: `windows-check` → `Run cargo check -p rune -p rune-headless -p rune-kit -p rune-notify -p rune-speech`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
Received 427819008 of 440394416 (97.1%), 127.9 MBs/sec
Received 440394416 of 440394416 (100.0%), 126.7 MBs/sec
Cache Size: ~420 MB (440394416 B)
[command]"C:\Program Files\Git\usr\bin\tar.exe" -xf D:/a/_temp/f313eec9-e57d-4844-ac09-4a9e704aed31/cache.tzst -P -C D:/a/rune/rune --force-local --use-compress-program "zstd -d"
Cache restored successfully
Restored from cache key "v0-rust-windows-check-Windows_NT-x64-775137bf-66defdd0" full match: true.
    Updating crates.io index
##[error]The operation was canceled.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49146366868 — dark (conclusion: `cancelled`), 2026-12-13 18:22 UTC
- Dark since: 2026-12-12 07:59 UTC (first run of the current streak)
- Job / step: `build` → `Test the page`
- Likely cause: Canceling since a higher priority waiting request for www-dev exists

<details><summary>End of the job log</summary>

```
   Compiling icu_properties_data v2.3.0
   Compiling unicode-width v0.2.2
   Compiling codespan-reporting v0.13.1
   Compiling bit-set v0.10.0
   Compiling rune-core v0.0.1 (/home/runner/work/rune/rune/crates/rune-core)
   Compiling read-fonts v0.41.0
   Compiling half v2.7.1
##[error]The operation was canceled.
```

</details>

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49111464661 — dark (conclusion: `failure`), 2026-12-13 12:48 UTC
- Dark since: 2026-12-13 12:48 UTC (first run of the current streak)
- Job / step: `test` → `Run cargo test -p rune -p rune-core -p rune-paint -p rune-present -p rune-preview -p rune-render -p rune-edit -p rune-gpu -p rune-image -p rune-media -p rune-speech -p rune-spell -p rune-text -p rune-transfer -p rune-headless -p rune-mermaid -p rune-kit-core -p rune-kit --features rune/speech,rune/test-gpu-counters,rune-gpu/test-gpu-counters,rune-kit/markdown,rune-kit/mermaid --no-fail-fast`
- Likely cause: error: could not compile 'rune' (lib test) due to 1 previous error; 16 warnings emitted

<details><summary>End of the job log</summary>

```
    |
314 |         let mut guard = SyncResizeGuard::enter(&mut shared_host).expect("enter with materials");
    |             ----^^^^^
    |             |
    |             help: remove this `mut`
warning: `rune` (lib test) generated 16 warnings (6 duplicates)
error: could not compile `rune` (lib test) due to 1 previous error; 16 warnings emitted
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
