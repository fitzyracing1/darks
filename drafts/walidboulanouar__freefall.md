<!-- dark-draft: walidboulanouar/freefall -->
<!-- draft-state: ready -->
# Upstream issue draft: walidboulanouar/freefall

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/walidboulanouar/freefall/issues/new
- **Stars:** 10137 · **Generated:** 2026-12-16T06:40:59.346Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-16
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-16. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/walidboulanouar/freefall/actions/runs/49731175771 — dark (conclusion: `failure`), 2026-12-16 06:01 UTC
- Dark since: 2026-12-16 06:01 UTC (first run of the current streak)
- Job / step: `python-windows` → `Tests (Windows)`
- Likely cause: 1 failed, 3084 passed, 81 skipped in 306.88s (0:05:06)

<details><summary>End of the job log</summary>

```
answer 1: ok state=done endpoint=524 feedback=555 action=None answer=680 done=711 turns=1 frames=2
scroll 1: ok state=done endpoint=548 feedback=548 action=564 answer=None done=564 turns=0 frames=0
click 1: ok state=done endpoint=501 feedback=532 action=626 answer=None done=657 turns=1 frames=4
=========================== short test summary info ===========================
FAILED tests/test_bench_speed.py::test_trace_runs_offline_through_the_real_wire - AssertionError: {'ok': True, 'state': 'done', 'endpoint_ms': 548, 'feedback_ms': 548, ...}
assert 548 < 548
1 failed, 3084 passed, 81 skipped in 306.88s (0:05:06)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining freefall!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
