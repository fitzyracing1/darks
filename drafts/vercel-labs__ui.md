<!-- dark-draft: vercel-labs/ui -->
<!-- draft-state: ready -->
# Upstream issue draft: vercel-labs/ui

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/vercel-labs/ui/issues/new
- **Stars:** 9131 · **Generated:** 2026-12-18T12:38:32.097Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Weekly (`.github/workflows/weekly.yml`): [issue #1982](https://github.com/vercel-labs/ui/issues/1982) "Weekly suite is red"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Nightly", "Release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Nightly (`.github/workflows/nightly.yml`)

- Latest run on `main`: https://github.com/vercel-labs/ui/actions/runs/50213881288 — dark (conclusion: `failure`), 2026-12-18 03:01 UTC
- Dark since: 2026-12-17 03:01 UTC (first run of the current streak)
- Job / step: `WebKit and Firefox / Docs tests` → `Run docs tests`
- Likely cause: 3) docs/props.spec.ts:1246:5 › every public stepper prop appears in a Solid example ────────────── (tests/docs/props.spec.ts:1260)

<details><summary>End of the job log</summary>

```
[WebServer]     ./apps/docs/app/for/[framework]/docs/page.tsx
[WebServer]
[WebServer]
Running 1081 tests using 2 workers
················································································
···············································································×
··×··
##[error]  1) docs/core/behaviors/bind-drag.spec.ts:12:1 › collapse: below the minimum the sidebar eases toward collapsing or the minimum, and lands on one
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/vercel-labs/ui/actions/runs/50203943728 — dark (conclusion: `failure`), 2026-12-18 01:46 UTC
- Dark since: 2026-12-18 01:46 UTC (first run of the current streak)
- Job / step: `Full suite / Docs tests` → `Run docs tests`
- Likely cause: 3) docs/props.spec.ts:1246:5 › every public stepper prop appears in a Solid example ────────────── (tests/docs/props.spec.ts:1260)

<details><summary>End of the job log</summary>

```
[WebServer]
Running 1081 tests using 2 workers
················································································
················································································
················································································
················································································
·······×··
##[error]  1) docs/core/image.spec.ts:31:1 › crop: the top-left square of the turned image becomes a 96 pixel PNG
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ui!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
