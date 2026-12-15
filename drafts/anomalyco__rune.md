<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10783 · **Generated:** 2026-12-15T18:42:40.101Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("check", "www", "site")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49610287456 — dark (conclusion: `cancelled`), 2026-12-15 18:04 UTC
- Dark since: 2026-12-11 15:49 UTC (first run of the current streak)
- Job / step: `check` → `Check and test rune-speech (native + wasm32 + rune/speech feature)`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
    |
 18 | impl RuntimeCore {
    | ---------------- method in this implementation
...
347 |     pub(in crate::runtime::paint::retained) fn scrollport_subtree_digest(
    |                                                ^^^^^^^^^^^^^^^^^^^^^^^^^
warning: `rune` (lib) generated 19 warnings (run `cargo fix --lib -p rune` to apply 4 suggestions)
##[error]The operation was canceled.
```

</details>

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49610288056 — dark (conclusion: `cancelled`), 2026-12-15 18:04 UTC
- Dark since: 2026-12-14 01:11 UTC (first run of the current streak)
- Job / step: `build` → `Test the page`
- Likely cause: Canceling since a higher priority waiting request for www-dev exists

<details><summary>End of the job log</summary>

```
   --> crates/rune/src/runtime/paint/retained/chrome/fade.rs:347:48
    |
 18 | impl RuntimeCore {
    | ---------------- method in this implementation
...
347 |     pub(in crate::runtime::paint::retained) fn scrollport_subtree_digest(
    |                                                ^^^^^^^^^^^^^^^^^^^^^^^^^
##[error]The operation was canceled.
```

</details>

### site (`.github/workflows/site.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49599391861 — dark (conclusion: `failure`), 2026-12-15 17:12 UTC
- Dark since: 2026-12-15 17:12 UTC (first run of the current streak)
- Job / step: `deploy` → `Run bun run deploy:dev`
- Likely cause: at new ShellPromise (native:75:16) (native:75)

<details><summary>End of the job log</summary>

```
}
ShellError: Failed with exit code 1
 exitCode: 1,
   stdout: "\u001B[36mvite v8.1.3 \u001B[32mbuilding ssr environment for dev...\u001B[36m\u001B[39m\n\u001B[2K\rtransforming...✓ 5 modules transformed.\nrendering chunks...\ncomputing gzip size...\n.cloudflare/output/v0…
   stderr: "\u001B[31m✗\u001B[39m Build failed in 59ms\n\u001B[31merror during build:\n\u001B[31mBuild failed with 1 error:\n\n[plugin rune-snippets]\nError: snippet \"app-main\": examples/settings/src/main.rs: no line …
      at new ShellPromise (native:75:16)
      at BunShell (native:195:35)
##[error]
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
