<!-- dark-draft: wrong-nebula/sculta -->
<!-- draft-state: ready -->
# Upstream issue draft: wrong-nebula/sculta

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/wrong-nebula/sculta/issues/new
- **Stars:** 35466 · **Generated:** 2026-12-22T06:43:13.671Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** cancelled by a concurrency group — likely noise

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-21
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-21. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/wrong-nebula/sculta/actions/runs/50988166933 — dark (conclusion: `cancelled`), 2026-12-22 06:13 UTC
- Dark since: 2026-12-21 06:15 UTC (first run of the current streak)
- Job / step: `Rust tests` → `Run Rust workspace test suite`
- Likely cause: Canceling since a higher priority waiting request for ci-refs/heads/main exists

<details><summary>End of the job log</summary>

```
   Compiling sculta-core v0.4.8-dev (/home/runner/work/sculta/sculta/crates/sculta-core)
   Compiling sculta-lang v0.4.8-dev (/home/runner/work/sculta/sculta/crates/sculta-lang)
   Compiling sculta-cad v0.1.0 (/home/runner/work/sculta/sculta/crates/sculta-cad)
   Compiling sculta-print v0.4.2 (/home/runner/work/sculta/sculta/crates/sculta-print)
   Compiling sculta-mcp v0.4.8-dev (/home/runner/work/sculta/sculta/crates/sculta-mcp)
   Compiling sculta-server v0.4.8-dev (/home/runner/work/sculta/sculta/crates/sculta-server)
   Compiling sculta-cli v0.4.8-dev (/home/runner/work/sculta/sculta/crates/sculta-cli)
##[error]The operation was canceled.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining sculta!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
