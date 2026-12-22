<!-- dark-draft: rocketride-org/rocketride-server -->
<!-- draft-state: ready -->
# Upstream issue draft: rocketride-org/rocketride-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rocketride-org/rocketride-server/issues/new
- **Stars:** 19819 · **Generated:** 2026-12-22T06:43:13.671Z
- Nothing in this file has been sent anywhere.

## Skipped: upstream already tracking

- check-externals (`.github/workflows/check-externals.yml`): [issue #4699](https://github.com/rocketride-org/rocketride-server/issues/4699) "check-externals CI lane: the job token reaches the step that runs third-party packages, and a result row can start a line with ::", [issue #4523](https://github.com/rocketride-org/rocketride-server/issues/4523) "Nightly check-externals: the engine aborts on Linux importing matplotlib, so the run reports nothing", [issue #4534](https://github.com/rocketride-org/rocketride-server/issues/4534) "check-externals: read client-python's run-time dependencies from pyproject.toml, not a copied file", [issue #4553](https://github.com/rocketride-org/rocketride-server/issues/4553) "check-externals own-folder: a process of its own can install into the engine's packages when its compile succeeds"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on develop since 2026-12-21
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `develop` has been failing since 2026-12-21. Here is what I saw, in case it's useful:

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/50951201721 — dark (conclusion: `failure`), 2026-12-22 02:09 UTC
- Dark since: 2026-12-21 16:11 UTC (first run of the current streak)
- Job / step: `Build / Ubuntu 22.04` → `Test the node container image / Linux`
- Likely cause: Message: Python error 1

<details><summary>End of the job log</summary>

```
        Message: Python error 1
    at ChildProcess.<anonymous> (/home/runner/work/rocketride-server/rocketride-server/scripts/lib/exec.js:266:12)
    at ChildProcess.emit (node:events:519:28)
    at maybeClose (node:internal/child_process:1101:16)
    at Socket.<anonymous> (node:internal/child_process:456:11)
    at Socket.emit (node:events:519:28)
    at Pipe.<anonymous> (node:net:347:12)
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rocketride-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
