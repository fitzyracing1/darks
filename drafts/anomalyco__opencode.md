<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 232033 · **Generated:** 2026-12-09T18:39:51.195Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("check-cli-rs", "check-test")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check-cli-rs (`.github/workflows/check-cli-rs.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/48372604413 — dark (conclusion: `failure`), 2026-12-09 18:20 UTC
- Dark since: 2026-12-09 11:44 UTC (first run of the current streak)
- Job / step: `check` → `Run bun run check:drift`
- Likely cause: keymap: 1962 cases, 5 errors

<details><summary>End of the job log</summary>

```
U.5: wrote 60 parts to /home/runner/_work/opencode/opencode/packages/cli-rs/parity/fixtures/U.5/tool-info.json
drift: bun run oracle/U.6-motion.ts
oracle: U.6 16 motions x 546 instants
drift: 1 file(s) no longer match TypeScript (70.1 s):
  packages/cli-rs/parity/fixtures/F.7/folds.json
drift: commit the regenerated files, or fix the Rust side if the TypeScript change was intended.
error: script "check:drift" exited with code 1
##[error]Process completed with exit code 1.
```

</details>

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/48372254317 — dark (conclusion: `failure`), 2026-12-09 18:18 UTC
- Dark since: 2026-12-09 18:18 UTC (first run of the current streak)
- Job / step: `unit (windows)` → `Run unit tests`
- Likely cause: @opencode/cli#test: command (C:\runner\_work\opencode\opencode\packages\cli) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)

<details><summary>End of the job log</summary>

```
 19 skip
 1 fail
 1665 expect() calls
Ran 494 tests across 63 files. [80.02s]
error: script "test" exited with code 1
cache miss, executing fee1f23826c9de12
$ bun run script/test.ts
##[error]@opencode/cli#test: command (C:\runner\_work\opencode\opencode\packages\cli) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
