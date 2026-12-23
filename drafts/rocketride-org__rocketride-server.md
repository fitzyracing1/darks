<!-- dark-draft: rocketride-org/rocketride-server -->
<!-- draft-state: ready -->
# Upstream issue draft: rocketride-org/rocketride-server

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/rocketride-org/rocketride-server/issues/new
- **Stars:** 19810 · **Generated:** 2026-12-23T00:49:30.775Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Skipped: upstream already tracking

- check-externals (`.github/workflows/check-externals.yml`): [issue #4699](https://github.com/rocketride-org/rocketride-server/issues/4699) "check-externals CI lane: the job token reaches the step that runs third-party packages, and a result row can start a line with ::", [issue #4523](https://github.com/rocketride-org/rocketride-server/issues/4523) "Nightly check-externals: the engine aborts on Linux importing matplotlib, so the run reports nothing", [issue #4534](https://github.com/rocketride-org/rocketride-server/issues/4534) "check-externals: read client-python's run-time dependencies from pyproject.toml, not a copied file", [issue #4553](https://github.com/rocketride-org/rocketride-server/issues/4553) "check-externals own-folder: a process of its own can install into the engine's packages when its compile succeeds"

These workflows are left out of the body below.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on develop since 2026-12-22
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `develop` has been getting cancelled since 2026-12-22. Here is what I saw, in case it's useful:

- Latest run on `develop`: https://github.com/rocketride-org/rocketride-server/actions/runs/51200137587 — dark (conclusion: `cancelled`), 2026-12-22 23:41 UTC
- Dark since: 2026-12-22 23:41 UTC (first run of the current streak)
- Job / step: `Build / macOS (ARM64)` → `Run the test suites`
- Likely cause: The operation was canceled.

<details><summary>End of the job log</summary>

```
[OUTPUT] test/test_doors/test_rungs.py::test_state_counts_and_locked_writes_survive_the_call[sent]
[OUTPUT] [gw1] [  1%] PASSED test/test_doors/test_rungs.py::test_state_counts_and_locked_writes_survive_the_call[sent]
[OUTPUT] test/test_doors/test_rungs.py::test_state_counts_and_locked_writes_survive_the_call[me]
[OUTPUT] [gw1] [  1%] PASSED test/test_doors/test_rungs.py::test_state_counts_and_locked_writes_survive_the_call[me]
[OUTPUT] test/test_doors/test_rungs.py::test_state_counts_and_locked_writes_survive_the_call[team]
[OUTPUT] [gw1] [  1%] PASSED test/test_doors/test_rungs.py::test_state_counts_and_locked_writes_survive_the_call[team]
[OUTPUT] test/test_doors/test_rungs.py::test_state_counts_and_locked_writes_survive_the_call[org]
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rocketride-server!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
