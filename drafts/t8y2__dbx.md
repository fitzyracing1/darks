<!-- dark-draft: t8y2/dbx -->
<!-- draft-state: ready -->
# Upstream issue draft: t8y2/dbx

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/t8y2/dbx/issues/new
- **Stars:** 32496 · **Generated:** 2026-12-06T06:43:27.750Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-06
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-06. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/t8y2/dbx/actions/runs/47612375575 — dark (conclusion: `failure`), 2026-12-06 05:17 UTC
- Dark since: 2026-12-06 02:16 UTC (first run of the current streak)
- Job / step: `rust-test (workspace)` → `Nextest`
- Likely cause: Compiling ***-web v0.6.77 (/home/runner/work/***/***/crates/***-web)

<details><summary>End of the job log</summary>

```
   Compiling ***-drivers v0.1.0 (/home/runner/work/***/***/crates/***-drivers)
   Compiling ***-core v0.1.0 (/home/runner/work/***/***/crates/***-core)
   Compiling ***-mcp v0.4.148 (/home/runner/work/***/***/crates/***-mcp)
   Compiling ***-tauri-schema v0.1.0 (/home/runner/work/***/***/crates/***-tauri-schema)
   Compiling ***-tauri-consul v0.1.0 (/home/runner/work/***/***/crates/***-tauri-consul)
   Compiling ***-cli v0.4.148 (/home/runner/work/***/***/crates/***-cli)
   Compiling ***-web v0.6.77 (/home/runner/work/***/***/crates/***-web)
##[error]Process completed with exit code 143.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining dbx!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
