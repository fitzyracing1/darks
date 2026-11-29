<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 229814 · **Generated:** 2026-11-29T00:57:10.775Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("nightly-beta", "check-cli-rs", "check-test")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### nightly-beta (`.github/workflows/nightly-beta.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/46130081091 — dark (conclusion: `failure`), 2026-11-28 09:21 UTC
- Dark since: 2026-11-28 09:21 UTC (first run of the current streak)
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

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/46191522259 — dark (conclusion: `failure`), 2026-11-28 21:25 UTC
- Dark since: 2026-11-28 18:54 UTC (first run of the current streak)
- Job / step: `check` → `Run bun run check:drift`
- Likely cause: keymap: 1936 cases, 5 errors

<details><summary>End of the job log</summary>

```
drift: bun run oracle/U.6-motion.ts
oracle: U.6 16 motions x 546 instants
drift: 2 file(s) no longer match TypeScript (45.8 s):
  packages/cli-rs/crates/api-types/src/client.rs
  packages/cli-rs/crates/plugin/src/pipe/compat.js
drift: commit the regenerated files, or fix the Rust side if the TypeScript change was intended.
error: script "check:drift" exited with code 1
##[error]Process completed with exit code 1.
```

</details>

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/46200315640 — dark (conclusion: `failure`), 2026-11-28 23:10 UTC
- Dark since: 2026-11-28 23:10 UTC (first run of the current streak)
- Job / step: `unit (windows)` → `Run unit tests`
- Likely cause: @opencode/core#test: command (C:\runner\_work\opencode\opencode\packages\core) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (3)

<details><summary>End of the job log</summary>

```
  Continue  opencode -s ses_subagent_navigation
                                   ▄
  █▀▀█ █▀▀█ █▀▀█ █▀▀▄ █▀▀▀ █▀▀█ █▀▀█ █▀▀█
  █  █ █  █ █▀▀▀ █  █ █    █  █ █  █ █▀▀▀
  ▀▀▀▀ █▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀ ▀▀▀▀
  Session   Submit scroll fixture
  Continue  opencode -s ses_submit_scroll
##[error]@opencode/core#test: command (C:\runner\_work\opencode\opencode\packages\core) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (3)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
