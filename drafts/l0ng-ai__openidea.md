<!-- dark-draft: l0ng-ai/openidea -->
<!-- draft-state: ready -->
# Upstream issue draft: l0ng-ai/openidea

- **Status:** ready to file — awaiting Joshua's OK (check its box in QUEUE.md)
- **Would be filed at:** https://github.com/l0ng-ai/openidea/issues/new
- **Stars:** 13054 · **Generated:** 2026-12-06T18:38:05.019Z
- Nothing in this file has been sent anywhere.
- **Note for Joshua:** infra-class dark (runner/timeout/cancel) — lower value

## Suggested title

<!-- BEGIN TITLE -->
CI: "CI" workflow getting cancelled on main since 2026-12-01
<!-- END TITLE -->

## Body

<!-- BEGIN BODY -->
Hi! The **CI** workflow (`.github/workflows/ci.yml`) on `main` has been getting cancelled since 2026-12-01. Here is what I saw, in case it's useful:

- Latest run on `main`: https://github.com/l0ng-ai/openidea/actions/runs/47676468398 — dark (conclusion: `cancelled`), 2026-12-06 17:00 UTC
- Dark since: 2026-12-01 23:27 UTC (first run of the current streak)
- Job / step: `Rust (windows-latest)` → `Run cargo nextest run --workspace --no-fail-fast`
- Likely cause: run cancelled in job "Rust (windows-latest)"

<details><summary>End of the job log</summary>

```
        PASS [   0.451s] (7585/7587) openidea::export_bindings export_bindings
        PASS [  44.283s] (7586/7587) ide-vfs watch::tests::pending_compaction_matches_uncompressed_change_sequences
        PASS [  59.233s] (7587/7587) ide-vcs::patch_user_config patches_and_shelves_do_not_depend_on_the_user_s_git_config
────────────
     Summary [1118.761s] 7587 tests run: 7586 passed (7 slow), 1 failed, 273 skipped
        FAIL [  11.351s] ( 712/7587) ide-build jbuild::tests::a_generated_source_follows_the_source_it_was_generated_from
error: test run failed
##[error]Process completed with exit code 1.
```

</details>

If this is already known or expected, feel free to close. Thanks for maintaining openidea!

---
<sub>Found by the [dark crawler](https://github.com/fitzyracing1/darks), which checks the latest default-branch run of each workflow in popular repos. Reviewed and filed by hand.</sub>
<!-- END BODY -->
