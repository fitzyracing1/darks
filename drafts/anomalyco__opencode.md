<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 230639 · **Generated:** 2026-12-02T18:51:00.767Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on dev ("nightly-beta", "check-cli-rs", "check-test", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### nightly-beta (`.github/workflows/nightly-beta.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/46851606373 — dark (conclusion: `failure`), 2026-12-02 09:30 UTC
- Dark since: 2026-12-02 09:30 UTC (first run of the current streak)
- Job / step: `dispatch` → `Dispatch beta test runs`
- Likely cause: could not create workflow dispatch event: HTTP 422: No ref found for: beta (https://api.github.com/repos/anomalyco/opencode/actions/workflows/396447938/dispatches)

<details><summary>End of the job log</summary>

```
Metadata: read
Secret source: Actions
Cache mode: write
Prepare workflow directory
Prepare all required actions
Complete job name: dispatch
could not create workflow dispatch event: HTTP 422: No ref found for: beta (https://api.github.com/repos/anomalyco/opencode/actions/workflows/396447938/dispatches)
##[error]Process completed with exit code 1.
```

</details>

### check-cli-rs (`.github/workflows/check-cli-rs.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/46923835283 — dark (conclusion: `failure`), 2026-12-02 16:15 UTC
- Dark since: 2026-12-02 13:09 UTC (first run of the current streak)
- Job / step: `check` → `Run bun run check:drift`
- Likely cause: keymap: 1936 cases, 5 errors

<details><summary>End of the job log</summary>

```
  packages/cli-rs/crates/api-types/src/types.rs
  packages/cli-rs/crates/plugin/src/client-samples.json
  packages/cli-rs/crates/plugin/src/operations.json
  packages/cli-rs/crates/plugin/src/pipe/compat.js
  packages/cli-rs/crates/plugin/src/script/opencode-plugin.d.ts
drift: commit the regenerated files, or fix the Rust side if the TypeScript change was intended.
error: script "check:drift" exited with code 1
##[error]Process completed with exit code 1.
```

</details>

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/46930968187 — dark (conclusion: `failure`), 2026-12-02 17:02 UTC
- Dark since: 2026-12-02 16:48 UTC (first run of the current streak)
- Job / step: `unit (windows)` → `Run unit tests`
- Likely cause: @opencode/core#test: command (C:\runner\_work\opencode\opencode\packages\core) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)

<details><summary>End of the job log</summary>

```
  server: "fixture",
  directory: "C:\\runner\\_work\\opencode\\opencode\\packages\\core\\test\\mcp",
  connectionID: "d80d357c-8fd9-4f6b-9a21-5233b327b530",
}
[00:00:00.400] INFO (#960387): mcp connected {
  server: "fixture",
  tools: 8,
##[error]@opencode/core#test: command (C:\runner\_work\opencode\opencode\packages\core) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)
```

</details>

### deploy (`.github/workflows/deploy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/46930968006 — dark (conclusion: `failure`), 2026-12-02 17:02 UTC
- Dark since: 2026-12-02 16:48 UTC (first run of the current streak)
- Job / step: `data-build` → `Build`
- Likely cause: at new ShellPromise (native:75:16) (native:75)

<details><summary>End of the job log</summary>

```
error: script "build" exited with code 1
ShellError: Failed with exit code 1
 exitCode: 1,
   stdout: "\u001B[36mvite v8.2.4 \u001B[32mbuilding client environment for production...\u001B[36m\u001B[39m\ntransforming...\n✓ 412 modules transformed.\nrendering chunks...\ncomputing gzip size...\n.output/public/dat…
   stderr: "$ vite build\n\u001B[33m(!) Your Vite config uses features that are unsupported by `configLoader: 'native'`, which is planned to become the default in a future major version of Vite:\n  - import \"./src/lib/…
      at new ShellPromise (native:75:16)
      at BunShell (native:195:35)
##[error]
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
