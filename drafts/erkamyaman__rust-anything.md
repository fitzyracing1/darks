<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 18235 · **Generated:** 2026-12-24T12:38:57.998Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("Published documentation agent checks", "CI")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### Published documentation agent checks (`.github/workflows/public-agent-checks.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/51516399749 — dark (conclusion: `failure`), 2026-12-24 05:17 UTC
- Dark since: 2026-12-21 05:19 UTC (first run of the current streak)
- Job / step: `verify` → `Run node website/scripts/agents/check.mjs https://rustanything.ai`
- Likely cause: SyntaxError: Unexpected token '<', "<!doctype "... is not valid JSON

<details><summary>End of the job log</summary>

```
SyntaxError: Unexpected token '<', "<!doctype "... is not valid JSON
    at JSON.parse (<anonymous>)
    at parseJSONFromBytes (node:internal/deps/undici/undici:4479:19)
    at successSteps (node:internal/deps/undici/undici:7134:27)
    at readAllBytes (node:internal/deps/undici/undici:6051:13)
    at process.processTicksAndRejections (node:internal/process/task_queues:104:5)
Node.js v24.24.0
##[error]Process completed with exit code 1.
```

</details>

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/51562533627 — dark (conclusion: `failure`), 2026-12-24 10:09 UTC
- Dark since: 2026-12-24 10:09 UTC (first run of the current streak)
- Job / step: `macos` → `Run cargo test`
- Likely cause: test result: FAILED. 12 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 1.13s

<details><summary>End of the job log</summary>

```
  left: {"/private/var/folders/td/609dj45d7gl546wl1mn7dsbh0000gn/T/ra-projects-quiet-18091/py": (192, SystemTime { tv_sec: 1798112772, tv_nsec: 750272807 }), "/private/var/folders/td/609dj45d7gl546wl1mn7dsbh0000gn/T/ra-…
error: test failed, to rerun pass `--test projects`
 right: {"/private/var/folders/td/609dj45d7gl546wl1mn7dsbh0000gn/T/ra-projects-quiet-18091/py": (192, SystemTime { tv_sec: 1798112772, tv_nsec: 750272807 }), "/private/var/folders/td/609dj45d7gl546wl1mn7dsbh0000gn/T/ra-…
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    projects_writes_nothing_and_runs_no_project_command
test result: FAILED. 12 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 1.13s
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
