<!-- dark-draft: ersinkoc/phonebox -->
<!-- draft-state: ready -->
# Upstream issue draft: ersinkoc/phonebox

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ersinkoc/phonebox/issues/new
- **Stars:** 12949 · **Generated:** 2026-12-06T18:38:05.019Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "build" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **build** workflow (`.github/workflows/build.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ersinkoc/phonebox/actions/runs/47676532417 — dark (conclusion: `failure`), 2026-12-06 17:01 UTC
- Dark since: 2026-12-06 17:01 UTC (first run of the current streak)
- Job / step: `UI tests (panel and settings in a browser)` → `Run the tests against the web demo`
- Likely cause: 1 failed

<details><summary>End of the job log</summary>

```
    test-results/deck-meter-scale-each-chan-e4ac3--keeps-its-colours-in-place-retry1/trace.zip
    Usage:
        npx playwright show-trace test-results/deck-meter-scale-each-chan-e4ac3--keeps-its-colours-in-place-retry1/trace.zip
    ────────────────────────────────────────────────────────────────────────────────────────────────
  1 failed
    deck-meter-scale.spec.js:29:1 › each channel bar is clipped to its level and keeps its colours in place
  1524 passed (28.3m)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining phonebox!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
