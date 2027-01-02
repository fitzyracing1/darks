<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66019 · **Generated:** 2027-01-02T12:36:41.080Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on main ("Github Actions", "Release", "Documentation Links")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Github Actions (`.github/workflows/test.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/53259978505 — dark (conclusion: `failure`), 2027-01-02 06:25 UTC
- Dark since: 2027-01-02 02:50 UTC (first run of the current streak)
- Job / step: `runtimes (bun)` → `Run yarn test:bun  --ci --cacheDirectory .jest-cache`
- Likely cause: at runSweepJob (/home/runner/work/webpack/webpack/tooling/compare-js-tools.js:1606:34) (tooling/compare-js-tools.js:1606)

<details><summary>End of the job log</summary>

```
1604 | 	};
1605 | 	if (relation === "prints") answer.counts = sweepPrints(corpus, add);
1606 | 	else answer.said = WHOLE_SWEEPS[relation](corpus, add);
                                        ^
TypeError: WHOLE_SWEEPS[relation] is not a function. (In 'WHOLE_SWEEPS[relation](corpus, add)', 'WHOLE_SWEEPS[relation]' is undefined)
      at runSweepJob (/home/runner/work/webpack/webpack/tooling/compare-js-tools.js:1606:34)
      at <anonymous> (/home/runner/work/webpack/webpack/tooling/compare-js-tools.js:1720:18)
##[error]
```

</details>

### Release (`.github/workflows/release.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/53297498193 — dark (conclusion: `cancelled`), 2027-01-02 12:29 UTC
- Dark since: 2027-01-02 12:26 UTC (first run of the current streak)
- Likely cause: run cancelled

### Documentation Links (`.github/workflows/docs-links.yml`)

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/53297374701 — dark (conclusion: `cancelled`), 2027-01-02 12:28 UTC
- Dark since: 2027-01-02 12:26 UTC (first run of the current streak)
- Job / step: `docs-links` → `Run node tooling/retry.js yarn --frozen-lockfile`
- Likely cause: Canceling since a higher priority waiting request for Documentation Links-refs/heads/main exists

<details><summary>End of the job log</summary>

```
warning " > mini-css-extract-plugin@2.10.2" has unmet peer dependency "webpack@^5.0.0".
warning " > raw-loader@4.0.2" has unmet peer dependency "webpack@^4.0.0 || ^5.0.0".
warning " > style-loader@4.0.0" has unmet peer dependency "webpack@^5.27.0".
warning " > ts-loader@10.0.0" has unmet peer dependency "webpack@^4.0.0 || ^5.0.0".
warning " > url-loader@4.1.1" has unmet peer dependency "webpack@^4.0.0 || ^5.0.0".
warning " > webpack-cli@8.0.0" has unmet peer dependency "webpack@^5.112.0".
[4/4] Building fresh packages...
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webpack!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
