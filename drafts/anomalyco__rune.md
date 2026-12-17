<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 11159 · **Generated:** 2026-12-17T18:36:26.750Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "site", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50121507495 — dark (conclusion: `failure`), 2026-12-17 18:04 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 3 (kit-and-web-apps)` → `Run rune-kit, rune-headless, rune-mermaid, rune-www, and kit-gallery tests`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.072s] (3761/3763) rune-www tests::the_breakpoint_follows_the_window
        PASS [   0.192s] (3762/3763) rune-www tests::every_breakpoint_builds_the_same_tree
        PASS [   1.887s] (3763/3763) rune-mermaid canvas::parts::tests::routes_keep_their_labels_and_ports_through_both_turns
────────────
     Summary [  34.151s] 3763 tests run: 3762 passed, 1 failed, 7 skipped
        FAIL [   0.064s] (2096/3763) rune-kit-core markdown::block_window_tests::windowed_copy_parses_chunked_streaming_list_endpoints
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

### site (`.github/workflows/site.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50093562070 — dark (conclusion: `failure`), 2026-12-17 15:50 UTC
- Dark since: 2026-12-16 22:55 UTC (first run of the current streak)
- Job / step: `deploy` → `Run bun run deploy:dev`
- Likely cause: at new ShellPromise (native:75:16) (native:75)

<details><summary>End of the job log</summary>

```
}
ShellError: Failed with exit code 1
 exitCode: 1,
   stdout: "\u001B[36mvite v8.1.3 \u001B[32mbuilding ssr environment for dev...\u001B[36m\u001B[39m\n\u001B[2K\rtransforming...✓ 5 modules transformed.\nrendering chunks...\ncomputing gzip size...\n.cloudflare/output/v0…
   stderr: "\u001B[31m✗\u001B[39m Build failed in 67ms\n\u001B[31merror during build:\n\u001B[31mBuild failed with 1 error:\n\n[plugin rune-snippets]\nError: snippet \"app-main\": examples/settings/src/main.rs: no line …
      at new ShellPromise (native:75:16)
      at BunShell (native:195:35)
##[error]
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/50097652196 — dark (conclusion: `failure`), 2026-12-17 16:11 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Job / step: `Windows — Shard 1 (foundation)` → `Run foundation crate tests (WARP)`
- Likely cause: warning: build failed, waiting for other jobs to finish...

<details><summary>End of the job log</summary>

```
    |     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ evaluation of `layers::tiles::_` failed here
For more information about this error, try `rustc --explain E0080`.
error: could not compile `rune-render-fx` (lib) due to 1 previous error
warning: build failed, waiting for other jobs to finish...
warning: `rune-text` (lib) generated 1 warning (run `cargo fix --lib -p rune-text` to apply 1 suggestion)
warning: `rune-runtime` (lib) generated 9 warnings (run `cargo fix --lib -p rune-runtime` to apply 9 suggestions)
error: command `'C:\Users\runneradmin\.rustup\toolchains\1.99.1-x86_64-pc-windows-msvc\bin\cargo.exe' '--color=auto' test --no-run '--message-format=json-render-diagnostics' '--package=rune-core' '--package=rune-cpu-boo…
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
