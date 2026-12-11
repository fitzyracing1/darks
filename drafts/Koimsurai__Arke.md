<!-- dark-draft: Koimsurai/Arke -->
<!-- draft-state: ready -->
# Upstream issue draft: Koimsurai/Arke

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/Koimsurai/Arke/issues/new
- **Stars:** 9742 · **Generated:** 2026-12-11T18:40:52.476Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "ci" workflow failing on main since 2026-12-11
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **ci** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-11. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/Koimsurai/Arke/actions/runs/48755513891 — dark (conclusion: `failure`), 2026-12-11 09:35 UTC
- Dark since: 2026-12-11 09:35 UTC (first run of the current streak)
- Job / step: `coverage` → `test + coverage`
- Likely cause: error: process didn't exit successfully: 'C:\Users\runneradmin\.rustup\toolchains\1.100.0-x86_64-pc-windows-msvc\bin\cargo.exe nextest run --manifest-path D:\a\Arke\Arke\Cargo.toml --target-dir D:\a\Arke\Arke\target\llv…

<details><summary>End of the job log</summary>

```
   FLAKY 2/4 [   0.050s] (1822/3392) arke-app tests::thumbnails::per_file_icon_types_are_asked_per_file
   FLAKY 2/4 [  23.783s] (2350/3392) arke-app tests::top_bar::the_buttons_fold_by_the_width_alone
   FLAKY 3/4 [   0.204s] (2427/3392) arke-app tests::views::sections_follow_a_rename
   FLAKY 2/2 [   6.116s] (2832/3392) arke-core thumbs::tests::a_large_portrait_photo_is_shrunk_before_it_is_turned
  TRY 4 FAIL [   0.225s] (1968/3392) arke-app tests::windows::a_tab_pinned_then_closed_with_the_window_comes_back
error: test run failed
error: process didn't exit successfully: `C:\Users\runneradmin\.rustup\toolchains\1.100.0-x86_64-pc-windows-msvc\bin\cargo.exe nextest run --manifest-path D:\a\Arke\Arke\Cargo.toml --target-dir D:\a\Arke\Arke\target\llv…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Arke!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
