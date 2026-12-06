<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 231377 · **Generated:** 2026-12-06T18:38:05.019Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("nightly-beta", "check-test", "release")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `dev` have been dark recently. Details below, in case they're useful:

### nightly-beta (`.github/workflows/nightly-beta.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/47632676936 — dark (conclusion: `failure`), 2026-12-06 09:21 UTC
- Dark since: 2026-12-05 09:21 UTC (first run of the current streak)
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

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/47680564886 — dark (conclusion: `failure`), 2026-12-06 17:40 UTC
- Dark since: 2026-12-06 06:59 UTC (first run of the current streak)
- Job / step: `unit (windows)` → `Run unit tests`
- Likely cause: @opencode/core#test: command (C:\runner\_work\opencode\opencode\packages\core) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)

<details><summary>End of the job log</summary>

```
  path: "C:\\Users\\runneradmin\\AppData\\Local\\Temp\\oc-s0-JQ6RNa\\tmp\\opencode-core-test-bJdcyE\\.opencode\\skill",
  type: "file",
  ignores: 0,
}
[17:42:42.611] INFO (#45283): watcher subscribe {
  path: "C:\\Users\\runneradmin\\AppData\\Local\\Temp\\oc-s0-JQ6RNa\\tmp\\opencode-core-test-bJdcyE\\.opencode\\skills",
  type: "file",
##[error]@opencode/core#test: command (C:\runner\_work\opencode\opencode\packages\core) C:\Users\runneradmin\.bun\bin\bun.exe run test exited (1)
```

</details>

### release (`.github/workflows/release.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/47649149971 — dark (conclusion: `failure`), 2026-12-06 12:25 UTC
- Dark since: 2026-12-06 12:25 UTC (first run of the current streak)
- Job / step: `build-node (windows-x64, blacksmith-4vcpu-windows-2025)` → `Build`
- Likely cause: at run (C:\runner\_work\opencode\opencode\packages\cli\script\build-node.ts:249:38) (packages\cli\script\build-node.ts:249)

<details><summary>End of the job log</summary>

```
247 |   const result = spawnSync(command, args, { cwd, stdio: "inherit", env: process.env })
248 |   if (result.error) throw result.error
249 |   if (result.status !== 0) throw new Error(`${command} exited with status ${result.status ?? "unknown"}`)
                                           ^
error: C:\hostedtoolcache\windows\node\26.4.0\x64\node.exe exited with status 1
      at run (C:\runner\_work\opencode\opencode\packages\cli\script\build-node.ts:249:38)
      at C:\runner\_work\opencode\opencode\packages\cli\script\build-node.ts:116:5
##[error]
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
