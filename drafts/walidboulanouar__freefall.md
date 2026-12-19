<!-- dark-draft: walidboulanouar/freefall -->
<!-- draft-state: ready -->
# Upstream issue draft: walidboulanouar/freefall

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/walidboulanouar/freefall/issues/new
- **Stars:** 33297 · **Generated:** 2026-12-19T18:34:09.980Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-18
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-18. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/walidboulanouar/freefall/actions/runs/50245912192 — dark (conclusion: `failure`), 2026-12-18 07:10 UTC
- Dark since: 2026-12-18 07:10 UTC (first run of the current streak)
- Job / step: `python-windows` → `Tests (Windows)`
- Likely cause: 2 failed, 5135 passed, 117 skipped in 774.85s (0:12:54)

<details><summary>End of the job log</summary>

```
everyday requests, first try with a stub model: 9/10; still page: True
=========================== short test summary info ===========================
FAILED tests/bench/everyday_requests/test_everyday_requests.py::test_everyday_request_first_try[switch-to-safari] - AssertionError: switch-to-safari is now wrong (task ended active: no error); update RECORDED and docs/b…
assert ('task ended active: no error' is None) == True
FAILED tests/bench/everyday_requests/test_everyday_requests.py::test_first_try_score - assert 9 == 10
 +  where 10 = sum(<generator object test_first_try_score.<locals>.<genexpr> at 0x0000017C2177BC60>)
2 failed, 5135 passed, 117 skipped in 774.85s (0:12:54)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining freefall!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
