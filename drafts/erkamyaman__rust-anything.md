<!-- dark-draft: erkamyaman/rust-anything -->
<!-- draft-state: ready -->
# Upstream issue draft: erkamyaman/rust-anything

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/erkamyaman/rust-anything/issues/new
- **Stars:** 17650 · **Generated:** 2026-12-20T06:40:22.542Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-18
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-18. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/erkamyaman/rust-anything/actions/runs/50554500068 — dark (conclusion: `failure`), 2026-12-19 23:35 UTC
- Dark since: 2026-12-18 15:28 UTC (first run of the current streak)
- Job / step: `macos` → `Run cargo test`
- Likely cause: error: test failed, to rerun pass '--test projects'

<details><summary>End of the job log</summary>

```
  left: {"/private/var/folders/td/609dj45d7gl546wl1mn7dsbh0000gn/T/ra-projects-quiet-75955/py": (192, SystemTime { tv_sec: 1797746901, tv_nsec: 786783408 }), "/private/var/folders/td/609dj45d7gl546wl1mn7dsbh0000gn/T/ra-…
 right: {"/private/var/folders/td/609dj45d7gl546wl1mn7dsbh0000gn/T/ra-projects-quiet-75955/py": (192, SystemTime { tv_sec: 1797746901, tv_nsec: 786783408 }), "/private/var/folders/td/609dj45d7gl546wl1mn7dsbh0000gn/T/ra-…
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    projects_writes_nothing_and_runs_no_project_command
test result: FAILED. 12 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 1.57s
error: test failed, to rerun pass `--test projects`
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining rust-anything!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
