<!-- dark-draft: mvanhorn/last30days-skill -->
<!-- draft-state: ready -->
# Upstream issue draft: mvanhorn/last30days-skill

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/mvanhorn/last30days-skill/issues/new
- **Stars:** 89482 · **Generated:** 2027-01-02T18:33:31.683Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Reddit canary", "Validate")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Reddit canary (`.github/workflows/reddit-canary.yml`)

- Latest run on `main`: https://github.com/mvanhorn/last30days-skill/actions/runs/53303624036 — dark (conclusion: `failure`), 2027-01-02 13:25 UTC
- Dark since: 2026-12-31 13:26 UTC (first run of the current streak)
- Job / step: `Reddit canary` → `Run canary`
- Likely cause: FAIL

<details><summary>End of the job log</summary>

```
| brave: Steam Deck | challenged | 429 | 0 | 0 results, 0 reddit threads |
| ddg: Steam Deck | challenged | 202 | 0 | 0 results, 0 reddit threads |
| startpage: Steam Deck | challenged | 200 | 0 | 0 results, 0 reddit threads |
| arctic: known ids | down | 500 | 0 | HTTP 500 |
FAIL
- arctic: known ids: Arctic hydration is down (HTTP 500)
- no discovery rung served since 2026-11-16T07:39+00:00 (challenged two days running)
##[error]Process completed with exit code 1.
```

</details>

### Validate (`.github/workflows/validate.yml`)

- Latest run on `main`: https://github.com/mvanhorn/last30days-skill/actions/runs/53338779368 — dark (conclusion: `failure`), 2027-01-02 18:23 UTC
- Dark since: 2027-01-02 18:23 UTC (first run of the current streak)
- Job / step: `rust-core` → `Run full test suite and evals with Rust core active`
- Likely cause: 2 failed, 16055 passed, 29 skipped, 972 subtests passed in 126.89s (0:02:06)

<details><summary>End of the job log</summary>

```
=========================== short test summary info ============================
FAILED tests/test_proxy_routing.py::test_own_scrapecreators_key_goes_direct_in_proxy_mode - AssertionError: assert False
 +  where False = <built-in method startswith of str object at 0x7f79d0dbbc30>(('https://api.scrapecreators.com/v1/tiktok/search/keyword' + '?'))
 +    where <built-in method startswith of str object at 0x7f79d0dbbc30> = 'https://api.lurkapi.com/v1/tiktok/search/keyword?query=ai+agents&sort_by=relevance'.startswith
 +      where 'https://api.lurkapi.com/v1/tiktok/search/keyword?query=ai+agents&sort_by=relevance' = <urllib.request.Request object at 0x7f79caf219d0>.full_url
FAILED tests/test_proxy_routing.py::test_sentinel_scrapecreators_call_goes_through_proxy - IndexError: list index out of range
2 failed, 16055 passed, 29 skipped, 972 subtests passed in 126.89s (0:02:06)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining last30days-skill!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
