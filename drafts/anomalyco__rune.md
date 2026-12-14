<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10608 · **Generated:** 2026-12-14T12:47:07.984Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("check", "www", "clippy")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49287018291 — dark (conclusion: `cancelled`), 2026-12-14 12:32 UTC
- Dark since: 2026-12-11 15:49 UTC (first run of the current streak)
- Job / step: `windows-check` → `Run cargo check -p rune -p rune-headless -p rune-kit -p rune-notify -p rune-speech`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
Received 662700032 of 705665365 (93.9%), 77.4 MBs/sec
Received 705665365 of 705665365 (100.0%), 73.1 MBs/sec
Cache Size: ~673 MB (705665365 B)
[command]"C:\Program Files\Git\usr\bin\tar.exe" -xf D:/a/_temp/aac15307-0f60-43d3-8277-4fa7e2a5c2b9/cache.tzst -P -C D:/a/rune/rune --force-local --use-compress-program "zstd -d"
Cache restored successfully
Restored from cache key "v0-rust-windows-check-Windows_NT-x64-775137bf-207287d9" full match: true.
    Updating crates.io index
##[error]The operation was canceled.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49287018235 — dark (conclusion: `cancelled`), 2026-12-14 12:32 UTC
- Dark since: 2026-12-14 01:11 UTC (first run of the current streak)
- Job / step: `build` → `Test the page`
- Likely cause: Canceling since a higher priority waiting request for www-dev exists

<details><summary>End of the job log</summary>

```
   Compiling yoke-derive v0.8.4
   Compiling bytemuck v1.25.2
   Compiling zerovec-derive v0.11.7
   Compiling zerofrom v0.1.8
   Compiling displaydoc v0.2.7
   Compiling yoke v0.8.4
   Compiling thiserror-impl v2.0.21
##[error]The operation was canceled.
```

</details>

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49287018271 — dark (conclusion: `cancelled`), 2026-12-14 12:32 UTC
- Dark since: 2026-12-14 06:14 UTC (first run of the current streak)
- Job / step: `clippy` → `Run cargo clippy --workspace --all-targets`
- Likely cause: Canceling since a higher priority waiting request for clippy-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
   --> crates/rune/src/el.rs:132:67
    |
132 | pub(crate) use text_spec::{Elide, Extract, InlineAnchor, LinkIds, StyleRef, TextCold, TextDir, TextDirEvent, TextFlags, TextRare, T...
    |                                                                   ^^^^^^^^
    |
    = note: `#[warn(unused_imports)]` (part of `#[warn(unused)]`) on by default
warning: `rune-render` (lib test) generated 3 warnings (3 duplicates)
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
