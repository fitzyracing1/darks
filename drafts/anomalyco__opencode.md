<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 229909 · **Generated:** 2026-11-29T12:39:53.262Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("nightly-beta", "check-cli-rs", "release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### nightly-beta (`.github/workflows/nightly-beta.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/46247000008 — dark (conclusion: `failure`), 2026-11-29 09:21 UTC
- Dark since: 2026-11-28 09:21 UTC (first run of the current streak)
- Job / step: `dispatch` → `Dispatch beta test runs`
- Likely cause: could not create workflow dispatch event: HTTP 422: No ref found for: beta (https://api.github.com/repos/anomalyco/opencode/actions/workflows/396447938/dispatches)

<details><summary>End of the job log</summary>

```
Metadata: read
Secret source: Actions
Cache mode: write
Prepare workflow directory
Prepare all required actions
Complete job name: dispatch
could not create workflow dispatch event: HTTP 422: No ref found for: beta (https://api.github.com/repos/anomalyco/opencode/actions/workflows/396447938/dispatches)
##[error]Process completed with exit code 1.
```

</details>

### check-cli-rs (`.github/workflows/check-cli-rs.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/46231295407 — dark (conclusion: `failure`), 2026-11-29 05:56 UTC
- Dark since: 2026-11-28 18:54 UTC (first run of the current streak)
- Job / step: `check` → `Run bun run cargo test --locked --workspace --no-fail-fast`
- Likely cause: error: 1 target failed:

<details><summary>End of the job log</summary>

```
all doctests ran in 0.07s; merged doctests compilation took 0.07s
   Doc-tests opencode_util
running 0 tests
test result: ok. 0 passed; 0 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.00s
error: 1 target failed:
    `-p opencode-tui --test all`
error: script "cargo" exited with code 101
##[error]Process completed with exit code 101.
```

</details>

### release (`.github/workflows/release.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/46233736034 — dark (conclusion: `failure`), 2026-11-29 06:29 UTC
- Dark since: 2026-11-29 06:29 UTC (first run of the current streak)
- Job / step: `sign-macos` → `Sign desktop`
- Likely cause: hdiutil: create failed - Resource busy

<details><summary>End of the job log</summary>

```
Processing: /var/folders/q2/p1t6rgxj5fj32g1dc7dmd49r0000gn/T/tmp.fMV0WQbtE2/x64/OpenCode Dev.app
The staple and validate action worked!
Processing: /var/folders/q2/p1t6rgxj5fj32g1dc7dmd49r0000gn/T/tmp.fMV0WQbtE2/x64/OpenCode Dev.app
The validate action worked!
/var/folders/q2/p1t6rgxj5fj32g1dc7dmd49r0000gn/T/tmp.fMV0WQbtE2/x64/OpenCode Dev.app: accepted
source=Notarized Developer ID
hdiutil: create failed - Resource busy
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
