<!-- dark-draft: anomalyco/rune -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/rune

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/rune/issues/new
- **Stars:** 10320 · **Generated:** 2026-12-11T12:47:31.333Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Linux and Windows tests (`.github/workflows/linux-windows-tests.yml`): [issue #4030](https://github.com/anomalyco/rune/issues/4030) "CI: expand linux-windows-tests.yml beyond --lib and diagnose post-#3814 Linux runner loss"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "macOS tests" workflow failing on dev since 2026-12-11
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **macOS tests** workflow (`.github/workflows/macos-tests.yml`) on `dev` has been failing since 2026-12-11. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/rune/actions/runs/48732214385 — dark (conclusion: `failure`), 2026-12-11 06:56 UTC
- Dark since: 2026-12-11 06:56 UTC (first run of the current streak)
- Job / step: `test` → `Run cargo test -p rune -p rune-core -p rune-paint -p rune-present -p rune-preview -p rune-render -p rune-edit -p rune-gpu -p rune-image -p rune-media -p rune-spell -p rune-text -p rune-transfer -p rune-headless -p rune-mermaid -p rune-kit-core -p rune-kit --features rune/test-gpu-counters,rune-gpu/test-gpu-counters,rune-kit/markdown,rune-kit/mermaid --no-fail-fast`
- Likely cause: error: 15 targets failed:

<details><summary>End of the job log</summary>

```
    `-p rune-kit --test integration`
    `-p rune-kit --test markdown`
    `-p rune-kit --test rest_memory`
    `-p rune-kit-core --lib`
    `-p rune-render --lib`
    `-p rune-text --lib`
    `-p rune --doc`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rune!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
