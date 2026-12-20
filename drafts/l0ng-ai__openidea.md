<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 15757 · **Generated:** 2026-12-20T00:49:26.794Z
- Nothing in this file has been sent anywhere.

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow failing on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been failing since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/50540867049 — dark (conclusion: `failure`), 2026-12-19 21:17 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Job / step: `Rust (windows-latest)` → `Run cargo nextest run --workspace --no-fail-fast`
- Likely cause: error: test run failed

<details><summary>End of the job log</summary>

```
        PASS [   0.045s] (9735/9737) openidea-mobile unpair::tests::a_pending_desktop_unpair_survives_restart_without_touching_a_direct_grant
        PASS [   5.067s] (9736/9737) openidea remote_iroh::tests::iroh_tunnel_forwards_local_tcp_over_multiplexed_quic
        PASS [   5.080s] (9737/9737) openidea remote_iroh::tests::remote_service_executes_full_remote_host_ops_over_iroh_fs
────────────
     Summary [1171.714s] 9737 tests run: 9736 passed (7 slow), 1 failed, 299 skipped
        FAIL [   0.193s] (1748/9737) ide-dap attach::tests::ignores_go_magic_outside_the_buildinfo_section
error: test run failed
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
