<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 230889 · **Generated:** 2026-12-04T01:34:28.574Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("check-cli-rs", "deploy")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check-cli-rs (`.github/workflows/check-cli-rs.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/47240667173 — dark (conclusion: `failure`), 2026-12-04 01:07 UTC
- Dark since: 2026-12-03 19:30 UTC (first run of the current streak)
- Job / step: `check`
- Likely cause: Process completed with exit code 1.

<details><summary>End of the job log</summary>

```
  packages/cli-rs/crates/plugin/src/operations.json
  packages/cli-rs/crates/plugin/src/pipe/compat.js
  packages/cli-rs/crates/plugin/src/pipe/compat/events.gen.ts
  packages/cli-rs/crates/plugin/src/script/opencode-plugin.d.ts
  packages/cli-rs/parity/fixtures/F.7/folds.json
drift: commit the regenerated files, or fix the Rust side if the TypeScript change was intended.
error: script "check:drift" exited with code 1
##[error]Process completed with exit code 1.
```

</details>

### deploy (`.github/workflows/deploy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/47240194776 — dark (conclusion: `cancelled`), 2026-12-04 01:02 UTC
- Dark since: 2026-12-04 01:02 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
