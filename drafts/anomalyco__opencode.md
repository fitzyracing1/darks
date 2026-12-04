<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 230987 · **Generated:** 2026-12-04T12:44:49.524Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("nightly-beta", "check-cli-rs")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### nightly-beta (`.github/workflows/nightly-beta.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/47306104699 — dark (conclusion: `failure`), 2026-12-04 09:23 UTC
- Dark since: 2026-12-04 09:23 UTC (first run of the current streak)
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

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/47331851564 — dark (conclusion: `failure`), 2026-12-04 12:10 UTC
- Dark since: 2026-12-04 12:10 UTC (first run of the current streak)
- Job / step: `check` → `Run bun run check:drift`
- Likely cause: keymap: 1936 cases, 5 errors

<details><summary>End of the job log</summary>

```
  packages/cli-rs/crates/api/src/generated/mod.rs
  packages/cli-rs/crates/plugin/src/client-samples.json
  packages/cli-rs/crates/plugin/src/operations.json
  packages/cli-rs/crates/plugin/src/pipe/compat.js
  packages/cli-rs/crates/plugin/src/script/opencode-plugin.d.ts
drift: commit the regenerated files, or fix the Rust side if the TypeScript change was intended.
error: script "check:drift" exited with code 1
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
