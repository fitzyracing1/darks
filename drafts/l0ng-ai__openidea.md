<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 10980 · **Generated:** 2026-12-01T07:00:37.107Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-11-29
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-11-29. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/46572419977 — dark (conclusion: `failure`), 2026-12-01 03:58 UTC
- Dark since: 2026-11-29 04:27 UTC (first run of the current streak)
- Job / step: `Rust (macos-latest)` → `Run cargo nextest run --workspace --no-fail-fast`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.025s] (7083/7085) openidea::bin/openidea macos_webview::tests::parses_webkit_bundle_versions
        PASS [   0.782s] (7084/7085) openidea::background_tab_appkit background_tab_appkit
        PASS [   0.964s] (7085/7085) openidea::export_bindings export_bindings
────────────
     Summary [ 547.647s] 7085 tests run: 7084 passed (2 slow), 1 failed, 182 skipped
        FAIL [   7.025s] (3398/7085) ide-host::workspaces linked_projects_share_navigation_but_keep_files_repositories_and_run_directories
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
