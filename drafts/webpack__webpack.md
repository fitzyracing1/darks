<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66020 · **Generated:** 2027-01-01T18:36:02.392Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Github Actions" workflow failing on main since 2027-01-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Github Actions** workflow (`.github/workflows/test.yml`) on `main` has been failing since 2027-01-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/53148117353 — dark (conclusion: `failure`), 2027-01-01 13:55 UTC
- Dark since: 2027-01-01 10:40 UTC (first run of the current streak)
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

If this is already known or expected, feel free to close. Thanks for maintaining webpack!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
