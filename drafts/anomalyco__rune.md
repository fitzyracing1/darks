<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10909 · **Generated:** 2026-12-17T06:42:03.659Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("macOS tests", "site", "Linux and Windows tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49989235643 — dark (conclusion: `failure`), 2026-12-17 06:07 UTC
- Dark since: 2026-12-15 18:49 UTC (first run of the current streak)
- Job / step: `macOS — Shard 4 (tools-and-matrix)` → `Run doc tests`
- Likely cause: error: 2 targets failed:

<details><summary>End of the job log</summary>

```
all doctests ran in 0.24s; merged doctests compilation took 0.22s
   Doc-tests rune_window
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
error: 2 targets failed:
    `-p rune-el --doc`
    `-p rune-runtime --doc`
##[error]Process completed with exit code 101.
```

</details>

### site (`.github/workflows/site.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49990799587 — dark (conclusion: `failure`), 2026-12-17 06:18 UTC
- Dark since: 2026-12-16 22:55 UTC (first run of the current streak)
- Job / step: `deploy` → `Run bun run deploy:dev`
- Likely cause: at new ShellPromise (native:75:16) (native:75)

<details><summary>End of the job log</summary>

```
}
ShellError: Failed with exit code 1
 exitCode: 1,
   stdout: "\u001B[36mvite v8.1.3 \u001B[32mbuilding ssr environment for dev...\u001B[36m\u001B[39m\n\u001B[2K\rtransforming...✓ 5 modules transformed.\nrendering chunks...\ncomputing gzip size...\n.cloudflare/output/v0…
   stderr: "\u001B[31m✗\u001B[39m Build failed in 53ms\n\u001B[31merror during build:\n\u001B[31mBuild failed with 1 error:\n\n[plugin rune-snippets]\nError: snippet \"app-main\": examples/settings/src/main.rs: no line …
      at new ShellPromise (native:75:16)
      at BunShell (native:195:35)
##[error]
```

</details>

### Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49973879325 — dark (conclusion: `cancelled`), 2026-12-17 04:12 UTC
- Dark since: 2026-12-17 00:26 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
