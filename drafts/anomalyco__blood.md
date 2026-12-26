<!-- dark-draft: anomalyco/blood -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/blood

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/blood/issues/new
- **Stars:** 12728 · **Generated:** 2026-12-26T12:37:02.128Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Windows Native CI (`.github/workflows/windows.yml`): [issue #2034](https://github.com/anomalyco/blood/issues/2034) "compiler `dev` cannot be compiled for Windows: `fstat` is reachable from the test runner", [issue #354](https://github.com/anomalyco/blood/issues/354) "compiler --emit staticlib for Windows and Intel Macs", [issue #4758](https://github.com/anomalyco/blood/issues/4758) "std Windows: `blood test` refuses 11 tests in `std/rt/sync_tests.blood` and 1 in `std/perf_tests.blood`, which call `fork`, `alarm`, `waitpid`, `_longjmp`, `sigaltstack` and `posix_spawnp` with no `@target` or early return for Windows"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "ci" workflow getting cancelled on dev since 2026-12-25
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **ci** workflow (`.github/workflows/ci.yml`) on `dev` has been getting cancelled since 2026-12-25. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/blood/actions/runs/51947541614 — dark (conclusion: `cancelled`), 2026-12-26 12:26 UTC
- Dark since: 2026-12-25 12:24 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining blood!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
