<!-- dark-draft: D4Vinci/Scrapling -->
<!-- draft-state: ready -->
# Upstream issue draft: D4Vinci/Scrapling

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/D4Vinci/Scrapling/issues/new
- **Stars:** 107686 · **Generated:** 2026-12-03T01:11:12.118Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Tests" workflow failing on main since 2026-12-03
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Tests** workflow (`.github/workflows/tests.yml`) on `main` has been failing since 2026-12-03. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/D4Vinci/Scrapling/actions/runs/47001188332 — dark (conclusion: `failure`), 2026-12-03 00:11 UTC
- Dark since: 2026-12-03 00:11 UTC (first run of the current streak)
- Job / step: `tests (3.11, macos-latest, py311)` → `Run tests`
- Likely cause: evaluation failed :( (618.38 seconds)

<details><summary>End of the job log</summary>

```
assert False
 +  where False = is_checked()
 +    where is_checked = <Locator frame=<Frame name= url='https://cloudflare-readiness.test/busy'> selector='iframe >> internal:control=enter-frame >> input[type="checkbox"]'>.is_checked
========== 1 failed, 163 passed, 2190 deselected in 610.93s (0:10:10) ==========
py311: exit 1 (612.76 seconds) /Users/runner/work/Scrapling/Scrapling/tests> pytest --cov=scrapling --cov-report=xml -m browser --verbose pid=1498
  py311: FAIL code 1 (615.09=setup[2.33]+cmd[612.76] seconds)
  evaluation failed :( (618.38 seconds)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Scrapling!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
