<!-- dark-draft: wrong-nebula/sculta -->
<!-- draft-state: ready -->
# Upstream issue draft: wrong-nebula/sculta

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/wrong-nebula/sculta/issues/new
- **Stars:** 36730 · **Generated:** 2026-12-23T18:36:51.411Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: 2 workflows dark on main ("CI", ".github/workflows/server-release.yml")
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! A few workflows on `main` have been dark recently. Details below, in case they're useful:

### CI (`.github/workflows/ci.yml`)

- Latest run on `main`: https://github.com/wrong-nebula/sculta/actions/runs/51358257837 — dark (conclusion: `failure`), 2026-12-23 14:38 UTC
- Dark since: 2026-12-23 10:06 UTC (first run of the current streak)
- Job / step: `Rust tests` → `Run Rust workspace test suite`
- Likely cause: error: test failed, to rerun pass '-p sculta-cad --test cad_pipeline'

<details><summary>End of the job log</summary>

```
  left: 8
 right: 6
note: run with `RUST_BACKTRACE=1` environment variable to display a backtrace
failures:
    mcp_jsonrpc_lists_tools_and_executes_cad_calls
test result: FAILED. 12 passed; 1 failed; 0 ignored; 0 measured; 0 filtered out; finished in 0.03s
error: test failed, to rerun pass `-p sculta-cad --test cad_pipeline`
##[error]Process completed with exit code 101.
```

</details>

### .github/workflows/server-release.yml (`.github/workflows/server-release.yml`)

- Latest run on `main`: https://github.com/wrong-nebula/sculta/actions/runs/51358252302 — dark (conclusion: `failure`), 2026-12-23 14:38 UTC
- Dark since: 2026-12-23 13:36 UTC (first run of the current streak)
- Likely cause: no cause found in annotations

If this is already known or expected, feel free to close. Thanks for maintaining sculta!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
