<!-- dark-draft: walidboulanouar/freefall -->
<!-- draft-state: ready -->
# Upstream issue draft: walidboulanouar/freefall

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/walidboulanouar/freefall/issues/new
- **Stars:** 44297 · **Generated:** 2026-12-26T18:33:59.039Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-26
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-26. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/walidboulanouar/freefall/actions/runs/51985150528 — dark (conclusion: `failure`), 2026-12-26 17:49 UTC
- Dark since: 2026-12-26 17:49 UTC (first run of the current streak)
- Job / step: `python-windows` → `Tests (Windows)`
- Likely cause: 15 failed, 11098 passed, 166 skipped in 1230.81s (0:20:30)

<details><summary>End of the job log</summary>

```
assert 1 == 0
FAILED tests/test_e2e_real_web.py::test_real_222_takes_every_amazon_product_page_url[https://www.amazon.com/gp/aw/d/B0F63ZYVBV?psc=1-0] - AssertionError:
assert 1 == 0
FAILED tests/test_e2e_real_web.py::test_a_failed_web_page_with_no_browser_says_so - AssertionError: assert (1 == 1 and '' == 'read: app=Safari no window'
  - read: app=Safari no window)
FAILED tests/test_e2e_real_web.py::test_a_failed_probe_says_its_value_and_the_page_it_read - IndexError: list index out of range
15 failed, 11098 passed, 166 skipped in 1230.81s (0:20:30)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining freefall!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
