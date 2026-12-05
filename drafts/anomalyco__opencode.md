<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 231068 · **Generated:** 2026-12-05T00:54:11.061Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "check-test" workflow failing on dev since 2026-12-04
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **check-test** workflow (`.github/workflows/check-test.yml`) on `dev` has been failing since 2026-12-04. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/47454334992 — dark (conclusion: `failure`), 2026-12-05 00:26 UTC
- Dark since: 2026-12-04 18:10 UTC (first run of the current streak)
- Job / step: `unit (windows)` → `Run unit tests`
- Likely cause: @opencode/client#test: command (C:\runner\_work\opencode\opencode\packages\client) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)

<details><summary>End of the job log</summary>

```
cache miss, executing 1caaec4db1261f3c
cache miss, executing e4450464c6ebd672
$ bun test --timeout 30000 --only-failures
bun test v1.4.4 (38afee6c8)
cache miss, executing 710c3e8e2eb34621
$ bun test --timeout 30000 --only-failures
bun test v1.4.4 (38afee6c8)
##[error]@opencode/client#test: command (C:\runner\_work\opencode\opencode\packages\client) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
