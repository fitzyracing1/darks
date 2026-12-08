<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 231636 · **Generated:** 2026-12-08T00:53:55.442Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "check-test" workflow failing on dev since 2026-12-07
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **check-test** workflow (`.github/workflows/check-test.yml`) on `dev` has been failing since 2026-12-07. Here is what I saw, in case it's useful:

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/47953053256 — dark (conclusion: `failure`), 2026-12-08 00:21 UTC
- Dark since: 2026-12-07 17:08 UTC (first run of the current streak)
- Job / step: `unit (windows)` → `Run unit tests`
- Likely cause: @opencode/gui-plugins#test: command (C:\runner\_work\opencode\opencode\packages\gui-plugins) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)

<details><summary>End of the job log</summary>

```
Ran 2155 tests across 208 files. [235.48s]
error: script "test" exited with code 1
cache miss, executing 44d6caf26bdbc65d
cache miss, executing 70a8b05372e91220
$ bun run script/test.ts
cache miss, executing 34a6957d49c8c429
$ bun run ../core/script/test.ts --timeout=5000
##[error]@opencode/gui-plugins#test: command (C:\runner\_work\opencode\opencode\packages\gui-plugins) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
