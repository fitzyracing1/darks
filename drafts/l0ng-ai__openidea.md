<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 13748 · **Generated:** 2026-12-09T12:47:44.899Z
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

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/48302174642 — dark (conclusion: `cancelled`), 2026-12-09 12:29 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Likely cause: run cancelled

### Nightly (`.github/workflows/nightly.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/48127726205 — dark (conclusion: `cancelled`), 2026-12-08 18:14 UTC
- Dark since: 2026-12-08 18:14 UTC (first run of the current streak)
- Job / step: `release / binaries / Build (macOS x64)` → `Compile for signing`
- Likely cause: The run was canceled by @l0ng-ai.

<details><summary>End of the job log</summary>

```
   Compiling ide-host v0.1.59-nightly.20261208 (/Users/runner/work/openidea/openidea/crates/ide-host)
   Compiling ide-fonts v0.1.59-nightly.20261208 (/Users/runner/work/openidea/openidea/crates/ide-fonts)
   Compiling ide-profiler v0.1.59-nightly.20261208 (/Users/runner/work/openidea/openidea/crates/ide-profiler)
   Compiling tauri-plugin-single-instance v2.5.4
   Compiling ide-cli v0.1.59-nightly.20261208 (/Users/runner/work/openidea/openidea/crates/ide-cli)
   Compiling ide-drag-out v0.1.59-nightly.20261208 (/Users/runner/work/openidea/openidea/crates/ide-drag-out)
   Compiling ide-clipboard v0.1.59-nightly.20261208 (/Users/runner/work/openidea/openidea/crates/ide-clipboard)
##[error]The operation was canceled.
```

</details>

### Language smoke (`.github/workflows/language-smoke.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/48299935435 — dark (conclusion: `cancelled`), 2026-12-09 12:16 UTC
- Dark since: 2026-12-09 05:58 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
