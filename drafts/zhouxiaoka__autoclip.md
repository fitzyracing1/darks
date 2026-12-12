<!-- dark-draft: zhouxiaoka/autoclip -->
<!-- draft-state: ready -->
# Upstream issue draft: zhouxiaoka/autoclip

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/zhouxiaoka/autoclip/issues/new
- **Stars:** 23898 · **Generated:** 2026-12-12T12:43:06.829Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-12
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-12. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/zhouxiaoka/autoclip/actions/runs/48936758600 — dark (conclusion: `failure`), 2026-12-12 05:32 UTC
- Dark since: 2026-12-12 05:26 UTC (first run of the current streak)
- Job / step: `Frontend checks` → `Blocking lint, types, tests and production build`
- Likely cause: ✓ built in 7.52s

<details><summary>End of the job log</summary>

```
dist/assets/es-GrVyn3G2.js                      190.88 kB │ gzip:  86.05 kB
dist/assets/nl-DShCrzRU.js                      194.84 kB │ gzip:  86.21 kB
dist/assets/fr-C6uIsiJi.js                      195.94 kB │ gzip:  87.54 kB
dist/assets/it-BDKn6AoL.js                      198.05 kB │ gzip:  85.89 kB
dist/assets/de-BJrCdZeY.js                      202.35 kB │ gzip:  89.13 kB
dist/assets/index-gb9iZqbf.js                 1,937.86 kB │ gzip: 639.58 kB
✓ built in 7.52s
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining autoclip!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
