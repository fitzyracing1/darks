<!-- dark-draft: affaan-m/ECC -->
<!-- draft-state: ready -->
# Upstream issue draft: affaan-m/ECC

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/affaan-m/ECC/issues/new
- **Stars:** 324723 · **Generated:** 2026-12-19T00:47:18.152Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-18
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-18. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/affaan-m/ECC/actions/runs/50344428958 — dark (conclusion: `failure`), 2026-12-18 17:00 UTC
- Dark since: 2026-12-18 17:00 UTC (first run of the current streak)
- Job / step: `Test (ubuntu-latest, Node 22.x, npm, full)` → `Run tests`
- Likely cause: exited with status 1:   ✗ checked-in plugins/devin matches the generator output (tests/scripts/build-devin-plugin.test.js)

<details><summary>End of the job log</summary>

```
  ✓ tools without a Devin id are dropped, never widened
  ✓ unknown Claude tool names fail the build
  ✓ agents without a tools key keep Devin defaults
  ✓ CRLF agent sources are normalized
Passed: 9
Failed: 1
✗ scripts/build-devin-plugin.test.js exited with status 1
##[error]exited with status 1:   ✗ checked-in plugins/devin matches the generator output
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining ECC!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
