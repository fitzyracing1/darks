<!-- dark-draft: HeyPuter/everything -->
<!-- draft-state: ready -->
# Upstream issue draft: HeyPuter/everything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/HeyPuter/everything/issues/new
- **Stars:** 10470 · **Generated:** 2026-12-04T18:40:59.978Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Browser tests" workflow failing on main since 2026-12-04
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Browser tests** workflow (`.github/workflows/e2e.yml`) on `main` has been failing since 2026-12-04. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/HeyPuter/everything/actions/runs/47279452165 — dark (conclusion: `failure`), 2026-12-04 06:11 UTC
- Dark since: 2026-12-04 06:11 UTC (first run of the current streak)
- Job / step: `parametric` → `Run npm run test:e2e -- --shard=1/1`
- Likely cause: [desktop] › tests/e2e/sketch.spec.ts:1767:3 › sketching › Trim explains that a crossed spline cannot be trimmed, and removes an uncrossed one

<details><summary>End of the job log</summary>

```
    [desktop] › tests/e2e/sketch.spec.ts:1422:3 › sketching › Ctrl+A is the browser select-all outside a sketch and in text fields
    [desktop] › tests/e2e/sketch.spec.ts:1767:3 › sketching › Trim explains that a crossed spline cannot be trimmed, and removes an uncrossed one
    [mobile] › tests/e2e/mobile.spec.ts:356:1 › a small phone shows the equations table, Delete buttons included, without scrolling sideways
  1 flaky
    [desktop] › tests/e2e/sketch.spec.ts:1987:42 › Smart Dimension rejects spline curves and accepts their points (spline first false)
  1 skipped
  776 passed (38.6m)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining everything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
