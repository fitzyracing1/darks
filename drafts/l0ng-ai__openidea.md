<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 12390 · **Generated:** 2026-12-04T01:34:28.574Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", "Language smoke")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/47241236735 — dark (conclusion: `cancelled`), 2026-12-04 01:13 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Likely cause: run cancelled

### Language smoke (`.github/workflows/language-smoke.yml`)

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/47242218417 — dark (conclusion: `cancelled`), 2026-12-04 01:17 UTC
- Dark since: 2026-12-03 06:19 UTC (first run of the current streak)
- Job / step: `Build`
- Likely cause: Canceling since a higher priority waiting request for language-smoke-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling ide-terminal v0.1.57 (/home/runner/work/openidea/openidea/crates/ide-terminal)
   Compiling ide-build v0.1.57 (/home/runner/work/openidea/openidea/crates/ide-build)
   Compiling ide-plugin v0.1.57 (/home/runner/work/openidea/openidea/crates/ide-plugin)
   Compiling ide-spell v0.1.57 (/home/runner/work/openidea/openidea/crates/ide-spell)
   Compiling ide-docker v0.1.57 (/home/runner/work/openidea/openidea/crates/ide-docker)
   Compiling ide-web v0.1.57 (/home/runner/work/openidea/openidea/crates/ide-web)
   Compiling ide-host v0.1.57 (/home/runner/work/openidea/openidea/crates/ide-host)
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
