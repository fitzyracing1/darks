<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66008 · **Generated:** 2026-12-16T12:38:08.964Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Fuzz (`.github/workflows/fuzz.yml`): [issue #24136](https://github.com/webpack/webpack/issues/24136) "Fuzz: syntax invariants"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Github Actions" workflow getting cancelled on main since 2026-12-16
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Github Actions** workflow (`.github/workflows/test.yml`) on `main` has been getting cancelled since 2026-12-16. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/49731857333 — dark (conclusion: `cancelled`), 2026-12-16 06:05 UTC
- Dark since: 2026-12-16 04:53 UTC (first run of the current streak)
- Job / step: `unit` → `Run yarn cover:unit --ci --cacheDirectory .jest-cache`
- Likely cause: The job has exceeded the maximum execution time of 30m0s

<details><summary>End of the job log</summary>

```
PASS test/unitCases/WatchClose.unittest.js (435 MB heap size)
PASS test/unitCases/xml/behavior.unittest.js (177 MB heap size)
PASS test/unitCases/URLParserPluginRelease.unittest.js (270 MB heap size)
PASS test/unitCases/xml/svgo.unittest.js (239 MB heap size)
PASS test/unitCases/Validation.unittest.js (517 MB heap size)
PASS test/unitCases/LoaderOptionsValidation.unittest.js (357 MB heap size)
PASS test/unitCases/CompilationRelease.unittest.js (372 MB heap size)
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webpack!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
