<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 235248 · **Generated:** 2026-12-22T12:39:26.553Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on dev ("deploy-site", "check-nix", "check-cli-rs", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### deploy-site (`.github/workflows/deploy-site.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/51057793556 — dark (conclusion: `cancelled`), 2026-12-22 12:30 UTC
- Dark since: 2026-12-22 12:29 UTC (first run of the current streak)
- Likely cause: run cancelled

### check-nix (`.github/workflows/check-nix.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/51057793558 — dark (conclusion: `cancelled`), 2026-12-22 12:30 UTC
- Dark since: 2026-12-22 12:29 UTC (first run of the current streak)
- Job / step: `nix-eval` → `Evaluate flake outputs (all systems)`
- Likely cause: Canceling since a higher priority waiting request for check-nix-refs/heads/dev exists

<details><summary>End of the job log</summary>

```
  opencode: ✓
  desktop: ✓
--- aarch64-linux ---
  opencode: ✓
  desktop: ✓
--- aarch64-darwin ---
  opencode:
##[error]The operation was canceled.
```

</details>

### check-cli-rs (`.github/workflows/check-cli-rs.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/51057746058 — dark (conclusion: `cancelled`), 2026-12-22 12:29 UTC
- Dark since: 2026-12-22 12:29 UTC (first run of the current streak)
- Likely cause: run cancelled

### deploy (`.github/workflows/deploy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/51057793414 — dark (conclusion: `cancelled`), 2026-12-22 12:30 UTC
- Dark since: 2026-12-22 12:29 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
