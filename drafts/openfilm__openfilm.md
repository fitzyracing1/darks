<!-- dark-draft: openfilm/openfilm -->
<!-- draft-state: ready -->
# Upstream issue draft: openfilm/openfilm

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/openfilm/openfilm/issues/new
- **Stars:** 10433 · **Generated:** 2026-12-06T18:38:05.019Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "release" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **release** workflow (`.github/workflows/release.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/openfilm/openfilm/actions/runs/47669964547 — dark (conclusion: `failure`), 2026-12-06 15:56 UTC
- Dark since: 2026-12-06 11:16 UTC (first run of the current streak)
- Job / step: `release` → `Run pnpm test`
- Likely cause: ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL  @openfilm/e2e@ test: 'node --test --test-concurrency=1 --test-timeout=600000 src/*.test.mjs src/color/*.test.mjs studio/server/*.test.mjs studio/*.test.mjs'

<details><summary>End of the job log</summary>

```
# skipped 26
# todo 0
# duration_ms 511526.982078
/home/runner/work/openfilm/openfilm/e2e:
 ERR_PNPM_RECURSIVE_RUN_FIRST_FAIL  @openfilm/e2e@ test: `node --test --test-concurrency=1 --test-timeout=600000 src/*.test.mjs src/color/*.test.mjs studio/server/*.test.mjs studio/*.test.mjs`
Exit status 1
 ELIFECYCLE  Test failed. See above for more details.
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openfilm!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
