<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 14346 · **Generated:** 2026-12-13T18:41:08.830Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/49115790323 — dark (conclusion: `failure`), 2026-12-13 13:31 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Job / step: `Rust (ubuntu-latest)` → `Run cargo nextest run --workspace --no-fail-fast`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.257s] (9231/9233) openidea::export_bindings export_bindings
        PASS [   0.251s] (9232/9233) openidea-mobile tests::reconnect_prefers_the_discovered_relay_and_preserves_direct_hints
        PASS [   0.294s] (9233/9233) openidea-mobile tests::disconnect_releases_pending_commands_without_forgetting_the_desktop
────────────
     Summary [ 854.610s] 9233 tests run: 9232 passed (8 slow), 1 failed, 296 skipped
        FAIL [   0.171s] (8253/9233) ide-vcs::integration log_lock::a_full_query_marks_the_head_its_decorations_show
error: test run failed
##[error]Process completed with exit code 100.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
