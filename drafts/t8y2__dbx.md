<!-- dark-draft: t8y2/dbx -->
<!-- draft-state: ready -->
# Upstream issue draft: t8y2/dbx

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/t8y2/dbx/issues/new
- **Stars:** 32756 · **Generated:** 2026-12-09T06:53:56.685Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-07
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-07. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/48237576359 — dark (conclusion: `cancelled`), 2026-12-09 05:38 UTC
- Dark since: 2026-12-07 16:51 UTC (first run of the current streak)
- Job / step: `rust-fmt-clippy` → `Cargo clippy`
- Likely cause: run cancelled in job "rust-fmt-clippy"

<details><summary>End of the job log</summary>

```
    |
140 |         SqlFileRequest {
    |         ^^^^^^^^^^^^^^ missing `mysql_disable_***commit`
For more information about this error, try `rustc --explain E0063`.
error: could not compile `***-core` (test "live_postgres_export_dependent_views") due to 1 previous error
warning: build failed, waiting for other jobs to finish...
      Timing report saved to /home/runner/work/***/***/target/cargo-timings/cargo-timing-20261209T061042100Z-734c0d70a3f3fdee.html
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dbx!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
