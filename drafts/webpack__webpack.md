<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66025 · **Generated:** 2026-12-28T00:53:19.638Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Github Actions" workflow failing on main since 2026-12-27
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Github Actions** workflow (`.github/workflows/test.yml`) on `main` has been failing since 2026-12-27. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/52161734517 — dark (conclusion: `failure`), 2026-12-27 19:44 UTC
- Dark since: 2026-12-27 18:19 UTC (first run of the current streak)
- Job / step: `runtimes (bun)` → `Run yarn test:bun  --ci`
- Likely cause: at runSweepJob (/home/runner/work/webpack/webpack/tooling/compare-js-tools.js:1570:34) (tooling/compare-js-tools.js:1570)

<details><summary>End of the job log</summary>

```
1568 | 	};
1569 | 	if (relation === "prints") answer.counts = sweepPrints(corpus, add);
1570 | 	else answer.said = WHOLE_SWEEPS[relation](corpus, add);
                                        ^
TypeError: WHOLE_SWEEPS[relation] is not a function. (In 'WHOLE_SWEEPS[relation](corpus, add)', 'WHOLE_SWEEPS[relation]' is undefined)
      at runSweepJob (/home/runner/work/webpack/webpack/tooling/compare-js-tools.js:1570:34)
      at <anonymous> (/home/runner/work/webpack/webpack/tooling/compare-js-tools.js:1674:18)
##[error]
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webpack!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
