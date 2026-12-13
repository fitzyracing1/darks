<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66023 · **Generated:** 2026-12-13T18:41:08.830Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Github Actions", "Dependency Report")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Github Actions (`.github/workflows/test.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/49126737685 — dark (conclusion: `failure`), 2026-12-13 15:17 UTC
- Dark since: 2026-12-13 06:41 UTC (first run of the current streak)
- Job / step: `lint` → `Run yarn lint`
- Likely cause: Argument of type '{ module: Module<ModuleState>; exportInfo: ExportInfo; usedName: string | InlinedUsedName; }' is not assignable to parameter of type '{ module: Module.Built; exportInfo: ExportInfo; }'. (lib/library/ModuleLibraryPlugin.js:352)

<details><summary>End of the job log</summary>

```
Checking formatting...
All matched files use Prettier code style!
$ yarn lint:types-all
$ yarn lint:types-hot
$ yarn lint:types-module-test
$ yarn lint:types-benchmark
$ yarn lint:types
##[error]lib/library/ModuleLibraryPlugin.js(352,31): error TS2345: Argument of type '{ module: Module<ModuleState>; exportInfo: ExportInfo; usedName: string | InlinedUsedName; }' is not assignable to parameter of type '…
```

</details>

### Dependency Report (`.github/workflows/dependency-report.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/49125150234 — dark (conclusion: `cancelled`), 2026-12-13 15:02 UTC
- Dark since: 2026-12-13 15:02 UTC (first run of the current streak)
- Job / step: `dependency-report`
- Likely cause: The run was canceled by @alexander-akait.

If this is already known or expected, feel free to close. Thanks for maintaining webpack!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
