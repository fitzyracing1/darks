<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 9505 · **Generated:** 2026-12-04T18:40:59.978Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("Linux and Windows tests", "site")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/47337166762 — dark (conclusion: `failure`), 2026-12-04 12:45 UTC
- Dark since: 2026-12-02 07:01 UTC (first run of the current streak)
- Job / step: `linux-tests` → `Run unit test suites (lavapipe)`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
test tests::system_fonts_include_fontconfig_files ... ok
test tests::ui_monospace_with_no_mono_font_falls_back_to_sans ... ok
test layout::tabular::tests::differential_sweep_inter_tnum_all_digits_positions_and_formats ... ok
test quality_tests::four_hundred_scales_never_exhaust_the_atlas_or_poison_glyphs ... ok
test result: ok. 436 passed; 0 failed; 6 ignored; 0 measured; 0 filtered out; finished in 7.00s
error: 1 target failed:
    `-p rune --lib`
##[error]Process completed with exit code 101.
```

</details>

### site (`.github/workflows/site.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/47338233611 — dark (conclusion: `failure`), 2026-12-04 12:52 UTC
- Dark since: 2026-12-04 12:52 UTC (first run of the current streak)
- Job / step: `deploy` → `Run bun run deploy:dev`
- Likely cause: at new ShellPromise (native:75:16) (native:75)

<details><summary>End of the job log</summary>

```
}
ShellError: Failed with exit code 1
 exitCode: 1,
   stdout: "\u001B[36mvite v8.1.3 \u001B[32mbuilding ssr environment for dev...\u001B[36m\u001B[39m\n\u001B[2K\rtransforming...✓ 5 modules transformed.\nrendering chunks...\ncomputing gzip size...\n.cloudflare/output/v0…
   stderr: "\u001B[31m✗\u001B[39m Build failed in 90ms\n\u001B[31merror during build:\n\u001B[31mBuild failed with 1 error:\n\n[plugin rune-snippets]\nError: snippet \"app-main\": examples/settings/src/main.rs: no line …
      at new ShellPromise (native:75:16)
      at BunShell (native:195:35)
##[error]
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
