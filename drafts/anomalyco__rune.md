<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10443 · **Generated:** 2026-12-13T01:05:14.097Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`): [issue #4030](https://github.com/anomalyco/rune/issues/4030) "CI: expand linux-windows-tests.yml beyond --lib and diagnose post-#3814 Linux runner loss"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: 4 workflows dark on dev ("check", "www", "macOS tests", +1 more)
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check (`.github/workflows/check.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49047893178 — dark (conclusion: `cancelled`), 2026-12-13 00:51 UTC
- Dark since: 2026-12-11 15:49 UTC (first run of the current streak)
- Job / step: `windows-check`
- Likely cause: Canceling since a higher priority waiting request for check-refs/heads/dev exists

### www (`.github/workflows/www.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49047893205 — dark (conclusion: `cancelled`), 2026-12-13 00:51 UTC
- Dark since: 2026-12-12 07:59 UTC (first run of the current streak)
- Likely cause: run cancelled

### macOS tests (`.github/workflows/macos-tests.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49012026062 — dark (conclusion: `failure`), 2026-12-12 18:46 UTC
- Dark since: 2026-12-12 18:46 UTC (first run of the current streak)
- Job / step: `test` → `Run cargo test -p rune -p rune-core -p rune-paint -p rune-present -p rune-preview -p rune-render -p rune-edit -p rune-gpu -p rune-image -p rune-media -p rune-spell -p rune-text -p rune-transfer -p rune-headless -p rune-mermaid -p rune-kit-core -p rune-kit --features rune/test-gpu-counters,rune-gpu/test-gpu-counters,rune-kit/markdown,rune-kit/mermaid --no-fail-fast`
- Likely cause: error: 18 targets failed:

<details><summary>End of the job log</summary>

```
    `-p rune-kit --test rest_memory`
    `-p rune-kit --test runtime_markdown_renderers`
    `-p rune-kit-core --lib`
    `-p rune-media --lib`
    `-p rune-render --lib`
    `-p rune-text --lib`
    `-p rune --doc`
##[error]Process completed with exit code 101.
```

</details>

### clippy (`.github/workflows/clippy.yml`)

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/49047893234 — dark (conclusion: `cancelled`), 2026-12-13 00:51 UTC
- Dark since: 2026-12-13 00:42 UTC (first run of the current streak)
- Likely cause: run cancelled

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
