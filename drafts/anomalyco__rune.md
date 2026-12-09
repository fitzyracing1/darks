<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10102 · **Generated:** 2026-12-09T18:39:51.195Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`): [issue #4030](https://github.com/anomalyco/rune/issues/4030) "CI: expand linux-windows-tests.yml beyond --lib and diagnose post-#3814 Linux runner loss"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("www", "macOS tests")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48373322293 — dark (conclusion: `cancelled`), 2026-12-09 18:23 UTC
- Dark since: 2026-12-08 22:17 UTC (first run of the current streak)
- Likely cause: run cancelled

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48305696028 — dark (conclusion: `failure`), 2026-12-09 12:49 UTC
- Dark since: 2026-12-09 06:55 UTC (first run of the current streak)
- Job / step: `test` → `Run cargo test -p rune -p rune-core -p rune-paint -p rune-preview -p rune-edit -p rune-gpu -p rune-image -p rune-media -p rune-spell -p rune-text -p rune-transfer -p rune-headless -p rune-mermaid -p rune-kit --features rune/test-gpu-counters,rune-gpu/test-gpu-counters,rune-kit/markdown,rune-kit/mermaid --no-fail-fast`
- Likely cause: error: 6 targets failed:

<details><summary>End of the job log</summary>

```
error: 6 targets failed:
    `-p rune --lib`
    `-p rune-headless --lib`
    `-p rune-kit --lib`
    `-p rune-kit --test rest_memory`
    `-p rune-text --lib`
    `-p rune --doc`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
