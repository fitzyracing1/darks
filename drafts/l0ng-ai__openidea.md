<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 13085 · **Generated:** 2026-12-07T00:56:25.347Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("CI", "Nightly", "Language smoke")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/47723735895 — dark (conclusion: `cancelled`), 2026-12-07 00:38 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Likely cause: run cancelled

### Nightly (`.github/workflows/nightly.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/47683718943 — dark (conclusion: `cancelled`), 2026-12-06 18:11 UTC
- Dark since: 2026-12-06 18:11 UTC (first run of the current streak)
- Job / step: `release / binaries / Build (macOS arm64)` → `Build (signed)`
- Likely cause: The run was canceled by @l0ng-ai.

<details><summary>End of the job log</summary>

```
   Compiling ide-fonts v0.1.58-nightly.20261206 (/Users/runner/work/openidea/openidea/crates/ide-fonts)
   Compiling ide-host v0.1.58-nightly.20261206 (/Users/runner/work/openidea/openidea/crates/ide-host)
   Compiling ide-profiler v0.1.58-nightly.20261206 (/Users/runner/work/openidea/openidea/crates/ide-profiler)
   Compiling tauri-plugin-single-instance v2.5.4
   Compiling ide-cli v0.1.58-nightly.20261206 (/Users/runner/work/openidea/openidea/crates/ide-cli)
   Compiling ide-drag-out v0.1.58-nightly.20261206 (/Users/runner/work/openidea/openidea/crates/ide-drag-out)
   Compiling ide-clipboard v0.1.58-nightly.20261206 (/Users/runner/work/openidea/openidea/crates/ide-clipboard)
##[error]The operation was canceled.
```

</details>

### Language smoke (`.github/workflows/language-smoke.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/47723269095 — dark (conclusion: `cancelled`), 2026-12-07 00:34 UTC
- Dark since: 2026-12-07 00:33 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
