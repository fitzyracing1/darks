<!-- dark-draft: anomalyco/opencode -->
<!-- draft-state: ready -->
# Upstream issue draft: anomalyco/opencode

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/anomalyco/opencode/issues/new
- **Stars:** 231331 · **Generated:** 2026-12-06T12:40:03.728Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 3 workflows dark on dev ("nightly-beta", "check-cli-rs", "check-test")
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

### check-cli-rs (`.github/workflows/check-cli-rs.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/47621943127 — dark (conclusion: `failure`), 2026-12-06 07:15 UTC
- Dark since: 2026-12-05 21:01 UTC (first run of the current streak)
- Job / step: `check` → `Run bun run check:drift`
- Likely cause: keymap: 1972 cases, 5 errors

<details><summary>End of the job log</summary>

```
drift: bun run oracle/U.6-motion.ts
oracle: U.6 16 motions x 546 instants
drift: 2 file(s) no longer match TypeScript (52.6 s):
  packages/cli-rs/crates/api-types/src/types.rs
  packages/cli-rs/crates/plugin/src/script/opencode-plugin.d.ts
drift: commit the regenerated files, or fix the Rust side if the TypeScript change was intended.
error: script "check:drift" exited with code 1
##[error]Process completed with exit code 1.
```

</details>

### check-test (`.github/workflows/check-test.yml`)

- Latest run on `dev`: https://github.com/anomalyco/opencode/actions/runs/47647121573 — dark (conclusion: `failure`), 2026-12-06 12:03 UTC
- Dark since: 2026-12-06 06:59 UTC (first run of the current streak)
- Job / step: `build (linux)` → `Verify Node build`
- Likely cause: at run (/home/runner/_work/opencode/opencode/packages/cli/script/build-node.ts:249:38) (packages/cli/script/build-node.ts:249)

<details><summary>End of the job log</summary>

```
247 |   const result = spawnSync(command, args, { cwd, stdio: "inherit", env: process.env })
248 |   if (result.error) throw result.error
249 |   if (result.status !== 0) throw new Error(`${command} exited with status ${result.status ?? "unknown"}`)
                                           ^
error: /opt/hostedtoolcache/node/26.4.0/x64/bin/node exited with status 1
      at run (/home/runner/_work/opencode/opencode/packages/cli/script/build-node.ts:249:38)
      at /home/runner/_work/opencode/opencode/packages/cli/script/build-node.ts:116:5
##[error]
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining opencode!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
