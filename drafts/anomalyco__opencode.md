<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 232321 · **Generated:** 2026-12-11T01:00:55.349Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("check-test", "check-cli-rs")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/48681768106 — dark (conclusion: `failure`), 2026-12-11 00:27 UTC
- Dark since: 2026-12-10 12:08 UTC (first run of the current streak)
- Job / step: `unit (windows)` → `Run unit tests`
- Likely cause: @opencode/ai#test: command (C:\runner\_work\opencode\opencode\packages\ai) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)

<details><summary>End of the job log</summary>

```
src\browser\electron-crash.test.ts:
(pass) a page whose process ends is logged once with Electron's reason and exit code and its origin only, and the agent hears the reason [5044.19ms]
src\browser\electron-dialogs.test.ts:
(pass) the pinned Electron hands the pane every dialog of a sandboxed page, which never hangs or shows a native box [3984.24ms]
src\browser\electron-history.test.ts:
cache miss, executing 9c9244c321329634
$ bun run script/test.ts
##[error]@opencode/ai#test: command (C:\runner\_work\opencode\opencode\packages\ai) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)
```

</details>

### check-cli-rs (`.github/workflows/check-cli-rs.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/48679238261 — dark (conclusion: `failure`), 2026-12-11 00:10 UTC
- Dark since: 2026-12-10 19:17 UTC (first run of the current streak)
- Job / step: `check` → `Run bun run cargo test --locked --workspace --no-fail-fast`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
   Doc-tests opencode_util
all doctests ran in 0.07s; merged doctests compilation took 0.06s
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
error: 1 target failed:
    `-p opencode-tui --test all`
error: script "cargo" exited with code 101
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
