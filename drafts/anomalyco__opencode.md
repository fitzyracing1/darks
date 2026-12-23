<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 235372 · **Generated:** 2026-12-23T00:49:30.775Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "check-test" workflow failing on dev since 2026-12-22
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **check-test** workflow (`.github/workflows/check-test.yml`) on `dev` has been failing since 2026-12-22. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/51201741645 — dark (conclusion: `failure`), 2026-12-22 23:50 UTC
- Dark since: 2026-12-22 23:50 UTC (first run of the current streak)
- Job / step: `unit (windows)` → `Run unit tests`
- Likely cause: Process completed with exit code -1073741502.

<details><summary>End of the job log</summary>

```
$ bun test --timeout 30000 --only-failures
bun test v1.4.4 (38afee6c8)
test\examples.test.ts:
101 public exports have no example
cache miss, executing fa0e614daae2b427
$ bun test --timeout 30000 --only-failures
bun test v1.4.4 (38afee6c8)
##[error]@opencode/latex#test: command (C:\runner\_work\opencode\opencode\packages\latex) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
