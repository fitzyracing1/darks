<!-- dark-draft: t8y2/dbx -->
<!-- draft-state: ready -->
# Upstream issue draft: t8y2/dbx

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/t8y2/dbx/issues/new
- **Stars:** 32663 · **Generated:** 2026-12-08T06:46:47.360Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-07
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-07. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/47992614550 — dark (conclusion: `failure`), 2026-12-08 05:13 UTC
- Dark since: 2026-12-07 16:51 UTC (first run of the current streak)
- Job / step: `rust-fmt-clippy` → `Cargo clippy`
- Likely cause: warning: build failed, waiting for other jobs to finish...

<details><summary>End of the job log</summary>

```
1351 |         .map(|name| source_detail_map.get(name.as_str()).map(|detail| RenameTableFingerprint::new(*detail)))
     |                                                                                                   ^^^^^^^ help: try: `detail`
     |
     = help: for further information visit https://rust-lang.github.io/rust-clippy/rust-1.97.0/index.html#explicit_***_deref
error: could not compile `***-sql-schema` (lib) due to 3 previous errors
warning: build failed, waiting for other jobs to finish...
      Timing report saved to /home/runner/work/***/***/target/cargo-timings/cargo-timing-20261208T052243023Z-734c0d70a3f3fdee.html
##[error]Process completed with exit code 101.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dbx!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
