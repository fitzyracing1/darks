<!-- dark-draft: storytold/pdfcraft -->
<!-- draft-state: ready -->
# Upstream issue draft: storytold/pdfcraft

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/storytold/pdfcraft/issues/new
- **Stars:** 22074 · **Generated:** 2026-11-29T18:37:46.113Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Nightly macOS (`.github/workflows/nightly-macos.yml`): [issue #8595](https://github.com/storytold/pdfcraft/issues/8595) "CI: macOS-only breakage reaches main unnoticed (nightly macOS red since 2026-11-23)"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on main ("CI", "Release", "Fuzz", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/46284493121 — dark (conclusion: `failure`), 2026-11-29 16:31 UTC
- Dark since: 2026-11-23 20:01 UTC (first run of the current streak)
- Job / step: `gate / gate (ubuntu-24.04)` → `Gate`
- Likely cause: CI: 10 of 11 steps passed, FAILED: deny

<details><summary>End of the job log</summary>

```
  K Optimize and standards                  58       20       12      44.8%
  L Print and print production              41       21        3      54.9%
  M Accessibility                           61       39       10      72.1%
  N Compare, automation, AI, misc           76       19       14      34.2%
note: 100 shipped feature(s) have no automation tool yet (AGENTS.md §3): core.malformed-input-safety, core.xref-streams, core.stream-filters, core.decompression-limits, core.unicode-passwords, core.permissions-enforced,…
xtask ci: error: ci failed at `deny`
CI: 10 of 11 steps passed, FAILED: deny
##[error]Process completed with exit code 1.
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/46215920454 — dark (conclusion: `failure`), 2026-11-29 02:28 UTC
- Dark since: 2026-11-29 02:28 UTC (first run of the current streak)
- Job / step: `release / Web (wasm)` → `Build and zip`
- Likely cause: GitHub Actions has encountered an internal error when running your job.

### Fuzz (`.github/workflows/fuzz.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/46220147885 — dark (conclusion: `failure`), 2026-11-29 03:23 UTC
- Dark since: 2026-11-29 03:23 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

### FreeBSD (`.github/workflows/freebsd.yml`)

- Latest run on `main`: https://github.com/storytold/pdfcraft/actions/runs/46220752071 — dark (conclusion: `failure`), 2026-11-29 03:31 UTC
- Dark since: 2026-11-29 03:31 UTC (first run of the current streak)
- Job / step: `freebsd / FreeBSD 15 x86_64 (build + test)` → `Build and test`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
   Doc-tests pdfcraft_xfdf
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
error: 1 target failed:
    `-p pdfcraft-ui-egui --test it`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining pdfcraft!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
