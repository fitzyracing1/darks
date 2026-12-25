<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 236007 · **Generated:** 2026-12-25T00:48:58.062Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("check-test", "deploy-site", "check-nix")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/51690242074 — dark (conclusion: `failure`), 2026-12-24 23:58 UTC
- Dark since: 2026-12-24 06:12 UTC (first run of the current streak)
- Job / step: `unit (windows)` → `Run unit tests`
- Likely cause: @opencode/core#test: command (C:\runner\_work\opencode\opencode\packages\core) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)

<details><summary>End of the job log</summary>

```
  durationMs: 1,
}
[00:00:58.746] INFO (#84104): database migration started {
  migration: "20260603001617_session_message_projection_indexes",
}
[00:00:58.746] INFO (#84104): database migration completed {
  migration: "20260603001617_session_message_projection_indexes",
##[error]@opencode/core#test: command (C:\runner\_work\opencode\opencode\packages\core) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)
```

</details>

### deploy-site (`.github/workflows/deploy-site.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/51695749718 — dark (conclusion: `cancelled`), 2026-12-25 00:41 UTC
- Dark since: 2026-12-25 00:41 UTC (first run of the current streak)
- Likely cause: run cancelled

### check-nix (`.github/workflows/check-nix.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/51695749566 — dark (conclusion: `cancelled`), 2026-12-25 00:41 UTC
- Dark since: 2026-12-25 00:41 UTC (first run of the current streak)
- Job / step: `nix-eval`
- Likely cause: Canceling since a higher priority waiting request for check-nix-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
  desktop: ✓
=== Evaluating devShells for all systems ===
x86_64-linux: ✓
aarch64-linux: ✓
aarch64-darwin: ✓
=== Evaluating FOD updaters (x86_64-linux) ===
updaters: ✓
=== All evaluations passed ===
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
