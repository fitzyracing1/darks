<!-- dark-draft: affaan-m/ECC -->
<!-- draft-state: ready -->
# Upstream issue draft: affaan-m/ECC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/affaan-m/ECC/issues/new
- **Stars:** 331072 · **Generated:** 2026-12-29T01:00:23.114Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-28
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-28. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/affaan-m/ECC/actions/runs/52402500153 — dark (conclusion: `failure`), 2026-12-28 22:49 UTC
- Dark since: 2026-12-28 22:49 UTC (first run of the current streak)
- Job / step: `Test (macos-latest, Node 22.x, npm, full)` → `Run tests`
- Likely cause: exited with status 1:   ✗ each chunk resets the idle deadline (tests/hooks/hook-input.test.js)

<details><summary>End of the job log</summary>

```
  ✓ exempts joined quoted refs and env-only operators while detecting braced literal tails
  ✓ exempts empty shell assignment newlines while preserving indented multiline JS/YAML alerts
  ✗ handles malformed unclosed braced expressions within bounded runtime
    Error: Malformed braced input took 657 ms
  ✓ normalizes colon-form ANSI colors in real hook execution alongside semicolon control
Results: Passed: 6, Failed: 1
✗ hooks/governance-capture-secrets.test.js exited with status 1
##[error]exited with status 1:   ✗ handles malformed unclosed braced expressions within bounded runtime
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ECC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
