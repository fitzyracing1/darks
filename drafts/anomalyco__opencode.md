<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 237352 · **Generated:** 2026-12-29T06:46:10.302Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on dev ("release", "check-cli-rs")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### release (`.github/workflows/release.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/52419461121 — dark (conclusion: `cancelled`), 2026-12-29 00:45 UTC
- Dark since: 2026-12-29 00:45 UTC (first run of the current streak)
- Job / step: `publish-cli` → `Publish npm packages`
- Likely cause: The run was canceled by @Hona.

<details><summary>End of the job log</summary>

```
waiting for 2 package(s): @opencode/cli-linux-x64-baseline-musl@0.0.0-dev-1629
waiting for 2 package(s): @opencode/cli-linux-x64-baseline-musl@0.0.0-dev-1629
waiting for 2 package(s): @opencode/cli-linux-x64-baseline-musl@0.0.0-dev-1629
waiting for 2 package(s): @opencode/cli-linux-x64-baseline-musl@0.0.0-dev-1629
waiting for 2 package(s): @opencode/cli-linux-x64-baseline-musl@0.0.0-dev-1629
waiting for 2 package(s): @opencode/cli-linux-x64-baseline-musl@0.0.0-dev-1629
waiting for 2 package(s): @opencode/cli-linux-x64-baseline-musl@0.0.0-dev-1629
##[error]The operation was canceled.
```

</details>

### check-cli-rs (`.github/workflows/check-cli-rs.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/52464378815 — dark (conclusion: `failure`), 2026-12-29 06:26 UTC
- Dark since: 2026-12-29 06:26 UTC (first run of the current streak)
- Job / step: `check (windows)` → `Run tests`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
all doctests ran in 0.25s; merged doctests compilation took 0.24s
   Doc-tests opencode_util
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
