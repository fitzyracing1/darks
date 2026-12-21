<!-- dark-draft: D4Vinci/Scrapling -->
<!-- draft-state: ready -->
# Upstream issue draft: D4Vinci/Scrapling

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/D4Vinci/Scrapling/issues/new
- **Stars:** 110079 · **Generated:** 2026-12-21T00:57:22.137Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Tests" workflow failing on main since 2026-12-17
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Tests** workflow (`.github/workflows/tests.yml`) on `main` has been failing since 2026-12-17. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/D4Vinci/Scrapling/actions/runs/50111050313 — dark (conclusion: `failure`), 2026-12-17 17:13 UTC
- Dark since: 2026-12-17 17:13 UTC (first run of the current streak)
- Job / step: `tests (3.12, macos-latest, py312)` → `Run tests`
- Likely cause: evaluation failed :( (668.58 seconds)

<details><summary>End of the job log</summary>

```
assert False
 +  where False = is_checked()
 +    where is_checked = <Locator frame=<Frame name= url='https://cloudflare-readiness.test/busy'> selector='iframe >> internal:control=enter-frame >> input[type="checkbox"]'>.is_checked
========== 1 failed, 166 passed, 2557 deselected in 638.54s (0:10:38) ==========
py312: exit 1 (639.98 seconds) /Users/runner/work/Scrapling/Scrapling/tests> pytest --cov=scrapling --cov-report=xml -m browser --verbose pid=1599
  py312: FAIL code 1 (664.94=setup[24.96]+cmd[639.98] seconds)
  evaluation failed :( (668.58 seconds)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining Scrapling!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
