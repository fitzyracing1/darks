<!-- dark-draft: webpack/webpack -->
<!-- draft-state: ready -->
# Upstream issue draft: webpack/webpack

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/webpack/webpack/issues/new
- **Stars:** 66019 · **Generated:** 2027-01-01T06:43:25.223Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- Fuzz (`.github/workflows/fuzz.yml`): [issue #24807](https://github.com/webpack/webpack/issues/24807) "Fuzz: syntax invariants"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "Github Actions" workflow failing on main since 2026-12-31
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **Github Actions** workflow (`.github/workflows/test.yml`) on `main` has been failing since 2026-12-31. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/webpack/webpack/actions/runs/53038039043 — dark (conclusion: `failure`), 2026-12-31 21:04 UTC
- Dark since: 2026-12-31 01:04 UTC (first run of the current streak)
- Job / step: `runtimes (bun)` → `Run yarn test:bun  --ci --cacheDirectory .jest-cache`
- Likely cause: at runSweepJob (/home/runner/work/webpack/webpack/tooling/compare-js-tools.js:1578:34) (tooling/compare-js-tools.js:1578)

<details><summary>End of the job log</summary>

```
1576 | 	};
1577 | 	if (relation === "prints") answer.counts = sweepPrints(corpus, add);
1578 | 	else answer.said = WHOLE_SWEEPS[relation](corpus, add);
                                        ^
TypeError: WHOLE_SWEEPS[relation] is not a function. (In 'WHOLE_SWEEPS[relation](corpus, add)', 'WHOLE_SWEEPS[relation]' is undefined)
      at runSweepJob (/home/runner/work/webpack/webpack/tooling/compare-js-tools.js:1578:34)
      at <anonymous> (/home/runner/work/webpack/webpack/tooling/compare-js-tools.js:1692:18)
##[error]
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining webpack!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
