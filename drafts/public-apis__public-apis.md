<!-- dark-draft: public-apis/public-apis -->
<!-- draft-state: ready -->
# Upstream issue draft: public-apis/public-apis

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/public-apis/public-apis/issues/new
- **Stars:** 503481 · **Generated:** 2026-12-07T18:41:48.851Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on master ("Tests of push & pull", "Validate links")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `master` have been dark recently. Details below, in case they're useful:

### Tests of push & pull (`.github/workflows/test_of_push_and_pull.yml`)

- Latest run on `master`: https://github.com/public-apis/public-apis/actions/runs/47554062130 — dark (conclusion: `failure`), 2026-12-05 18:30 UTC
- Dark since: 2026-10-02 22:11 UTC (first run of the current streak)
- Job / step: `Validate README.md changes` → `Validate Markdown format`
- Likely cause: (L3153) :--- is not a valid CORS option

<details><summary>End of the job log</summary>

```
(L3153) each segment must start and end with exactly 1 space
(L3153) Title syntax should be "[TITLE](LINK)"
(L3153) description should not end with -
(L3153) auth value is not enclosed with `backticks`
(L3153) :--- is not a valid Auth option
(L3153) :--- is not a valid HTTPS option
(L3153) :--- is not a valid CORS option
##[error]Process completed with exit code 1.
```

</details>

### Validate links (`.github/workflows/validate_links.yml`)

- Latest run on `master`: https://github.com/public-apis/public-apis/actions/runs/47721550684 — dark (conclusion: `failure`), 2026-12-07 00:18 UTC
- Dark since: 2026-10-03 00:29 UTC (first run of the current streak)
- Job / step: `Check all links are working` → `Validate all links from README.md`
- Likely cause: https://open-meteo.com

<details><summary>End of the job log</summary>

```
Found duplicate links:
https://isitdownstatus.com
https://apilayer.com/developers/suite
https://tastedive.com/read/api
https://github.com/lukePeavey/quotable
https://api.nasa.gov
https://open-meteo.com
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining public-apis!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
