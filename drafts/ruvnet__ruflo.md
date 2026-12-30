<!-- dark-draft: ruvnet/ruflo -->
<!-- draft-state: ready -->
# Upstream issue draft: ruvnet/ruflo

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/ruvnet/ruflo/issues/new
- **Stars:** 85703 · **Generated:** 2026-12-30T18:37:12.663Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI/CD Pipeline" workflow failing on main since 2026-12-30
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI/CD Pipeline** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-30. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/ruvnet/ruflo/actions/runs/52779107604 — dark (conclusion: `failure`), 2026-12-30 15:18 UTC
- Dark since: 2026-12-30 15:18 UTC (first run of the current streak)
- Job / step: `Test Suite (ubuntu-latest)` → `Run all tests`
- Likely cause: AssertionError: expected 'mock' to be 'onnx' // Object.is equality

<details><summary>End of the job log</summary>

```
  duration_ms: 2.540733
  ...
JSON report written to /home/runner/work/ruflo/ruflo/.test-results/vitest.json
CI test ratchet: FAILED — 1 unexpected failing file(s)
  + v3/@claude-flow/cli/__tests__/issue-5347-onnx-platform.test.ts
      ✗ loader reports the missing binding stays quiet when a bundled MiniLM fallback loads after the import failure
        AssertionError: expected 'mock' to be 'onnx' // Object.is equality
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ruflo!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
