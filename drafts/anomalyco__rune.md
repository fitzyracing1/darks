<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10979 · **Generated:** 2026-12-17T12:38:58.365Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "site", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50048724739 — dark (conclusion: `failure`), 2026-12-17 12:05 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 2 (rune-core-suite)` → `Run unified rune unit, integration, motion stability, and macos_harness tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.011s] (14216/14217) rune::integration wayland_csd_title::wayland_csd_features_stay_default_on_compat_noops_without_sctk_adwaita
        PASS [   0.008s] (14217/14217) rune::integration window_panel_compat::window_panel_builders_preserve_exhaustive_literals_and_default_inference
────────────
     Summary [ 316.644s] 14217 tests run: 14215 passed, 2 failed, 36 skipped
        FAIL [   0.096s] ( 1738/14217) rune native_menu::tests::macos_app_menu_title_does_not_duplicate_app_menu
        FAIL [   0.041s] (11871/14217) rune render::test_suites::metallib_suite::tests::precompiled_uber_metallib_is_fresh
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### site (`.github/workflows/site.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50010968625 — dark (conclusion: `failure`), 2026-12-17 08:31 UTC
- Dark since: 2026-12-16 22:55 UTC (first run of the current streak)
- Job / step: `deploy` → `Run bun run deploy:dev`
- Likely cause: at new ShellPromise (native:75:16) (native:75)

<details><summary>End of the job log</summary>

```
}
ShellError: Failed with exit code 1
 exitCode: 1,
   stdout: "\u001B[36mvite v8.1.3 \u001B[32mbuilding ssr environment for dev...\u001B[36m\u001B[39m\n\u001B[2K\rtransforming...✓ 5 modules transformed.\nrendering chunks...\ncomputing gzip size...\n.cloudflare/output/v0…
   stderr: "\u001B[31m✗\u001B[39m Build failed in 92ms\n\u001B[31merror during build:\n\u001B[31mBuild failed with 1 error:\n\n[plugin rune-snippets]\nError: snippet \"app-main\": examples/settings/src/main.rs: no line …
      at new ShellPromise (native:75:16)
      at BunShell (native:195:35)
##[error]
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50028437932 — dark (conclusion: `failure`), 2026-12-17 10:10 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Linux — Shard 4 (tools-and-matrix)` → `Feature-matrix check and Clippy loops (moved off PRs)`
- Likely cause: error: could not compile 'rune-kit-core' (lib test) due to 2 previous errors

<details><summary>End of the job log</summary>

```
    |
796 |     let (mut rt_b, map_b) = make();
    |          ^^^^^^^^ help: if this is intentional, prefix it with an underscore: `_rt_b`
    |
    = note: `-D unused-variables` implied by `-D warnings`
    = help: to override `-D warnings` add `#[allow(unused_variables)]`
error: could not compile `rune-kit-core` (lib test) due to 2 previous errors
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
